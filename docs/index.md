# AgentDo (AD9) — Local-First Rust Desktop Optimizer for 22+ AI Tools

**AgentDo** ([ad9.ai](https://ad9.ai/en/?utm_source=readthedocs)) is a local-first Rust desktop optimizer and AI-Native Context Deck by **AD9** for macOS and Windows. It helps developers, researchers, and power users configure, rescue, and get more out of **22+ local AI coding and chat tools**—including **Claude Code, OpenAI Codex CLI, Cline, Cursor, Windsurf, Cherry Studio, OpenClaw, SillyTavern, LM Studio, and Ollama clients**—without uploading source code, prompts, or API keys to third-party servers.

> **Licensing & Pricing Note**: AgentDo's core local BYOK desktop app is **Free Forever ($0)** (proprietary Rust desktop binary; public setup blueprints & SHA-256 verified installers live at [github.com/ad9aio/AgentDo](https://github.com/ad9aio/AgentDo)). Optional AD9 cloud compute plans ($16.43 / $51.43 / $117.14 USD) are strictly optional for teams that want hosted compute alongside local BYOK workflows.

---

## Core Capabilities (Latest Release)

1. **AI-Native Side-by-Side Context Deck (`Ctrl+Shift+.` on Windows / `Cmd+Shift+.` on macOS)**
   - Opens a dedicated right-hand context deck beside your active AI client without stealing your keyboard focus.
   - Deliberately uses `Ctrl+Shift+.` on Windows so it never hijacks Chinese/Japanese IME punctuation switching (`Ctrl+.`).
2. **3-Layer CJK IME Composition Guardrails**
   - Combines `isComposing`, composition state ref tracking, and `keyCode 229` protection with instant switching between `Enter`, `Cmd/Ctrl+Enter`, and `Shift+Enter` send modes.
3. **1-Second SHA-256 Config Snapshot & Rollback**
   - Automatically snapshots JSON, TOML, YAML, and `.env` configurations before applying any fix across Claude Code, OpenClaw, Cherry Studio, Cursor, and Cline—making recovery from broken configs or UTF-8 BOM crashes instantaneous.
4. **OKF v0.3 Version-Aware Knowledge Engine**
   - Prevents stale 6-month-old chatbot advice from breaking your current local AI client configs by grounding fixes in version-aware blueprints.
5. **9 Built-In Pro Presets ([ad9.ai/en/magic](https://ad9.ai/en/magic?utm_source=readthedocs))**
   - One-click workflows for Claude Code token audits, SillyTavern 200-turn memory locks, long-PDF citation pinning, and local model routing.
6. **2026 Offline AI Coding Wrapped ([ad9.ai/en/wrapped](https://ad9.ai/en/wrapped?utm_source=readthedocs))**
   - Generates a shareable year-end AI coding report 100% locally with zero prompt or repository uploads.

---

## Quick Install (Verified SHA-256 Package Managers)

### macOS (Homebrew Tap)
```bash
brew tap ad9aio/tap
brew install --cask agentdo
```

### Windows (Scoop Bucket)
```powershell
scoop bucket add ad9aio https://github.com/ad9aio/scoop-bucket
scoop install agentdo
```

### Direct Installers & Guides
- Official Website & Smart OS Download: [ad9.ai/en/](https://ad9.ai/en/?utm_source=readthedocs)
- Troubleshooting & Setup Guides: [ad9.ai/en/guides](https://ad9.ai/en/guides?utm_source=readthedocs)
- Public Release Checksums & Blueprints: [github.com/ad9aio/AgentDo](https://github.com/ad9aio/AgentDo)
