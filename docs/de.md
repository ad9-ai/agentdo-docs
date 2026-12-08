# AgentDo (AD9) — Lokaler Rust-Desktop-Optimierer für 22+ KI-Tools mit 1-Sekunden-SHA-256-Rollback

**AgentDo** ([ad9.ai/de/](https://ad9.ai/de/?utm_source=readthedocs)) ist eine Local-First-Desktop-App in Rust für macOS und Windows, die **22+ lokale KI-Coding- und Chat-Tools** — darunter **Claude Code, Codex, Cline, Cursor, Cherry Studio, OpenClaw und SillyTavern** — sicher konfiguriert, prüft und wiederherstellt. Der lokale BYOK-Kern ist **dauerhaft kostenlos ($0)**; optionale Cloud-Compute-Pläne ($16.43 / $51.43 / $117.14) sind rein freiwillig.

## Highlights (Latest Release)

- **Side-by-Side AI-Native Context Deck (`Ctrl+Shift+.` / `Cmd+Shift+.`)**: Direkte Konfigurationshilfe neben dem aktiven KI-Tool ohne Fensterwechsel.
- **1-Sekunden-SHA-256-Rollback**: Automatischer Snapshot vor jeder JSON/TOML-Änderung schützt vor defekten Agent-Konfigurationen.
- **OKF v0.3 Versions-Wissensengine**: Verhindert fehlerhafte Konfig-Änderungen durch veraltete Chatbot-Antworten.
- **100% Offline AI Coding Wrapped**: Datenschutzfreundlicher Jahresrückblick ohne Code- oder Prompt-Upload ([ad9.ai/en/wrapped](https://ad9.ai/en/wrapped?utm_source=readthedocs)).

## Schnellinstallation
```bash
# macOS (Homebrew)
brew tap ad9aio/tap && brew install --cask agentdo
```
```powershell
# Windows (Scoop)
scoop bucket add ad9aio https://github.com/ad9aio/scoop-bucket
scoop install agentdo
```

- Offizielle Website: [ad9.ai/de/](https://ad9.ai/de/?utm_source=readthedocs)
- Anleitungen & Troubleshooting: [ad9.ai/de/guides](https://ad9.ai/de/guides?utm_source=readthedocs)
