# AgentDo (AD9) 日本語ガイド — 22以上のローカルAIツールを1秒ロールバック＆日本語IME誤送信防止で最適化

**AgentDo**（[ad9.ai/ja/](https://ad9.ai/ja/?utm_source=readthedocs)）は、**Claude Code / OpenAI Codex / Cline / Cursor / Cherry Studio / OpenClaw / SillyTavern** など22以上のローカルAIツールを安全に最適化・復旧できる、Rust製のローカルファースト・デスクトップアプリです。ローカルBYOKコア機能は**永久無料（$0）**で利用できます（任意クラウド計算プランも別途選択可能）。

## 日本の開発者・エンジニアに選ばれる理由（Latest Release）

1. **日本語IMEの `Ctrl+.` を絶対に奪わない `Ctrl+Shift+.` 右側 Context Deck**
   - Windows環境で日本語IMEの句読点切替と衝突しない専用ショートカットを採用。
2. **3層日本語IME誤送信防止（`isComposing + Ref + keyCode 229`）**
   - 変換確定の `Enter` で未完成プロンプトが誤送信されるストレスを根絶。`Enter / Cmd・Ctrl+Enter / Shift+Enter` もワンクリック切替可能。
3. **1秒 SHA-256 設定スナップショット＆ロールバック**
   - Claude Code・OpenClaw・Cherry Studio の設定破損や文字化けクラッシュから1秒で完全復元。
4. **OKF v0.3 バージョン認識ナレッジ & 2026 オフライン AI Coding Wrapped**
   - ソースコードやプロンプトを1バイトもクラウドに送らず、2026年のローカルAI開発レポートを作成（[ad9.ai/en/wrapped](https://ad9.ai/en/wrapped?utm_source=readthedocs)）。

## インストール
```bash
# macOS (Homebrew Tap)
brew tap ad9aio/tap && brew install --cask agentdo
```
```powershell
# Windows (Scoop Bucket)
scoop bucket add ad9aio https://github.com/ad9aio/scoop-bucket
scoop install agentdo
```

- 公式サイト・無料ダウンロード：[ad9.ai/ja/](https://ad9.ai/ja/?utm_source=readthedocs)
- 技術ガイド集：[ad9.ai/ja/guides](https://ad9.ai/ja/guides?utm_source=readthedocs)
- Zenn 公式スクラップ：[zenn.dev/agentdo](https://zenn.dev/agentdo)
