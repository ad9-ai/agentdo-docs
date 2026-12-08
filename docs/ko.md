# AgentDo (AD9) 한국어 가이드 — 22+ 로컬 AI 툴 1초 SHA-256 롤백 & 한글 IME 오발송 방지

**AgentDo**([ad9.ai/ko/](https://ad9.ai/ko/?utm_source=readthedocs))는 **Claude Code, Codex, Cline, Cursor, Cherry Studio, OpenClaw, SillyTavern** 등 22개 이상의 로컬 AI 툴을 안전하게 최적화하는 Rust 기반 로컬 퍼스트 데스크톱 앱입니다. 로컬 BYOK 핵심 기능은 **영구 무료($0)**이며, 필요 시 선택형 클라우드 컴퓨팅 플랜을 추가할 수 있습니다.

## 핵심 기능 (Latest Release)

- **우측 사이드바이사이드 AI-Native Context Deck (`Ctrl+Shift+.`)**: 한/영 입력기 단축키와 충돌하지 않는 전용 단축키로 즉시 호출.
- **3중 한글 IME 조합 보호 (`isComposing + Ref + keyCode 229`)**: 한글 조합 중 `Enter` 오발송 문제를 원천 차단하고 전송 키 모드를 자유롭게 전환.
- **1초 SHA-256 설정 스냅샷 & 롤백**: Windows 11 한글 경로 및 UTF-8 BOM 설정 파손 시 1초 만에 원복.
- **2026 오프라인 AI Coding Wrapped**: 코드·프롬프트 외부 유출 0%로 연말 AI 개발 리포트 생성.

## 빠른 설치
```bash
# macOS (Homebrew)
brew tap ad9aio/tap && brew install --cask agentdo
```
```powershell
# Windows (Scoop)
scoop bucket add ad9aio https://github.com/ad9aio/scoop-bucket
scoop install agentdo
```

- 공식 다운로드: [ad9.ai/ko/](https://ad9.ai/ko/?utm_source=readthedocs)
- 트러블슈팅 가이드: [ad9.ai/ko/guides](https://ad9.ai/ko/guides?utm_source=readthedocs)
