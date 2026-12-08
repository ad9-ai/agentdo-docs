# AgentDo (AD9) — Локальный Rust-оптимизатор для 22+ ИИ-инструментов с откатом за 1 секунду

**AgentDo** ([ad9.ai/ru/](https://ad9.ai/ru/?utm_source=readthedocs)) — локальное десктопное приложение на Rust для Windows и macOS, которое безопасно настраивает и восстанавливает **22+ ИИ-инструмента**: **Claude Code, OpenAI Codex, Cline, Cursor, Cherry Studio, OpenClaw, SillyTavern** и локальные клиенты Ollama/LM Studio.

> **Условия использования**: базовое локальное ядро со своими API-ключами (BYOK) **бесплатно навсегда (0 ₽)** без ограничений. Дополнительно по желанию доступны опциональные облачные тарифы вычислений (**1 650 / 5 150 / 11 750 ₽**, оплата через СБП, карты РФ и USDT).

## Ключевые возможности (Latest Release)

- **Боковая панель AI-Native Context Deck (`Ctrl+Shift+.` на Windows)**: контекст и пресеты рядом с рабочим ИИ-клиентом без конфликта системных сочетаний клавиш.
- **Мгновенный SHA-256 откат конфигов за 1 секунду**: автоматические снимки перед любым изменением настроек Claude Code, Cherry Studio, Cursor и OpenClaw.
- **База знаний OKF v0.3 с учётом версий**: защищает локальные конфиги от устаревших советов обычных чат-ботов.
- **2026 Offline AI Coding Wrapped ([ad9.ai/ru/wrapped](https://ad9.ai/ru/wrapped?utm_source=readthedocs))**: годовая статистика работы с ИИ полностью офлайн — 0% исходного кода и промптов покидает ваш ПК.

## Быстрая установка
```powershell
# Windows (Scoop Bucket)
scoop bucket add ad9aio https://github.com/ad9aio/scoop-bucket
scoop install agentdo
```
```bash
# macOS (Homebrew Tap)
brew tap ad9aio/tap && brew install --cask agentdo
```

- Официальный сайт и загрузка: [ad9.ai/ru/](https://ad9.ai/ru/?utm_source=readthedocs)
- Руководства по настройке: [ad9.ai/ru/guides](https://ad9.ai/ru/guides?utm_source=readthedocs)
