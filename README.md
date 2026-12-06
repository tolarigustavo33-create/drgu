cat << 'EOF' > /sdcard/JARVIS_SYSTEM/README.md
# J.A.R.V.I.S. — Protocolo Mark LXXXV (Android Sovereign Edition)

> *"Just A Rather Very Intelligent System — Arquitetura monolítica de voz, telemetria real, radar de perímetro e automação tática para Android."*

**Arquiteto & Comandante:** Artur Gustavo (Dr. Gustavo Tolari)  
**Núcleo Cognitivo:** Gemini Neural Engine  
**Plataforma:** Android Soberano (Termux + Termux:API + MacroDroid)  
**Status:** Em Produção (`Build 2026.12-Sovereign`)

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
