# Context & Prompt-Cache Architect (Claude Plugin)

Cut uncached LLM token spend and eliminate bloated, duplicated `CLAUDE.md`, `AGENTS.md`, `GEMINI.md`, and `.cursorrules` files using **Instruction & Context Modularization (ICM)**.

Published by **Hypnotic Assembly LLC**.

## Install in Claude Code
```bash
/plugin marketplace add jsearsy/context-cache-architect
/plugin install context-cache-architect@context-cache-architect
```

## Included Commands & Skill
- **`/context-cache-architect:audit-context`** — Read-only audit measuring byte/token overhead across AI instruction files, flagging >4 KiB bloat, duplicated cross-client rules, and prompt-cache-busting timestamps.
- **`/context-cache-architect:modularize-plan`** — Drafts a review-ready ICM refactoring blueprint (`< 2 KiB` root router, stage-scoped docs, on-demand skill candidates, stable cache prefix order).
- **Skill `icm-context-architect`** — Applies the 5-step ICM methodology across Claude, Cowork, and Claude Code.

## Measure Real Token & Prompt-Cache Savings (Companion Tool)
After slimming your instruction files, measure actual input, cached-input, and dollar savings across Claude, OpenAI, Gemini, and OpenRouter with **TokenGuard IDE** (local prompt-secret firewall + live token/cache telemetry):
- **Free Extension:** [Install TokenGuard IDE on VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=tokenguard-dev.tokenguard-ide)
- **Team Plan (10 Devs — $49/mo):** [Activate TokenGuard Team](https://buy.stripe.com/28E7sN0Pk5j99uldkrdfG00)
- **Org Plan (40 Devs — $149/mo):** [Activate TokenGuard Org](https://buy.stripe.com/3cIaEZ2XsaDt0XPgwDdfG01)

## Documentation & Trust
- [Documentation](DOCS.md) · [Privacy Policy](PRIVACY.md) · [Terms of Service](TERMS.md) · [Support](SUPPORT.md) · [Security](SECURITY.md)

## License
MIT © 2026–2027 Hypnotic Assembly LLC.
