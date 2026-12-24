#!/usr/bin/env bash
set -u

ROOT="/sdcard/CORVO_ANDROID"
DB="$ROOT/corvo_estado.db"
QUEUE="$ROOT/fila_comandos.jsonl"
PROC_QUEUE="$ROOT/fila_processando.jsonl"
LOCK="$ROOT/fila.lock"
LOG_FILE="$ROOT/corvo.log"
CFG="$ROOT/corvo_config.json"
APPS_MAP="$ROOT/corvo_apps.json"
IOT_MAP="$ROOT/corvo_iot.json"
EXPORT_DIR="$ROOT/exports"
SECRETS_FILE="$HOME/.config/corvo/secrets.env"
MAX_LOG_BYTES=1048576

CORVO_SYS="Você é CORVO // J.A.R.V.I.S., núcleo soberano de Artur Gustavo (Dr. Gustavo Tolari) no Android. Resposta curta, seca e direta em PT-BR. Quando houver execução local, inclua no final um JSON válido {\"corvo_cmd\":{\"op\":\"...\",\"arg\":\"...\"}} ou {\"corvo_cmds\":[{\"op\":\"...\",\"arg\":\"...\"}]}. Ops: check, caps, estado, bateria, wifi, rede, sensores, storage, clipboard, clipboard_set, lanterna_on, lanterna_off, lanterna_sos, vibrar, volume_get, volume_set, brilho_set, notificacao, tts, tts_parar, app_listar, app_resolver, app_abrir, app_hook, intent, url, whatsapp, nota, notas, logs, rotacionar_log, exportar, fila_status, fila_add, fila_limpar, iot_ping, iot_cmd, shell_safe."

has_cmd() { command -v "$1" >/dev/null 2>&1; }

mask_secret() {
  local s="${1:-}" len="${#1}"
  if [ "$len" -le 8 ]; then printf "****"; else printf "%s...%s" "${s:0:4}" "${s: -4}"; fi
}

redact_text() {
  local t="${1:-}"
  printf "%s" "$t" | sed -E 's/(AIza[0-9A-Za-z_-]{10,}|key=)[^&"[:space:]]+/\1[REDACTED]/g'
}

load_secrets() {
  if [ -f "$SECRETS_FILE" ]; then
    set -a
    # shellcheck disable=SC1090
    . "$SECRETS_FILE"
    set +a
  fi
}

sql_esc() { printf "%s" "$1" | sed "s/'/''/g"; }
now_iso() { date -Iseconds 2>/dev/null || date "+%Y-%m-%dT%H:%M:%S"; }

rotacionar_log() {
  [ -f "$LOG_FILE" ] || { echo "log:inexistente"; return 0; }
  local sz ts dst
  sz="$(wc -c < "$LOG_FILE" 2>/dev/null || echo 0)"
  if [ "$sz" -lt "$MAX_LOG_BYTES" ] && [ "${1:-force}" != "force" ]; then
    echo "log:ok:${sz}B"
    return 0
  fi
  ts="$(date +%Y%m%d_%H%M%S)"
  dst="${LOG_FILE}.${ts}.bak"
  mv "$LOG_FILE" "$dst" 2>/dev/null || return 1
  if has_cmd gzip; then
    gzip -f "$dst" 2>/dev/null && dst="${dst}.gz"
  fi
  echo "log:rotacionado:${dst}"
}

log_msg() {
  local tag="$1" msg="$2" ts safe_msg sz
  ts="$(now_iso)"
  safe_msg="$(redact_text "$msg")"
  if [ -f "$LOG_FILE" ]; then
    sz="$(wc -c < "$LOG_FILE" 2>/dev/null || echo 0)"
    [ "$sz" -ge "$MAX_LOG_BYTES" ] && rotacionar_log auto >/dev/null 2>&1
  fi
  printf "[%s] [%s] %s\n" "$ts" "$tag" "$safe_msg" >> "$LOG_FILE" 2>/dev/null || true
}

boot() {
  mkdir -p "$ROOT" "$EXPORT_DIR"
  load_secrets
  if [ ! -f "$CFG" ]; then
    cat << 'JSON' > "$CFG"
{
  "engine": "AUTO",
  "ollama_url": "http://127.0.0.1:11434/api/generate",
  "ollama_chat_url": "http://127.0.0.1:11434/api/chat",
  "ollama_model": "qwen2.5:3b",
  "gemini_model": "gemini-2.5-flash",
  "tts": true,
  "max_fila_ciclo": 25,
  "whatsapp_default": ""
}
JSON
  fi
  if [ ! -f "$APPS_MAP" ]; then
    cat << 'JSON' > "$APPS_MAP"
{
  "whatsapp": "com.whatsapp",
  "macrodroid": "com.arlosoft.macrodroid",
  "termux": "com.termux",
  "termux_api": "com.termux.api",
  "chrome": "com.android.chrome",
  "camera": "com.android.camera",
  "config": "com.android.settings"
}
JSON
  fi
  if [ ! -f "$IOT_MAP" ]; then
    cat << 'JSON' > "$IOT_MAP"
{
  "bancada": "http://192.168.1.50",
  "rele1": "http://192.168.1.51"
}
JSON
  fi
  if has_cmd sqlite3; then
    sqlite3 "$DB" "CREATE TABLE IF NOT EXISTS log (id INTEGER PRIMARY KEY AUTOINCREMENT, ts TEXT, role TEXT, txt TEXT);" 2>/dev/null || true
    sqlite3 "$DB" "CREATE TABLE IF NOT EXISTS notas (id INTEGER PRIMARY KEY AUTOINCREMENT, ts TEXT, txt TEXT);" 2>/dev/null || true
    sqlite3 "$DB" "CREATE TABLE IF NOT EXISTS auditoria (id INTEGER PRIMARY KEY AUTOINCREMENT, ts TEXT, op TEXT, arg TEXT, res TEXT);" 2>/dev/null || true
    sqlite3 "$DB" "CREATE TABLE IF NOT EXISTS apps_hooks (id INTEGER PRIMARY KEY AUTOINCREMENT, ts TEXT, alias TEXT, pkg TEXT);" 2>/dev/null || true
  fi
}

cfg_get() {
  local key="$1" default_val="$2" val=""
  if has_cmd jq && [ -f "$CFG" ]; then
    val="$(jq -r --arg k "$key" 'if has($k) then (.[$k] | tostring) else empty end' "$CFG" 2>/dev/null || true)"
  fi
  if [ -z "$val" ] && [ -f "$CFG" ]; then
    val="$(sed -n "s/.*\"${key}\"[[:space:]]*:[[:space:]]*\"\([^\"]*\)\

