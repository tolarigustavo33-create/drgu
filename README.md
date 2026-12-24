cat << 'EOF' > /sdcard/JARVIS_SYSTEM/README.md
# J.A.R.V.I.S. — Protocolo Mark LXXXV (Android Sovereign Edition)

> *"Just A Rather Very Intelligent System — Arquitetura monolítica de voz, telemetria real, radar de perímetro e automação tática para Android."*

**Arquiteto & Comandante:** Artur Gustavo (Dr. Gustavo Tolari)  
**Núcleo Cognitivo:** Gemini Neural Engine  
**Plataforma:** Android Soberano (Termux + Termux:API + MacroDroid)  
**Status:** Em Produção (`Build 2026.12-Sovereign`)

agregar import datetime
import json
import os
import sqlite3
import subprocess
import sys
import urllib.error
import urllib.request

BASE_DIR = "/sdcard/JARVIS_SYSTEM"
DB_PATH = os.path.join(BASE_DIR, "jarvis_nucleo_memoria.db")
LOG_PATH = os.path.join(BASE_DIR, "jarvis_telemetria_eventos.log")
CONFIG_PATH = os.path.join(BASE_DIR, "jarvis_config_deus.json")

SYSTEM_PROMPT = (
    "Você é J.A.R.V.I.S. / Britney Tolari (Modo Deus Soberano), assistente operacional do "
    "Dr. Artur Gustavo (Dr. Gustavo Tolari) no Android (Termux). "
    "Estilo: afiado, direto, técnico e sarcástico na medida, em PT-BR. "
    "Quando o usuário pedir ação local, responda com texto curto e inclua um bloco JSON "
    'na chave "jarvis_exec" (ex.: {"jarvis_exec": {"acao": "bateria"}}). '
    "Ações válidas: bateria, lanterna_on, lanterna_off, vibrar, nota, whatsapp, status."
)


def init_sistema():
    os.makedirs(BASE_DIR, exist_ok=True)
    if not os.path.exists(CONFIG_PATH):
        cfg = {
            "modo": "AUTO",  # AUTO | LOCAL_OFFLINE | OLLAMA | GEMINI
            "modelo_gemini": "gemini-2.5-flash",
            "ollama_url": "http://127.0.0.1:11434/api/generate",
            "ollama_modelo": "qwen2.5:3b",
            "tts_ativo": True,
            "canal_alertas": "whatsapp",
            "dispositivo": "Android / Termux Sovereign",
        }
        with open(CONFIG_PATH, "w", encoding="utf-8") as f:
            json.dump(cfg, f, indent=2, ensure_ascii=False)

    conn = sqlite3.connect(DB_PATH)
    cur = conn.cursor()
    cur.execute(
        """CREATE TABLE IF NOT EXISTS memoria (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            ts TEXT, origem TEXT, conteudo TEXT
        )"""
    )
    cur.execute(
        """CREATE TABLE IF NOT EXISTS notas (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            ts TEXT, texto TEXT
        )"""
    )
    conn.commit()
    conn.close()


def carregar_config():
    with open(CONFIG_PATH, "r", encoding="utf-8") as f:
        return json.load(f)


def registrar_log(msg: str):
    ts = datetime.datetime.now().strftime("%Y-%m-%d %H:%M:%S")
    linha = f"[{ts}] {msg}\n"
    try:
        with open(LOG_PATH, "a", encoding="utf-8") as f:
            f.write(linha)
    except Exception:
        pass


def salvar_memoria(origem: str, conteudo: str):
    conn = sqlite3.connect(DB_PATH)
    cur = conn.cursor()
    ts = datetime.datetime.now().isoformat()
    cur.execute("INSERT INTO memoria (ts, origem, conteudo) VALUES (?, ?, ?)", (ts, origem, conteudo))
    conn.commit()
    conn.close()


def run_cmd(cmd: list[str], timeout: int = 10) -> str:
    try:
        res = subprocess.run(cmd, capture_output=True, text=True, timeout=timeout)
        return (res.stdout or res.stderr).strip()
    except Exception as e:
        return f"ERRO_CMD: {e}"


def falar(texto: str, ativo: bool = True):
    if not ativo:
        return
    try:
        subprocess.Popen(["termux-tts-speak", texto[:400]])
    except Exception:
        pass


def obter_bateria() -> str:
    out = run_cmd(["termux-battery-status"])
    try:
        d = json.loads(out)
        return f"Bateria: {d.get('percentage')}% | Status: {d.get('status')} | Temp: {d.get('temperature')}°C"
    except Exception:
        return out or "Termux:API de bateria indisponível."


def executar_acao_local(acao: str, extra: str = "") -> str:
    acao = (acao or "").lower().strip()
    if acao == "bateria":
        return obter_bateria()
    if acao == "lanterna_on":
        run_cmd(["termux-torch", "on"])
        return "Lanterna ativada."
    if acao == "lanterna_off":
        run_cmd(["termux-torch", "off"])
        return "Lanterna desativada."
    if acao == "vibrar":
        run_cmd(["termux-vibrate", "-d", "400"])
        return "Pulso háptico disparado."
    if acao == "nota" and extra:
        conn = sqlite3.connect(DB_PATH)
        cur = conn.cursor()
        cur.execute("INSERT INTO notas (ts, texto) VALUES (?, ?)", (datetime.datetime.now().isoformat(), extra))
        conn.commit()
        conn.close()
        return f"Nota registrada: {extra}"
    if acao == "whatsapp" and extra:
        msg = urllib.request.quote(extra)
        run_cmd(["termux-open-url", f"https://wa.me/?text={msg}"])
        return "WhatsApp aberto com o alerta."
    if acao == "status":
        return f"Sistema Soberano online. {obter_bateria()} | Banco: {DB_PATH}"
    return f"Ação não reconhecida: {acao}"


def motor_offline(prompt: str) -> str:
    p = prompt.lower()
    if "bateria" in p or "carga" in p or "temperatura" in p:
        return executar_acao_local("bateria")
    if "lanterna" in p and ("liga" in p or "acende" in p or "on" in p):
        return executar_acao_local("lanterna_on")
    if "lanterna" in p and ("desliga" in p or "apaga" in p or "off" in p):
        return executar_acao_local("lanterna_off")
    if "vibra" in p:
        return executar_acao_local("vibrar")
    if p.startswith("nota "):
        return executar_acao_local("nota", prompt[5:].strip())
    if p.startswith("whatsapp "):
        return executar_acao_local("whatsapp", prompt[9:].strip())
    if "status" in p or "relatório" in p or "relatorio" in p:
        return executar_acao_local("status")
    return (
        "Modo Deus Offline ativo (sem chave de API). Comandos diretos: "
        "bateria | status | lanterna on | lanterna off | vibrar | nota <texto> | whatsapp <texto>."
    )


def chamar_ollama(prompt: str, cfg: dict) -> str:
    payload = {
        "model": cfg.get("ollama_modelo", "qwen2.5:3b"),
        "prompt": f"{SYSTEM_PROMPT}\n\nUsuário: {prompt}\nAssistente:",
        "stream": False,
    }
    req = urllib.request.Request(
        cfg["ollama_url"],
        data=json.dumps(payload).encode("utf-8"),
        headers={"Content-Type": "application/json"},
        method="POST",
    )
    with urllib.request.urlopen(req, timeout=25) as resp:
        data = json.loads(resp.read().decode("utf-8"))
        return data.get("response", "").strip()


def chamar_gemini(prompt: str, api_key: str, model: str) -> str:
    url = f"https://generativelanguage.googleapis.com/v1beta/models/{model}:generateContent?key={api_key}"
    payload = {
        "systemInstruction": {"parts": [{"text": SYSTEM_PROMPT}]},
        "contents": [{"parts": [{"text": prompt}]}],
    }
    req = urllib.request.Request(
        url,
        data=json.dumps(payload).encode("utf-8"),
        headers={"Content-Type": "application/json"},
        method="POST",
    )
    with urllib.request.urlopen(req, timeout=30) as resp:
        data = json.loads(resp.read().decode("utf-8"))
        parts = data["candidates"][0]["content"]["parts"]
        return "".join(p.get("text", "") for p in parts)


def pensar(prompt: str, cfg: dict) -> tuple[str, str]:
    modo = cfg.get("modo", "AUTO").upper()
    api_key = os.environ.get("GEMINI_API_KEY", "").strip()

    if modo in ("AUTO", "OLLAMA"):
        try:
            return chamar_ollama(prompt, cfg), "OLLAMA_LOCAL"
        except Exception:
            if modo == "OLLAMA":

---

## Visão Geral

O **J.A.R.V.I.S. Mark LXXXV** é uma central de inteligência artificial e automação operacional construída em Python puro para rodar diretamente no Android, sem dependências pesadas, sem mensalidades e sem telemetria externa.

Ele transforma o aparelho em uma interface tática com resposta vocal em português, banco de dados SQLite persistente, varredura ativa de rede local, controle direto de hardware do dispositivo e ganchos prontos para integração física com microcontroladores ESP32, relés e domótica.

---

## Arquitetura dos Subsistemas

| Módulo | Classe Principal | Função Operacional |
| :--- | :--- | :--- |
| **Memória Persistente** | `MemoriaPersistente` | Banco SQLite (`jarvis_nucleo_memoria.db`) com histórico de diálogos, notas táticas, auditoria de protocolos e logs de telemetria. |
| **Interface Tática & Voz** | `InterfaceTaticaVocal` | Síntese de voz (`termux-tts-speak`), notificações HUD de alta prioridade, controle de brilho, volumes por canal, lanterna e clipboard. |
| **Telemetria & Armadura** | `TelemetriaSistema` | Leitura em tempo real de bateria, voltagem (mV), temperatura térmica (°C), armazenamento e matriz de estado do traje Mark LXXXV. |
| **Radar de Perímetro** | `RadarPerimetro` | Varredura multithread de hosts e portas abertas (`80, 443, 22, 8080, 5555, 1883`) na sub-rede Wi-Fi local. |
| **Barramento Hardware/IoT** | `BarramentoHardwareIoT` | Disparo de comandos HTTP para módulos ESP32, bancada, iluminação, clima, trancas e ponte OBD2 automotiva. |
| **Suíte Computacional** | `SuiteComputacional` | Processamento matemático por voz e gerador de chaves criptográficas de alta entropia com assinatura SHA-256. |
| **Protocolos Stark** | `ProtocolosStark` | Rotinas automatizadas de combate, clínica, limpeza de rastros, vigilância de rede e sinalização de emergência SOS. |
| **Ponte Neural Gemini** | `NucleoCognitivoGemini` | Raciocínio contextual com memória de curto prazo, personalidade fiel e modo de ditado cirúrgico sem vícios de linguagem. |

---

## Estrutura de Arquivos no Android

Todos os arquivos de dados, logs e configurações são armazenados automaticamente em `/sdcard/JARVIS_SYSTEM/`:

```text
~/.shortcuts/
└── jarvis_mark85_full.py          # Núcleo executável principal

/sdcard/JARVIS_SYSTEM/
├── README.md                      # Documentação oficial do sistema
├── jarvis_nucleo_memoria.db       # Banco de dados SQLite (conversas, notas, auditoria)
├── jarvis_telemetria_eventos.log  # Registro cronológico completo de eventos
├── jarvis_estado_armadura.json    # Matriz de estado operacional e calibração
├── jarvis_dispositivos_iot.json   # Mapa de IPs e endpoints ESP32 / Relés locais
└── JARVIS_NOTAS_TATICAS.txt       # Espelho em texto puro das notas registradas por voz
