# Judy

**Local-first executive AI assistant for Windows — voice, desktop tools, and outreach, all on your PC.**

<p align="center">
  <img src="Judy/thumbnail.jpg" alt="Judy 3D assistant preview" width="280" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.11+-00ffc6?style=for-the-badge&logo=python&logoColor=00ffc6&labelColor=0d1117" alt="Python 3.11+" />
  <img src="https://img.shields.io/badge/PySide6-Qt-00ffc6?style=for-the-badge&logo=qt&logoColor=00ffc6&labelColor=0d1117" alt="PySide6" />
  <img src="https://img.shields.io/badge/Windows-Desktop-00ffc6?style=for-the-badge&logo=windows&logoColor=00ffc6&labelColor=0d1117" alt="Windows" />
  <img src="https://img.shields.io/badge/Local--first-Ollama%20%2B%20Cloud-00ffc6?style=for-the-badge&labelColor=0d1117" alt="Local-first AI" />
</p>

## Overview

Judy is a Python + PySide6 desktop assistant that runs locally on Windows. A first-run setup wizard configures the app, then you talk to Judy in a dark, HUD-style workspace with a 3D avatar, voice wake-word listening, and tools that can search files, launch apps, and draft outreach — after you approve risky actions.

AI can run against a local [Ollama](https://ollama.com) instance, an OpenAI-compatible cloud endpoint, or a hybrid of both. API keys are stored in Windows Credential Manager via `keyring`, not in the repo.

## Features

- **Voice I/O** — wake-word listening ("Judy" / "Hey Judy"), push-to-talk, and spoken replies via Azure Neural voices (`edge-tts`), optional OpenAI or ElevenLabs TTS when a key is configured, and a Windows SAPI fallback
- **AI Core** — provider modes: local (Ollama), cloud (OpenAI-compatible `/chat/completions`), or hybrid; the settings UI can store provider keys (OpenAI, Anthropic, Gemini, Groq, OpenRouter, ElevenLabs) in Windows Credential Manager
- **Command Center** — chat conversations, 3D hologram/avatar status, system telemetry gauges, and a setup-complete desktop shell
- **Agents, tasks, calendar, memory, and workflows** — create agents, assign tasks, schedule milestones, store facts, and browse a visual memory map
- **Knowledge base** — local SQLite FTS5 index of PDF, DOCX, TXT, Markdown, CSV, and log files, with resumable scans and one-click open
- **Desktop tools** — web search, app launcher (Chrome, Edge, VS Code, Office, and other known apps, or a custom executable), system info, PowerShell/shell commands (with confirmation), screenshots, and file create/read/open
- **Lead Finder & outreach** — search and save business leads to a local SQLite database, export to CSV, generate pitch drafts from built-in templates (Web Design & Digital Upgrade, AI Automation & Operations, Client Acquisition & Growth, Quick Follow-Up), send via SMTP, or open a pre-filled `mailto:` in the default mail client
- **Windows desktop integration** — system tray, start minimized, launch at login, `--background` tray launch, and multiple UI themes

## Tech stack

| Area | Technology |
|------|------------|
| Language | Python 3.11+ |
| UI | PySide6 (Qt), optional Qt WebEngine for the 3D avatar |
| AI | Ollama (local) and OpenAI-compatible cloud APIs |
| Voice | `edge-tts`, SpeechRecognition, sounddevice, Windows SAPI |
| Data | Local SQLite (`leads.sqlite3`, `files.sqlite3` FTS5) |
| Secrets | `keyring` → Windows Credential Manager |
| Packaging | PyInstaller + Inno Setup (`installer/Judy.iss`) |

## Project structure

```
├── run_judy.py              # Dev entrypoint
├── pyproject.toml           # Package metadata and dependencies
├── src/judy/                # Application package
│   ├── main.py              # App bootstrap and setup wizard
│   ├── ui.py                # Main window, sidebar pages, 3D widget
│   ├── assistant.py / ai.py # Conversation + provider clients
│   ├── voice.py             # Wake word, STT, TTS
│   ├── tools.py             # Desktop, search, lead, and file tools
│   ├── lead_finder.py / email_client.py
│   ├── file_index.py        # Local document index
│   ├── agents_manager.py / calendar_manager.py
│   ├── memory_manager.py / workflow_manager.py
│   └── config.py            # Settings + credential helpers
├── Judy/                    # 3D avatar assets (GLB, viewer)
├── scripts/build_windows.ps1
├── installer/Judy.iss
└── tests/
```

## Getting started

Requires **Python 3.11+** on Windows.

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -e .
python run_judy.py
```

Or run the package entrypoint:

```powershell
python -m judy.main
```

After an editable install, the `judy` console script is also available.

Optional extras:

```powershell
pip install -e ".[semantic]"   # sentence-transformers
pip install -e ".[dev]"        # pytest, PyInstaller
pytest
```

Windows installer build (dev machine):

```powershell
.\scripts\build_windows.ps1
# Then compile installer\Judy.iss with Inno Setup 6
```

Settings and databases live under your Windows user profile (via `platformdirs`):

- Configuration: `%LOCALAPPDATA%\Judy\config.json`
- Leads: `%LOCALAPPDATA%\Judy\leads.sqlite3`
- File index: `%LOCALAPPDATA%\Judy\files.sqlite3`

## Environment variables

These are optional. Keys can also be saved in-app to Windows Credential Manager. **Do not put secrets in the repo.**

| Name | Used for |
|------|----------|
| `OPENAI_API_KEY` | Cloud chat / OpenAI TTS |
| `ANTHROPIC_API_KEY` | Anthropic / Claude provider key |
| `GEMINI_API_KEY` | Gemini provider key |
| `GROQ_API_KEY` | Groq provider key |
| `OPENROUTER_API_KEY` | OpenRouter provider key |
| `ELEVENLABS_API_KEY` | ElevenLabs TTS |

SMTP credentials and the primary cloud API key are stored with `keyring` (service names `Judy` / `Judy_LLM`), not as env files.

## Author

**Moaz Munawar**

- Portfolio: [moazmalik.com](https://moazmalik.com)
- GitHub: [@Moaz007Malik](https://github.com/Moaz007Malik)
- LinkedIn: [linkedin.com/in/moaz-munawar](https://www.linkedin.com/in/moaz-munawar/)
