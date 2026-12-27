# Context & Prompt-Cache Architect (Claude Plugin v1.1.0)

Cut uncached LLM token spend and eliminate bloated, duplicated `CLAUDE.md`, `AGENTS.md`, `GEMINI.md`, and `.cursorrules` files using **Instruction & Context Modularization (ICM)**, **Equation 2 pre-context compaction**, **5-minute (`300s`) TTL cliff hygiene**, and **context-budget / effort-dial discipline**.

Published by **Hypnotic Assembly LLC**.

## Install in Claude Code
```bash
/plugin marketplace add jsearsy/context-cache-architect
/plugin install context-cache-architect@context-cache-architect
```

## Included Commands & Skill
- **`/context-cache-architect:audit-context`** - Read-only audit measuring byte/token overhead across AI instruction and harness files, flagging >4 KiB bloat, duplicated cross-client rules, prompt-cache-busting volatility, `300s` TTL cliffs, and budget/effort waste.
- **`/context-cache-architect:modularize-plan`** - Drafts a review-ready ICM refactoring blueprint (`< 2 KiB` root router, stage-scoped docs, on-demand skill candidates, Equation 2 pre-context compaction, TTL cadence policy, and budget/effort defaults).
- **Skill `icm-context-architect`** - Applies the 8-step ICM and prompt-cache cost-efficiency methodology across Claude, Cowork, and Claude Code.

## New in v1.1.0
- **Prompt-Cache Economics & Equation 2 Guardrail** (UC Berkeley cost-efficiency study, Nov 2026): Cache reads represent `53% to 73%` of long-session spend (`1.6x to 26x` quadratic turn cost). Avoid blind mid-context history rewrites that invalidate cached prefixes; apply **pre-context tool-output compaction** (`89%` unused test logs, `73%` unused tool outputs) with zero cache penalty.
- **5-Minute (`300s`) Prompt-Cache TTL Cliff Rule:** Avoid polling or sleeps near `300s`; stay under `270s` (warm cache) or commit to `1200s+` (20 to 30 min amortized cold read).
- **Context-Budget Surfacing & Effort-Dial Cost Hygiene** (Claude Opus 5.6 / Sonnet 5.6 System Card, Dec 2026): Surface remaining token budget per step in custom loops (`78.6%` -> `95.4%` long-context accuracy, eliminating `52%` context-exhaustion failures), and default to `Low`/`Medium` effort (`Max` burns `6.4x` more output tokens for `< 2` points gain).

## Measure Real Token & Prompt-Cache Savings (Companion Tool)
After slimming your instruction files, measure actual input, cached-input, and dollar savings across Claude, OpenAI, Gemini, and OpenRouter with **TokenGuard IDE** (local prompt-secret firewall + live token/cache telemetry):
- **Free Extension:** [Install TokenGuard IDE on VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=tokenguard-dev.tokenguard-ide)
- **Team Plan (10 Devs - $49/mo):** [Activate TokenGuard Team](https://buy.stripe.com/28E7sN0Pk5j99uldkrdfG00)
- **Org Plan (40 Devs - $149/mo):** [Activate TokenGuard Org](https://buy.stripe.com/3cIaEZ2XsaDt0XPgwDdfG01)

## Documentation & Trust
- [Documentation](DOCS.md) · [Privacy Policy](PRIVACY.md) · [Terms of Service](TERMS.md) · [Support](SUPPORT.md) · [Security](SECURITY.md)

## License
MIT © 2026-2027 Hypnotic Assembly LLC.
