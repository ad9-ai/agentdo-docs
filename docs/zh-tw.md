# AgentDo (AD9) 繁體中文指南 — 22+ 本機 AI 工具 1 秒 SHA-256 回滾與注音 IME 3 層防誤觸

**AgentDo**（[ad9.ai/zh-tw/](https://ad9.ai/zh-tw/?utm_source=readthedocs)）是由 **AD9** 打造的本機優先 Rust 桌面最佳化工具，專為 **Claude Code、Codex、Cline、Cursor、Cherry Studio、OpenClaw、SillyTavern** 等 22 款以上本機 AI 開發與對話工具設計。本機 BYOK 核心功能**永久免費（$0）**，另有選配雲端算力方案供彈性使用。

## 最新版本核心亮點 (Latest Release)

1. **右側並排 AI-Native Context Deck（Windows 專屬 `Ctrl+Shift+.`）**：絕不搶佔注音／倉頡輸入法 `Ctrl+.` 標點快捷鍵。
2. **注音／中文 IME 3 層組字防誤送（`isComposing + Ref + keyCode 229`）**：徹底解決組字按 `Enter` 誤送半截指令的痛點，支援一鍵切換送出鍵模式。
3. **1 秒 SHA-256 設定快照與無損回滾**：改寫本機 JSON/TOML 設定前自動鎖定雜湊快照，設定改壞一鍵秒復原。
4. **2026 離線 AI Coding Wrapped（100% 本機零上傳）**：不外傳任何程式碼與提示詞，一鍵產出專屬年度 AI 開發戰報（[ad9.ai/zh/wrapped](https://ad9.ai/zh/wrapped?utm_source=readthedocs)）。

## 快速安裝
```bash
# macOS (Homebrew)
brew tap ad9aio/tap && brew install --cask agentdo
```
```powershell
# Windows (Scoop)
scoop bucket add ad9aio https://github.com/ad9aio/scoop-bucket
scoop install agentdo
```

- 官方網站與免費下載：[ad9.ai/zh-tw/](https://ad9.ai/zh-tw/?utm_source=readthedocs)
- 實戰排錯教學：[ad9.ai/zh-tw/guides](https://ad9.ai/zh-tw/guides?utm_source=readthedocs)
