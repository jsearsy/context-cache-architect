# Documentation - Context & Prompt-Cache Architect (v1.1.0)

## Slash Commands
| Command | Purpose |
| :--- | :--- |
| `/context-cache-architect:audit-context` | Audits AI instruction and harness files (`CLAUDE.md`, `AGENTS.md`, `GEMINI.md`, `.cursorrules`, `.github/copilot-instructions.md`, and custom loop configs) for >4 KiB bloat, duplicated rules, prompt-cache busters, `300s` TTL cliffs, and budget/effort waste. |
| `/context-cache-architect:modularize-plan` | Generates a read-only ICM refactoring blueprint (`< 2 KiB` root router, stage-scoped docs map, on-demand skills, Equation 2 pre-context compaction guardrail, cache-TTL cadence policy, and budget/effort defaults). |

## Bundled Skill
- **`icm-context-architect`**: Guides Instruction & Context Modularization (ICM), prompt-cache prefix stability, pre-context compaction, TTL cliff avoidance, and frontier context-budget and effort-dial hygiene with strict read-only safety invariants.

## What Is New in v1.1.0
1. **Prompt-Cache Economics & Equation 2 Guardrail (UC Berkeley cost-efficiency study, Nov 2026):**
   - Cache reads represent `53% to 73%` of total agent spend in long sessions (`1.6x to 26x` quadratic cost growth from extra turns).
   - Never rewrite or trim *already-cached* mid-context history blindly: invalidating the prompt-cache prefix forces expensive cache writes and re-retrieval turns that can increase total cost.
   - Apply **pre-context tool-output compaction** (strip passing test lines, ANSI noise, and repeated output *before* it enters context, targeting the `89%` unused test-run logs and `73%` unused tool outputs) with zero cache-invalidation penalty.
2. **5-Minute (`300s`) Prompt-Cache TTL Cliff Rule:**
   - Default prompt-cache TTL is 5 minutes (`300s`). Never schedule polling or sleeps right at `300s` (worst of both worlds: paying the cache miss without amortizing it).
   - Either stay under `270s` (keep cache warm) or commit to `1200s+` (20 to 30 min amortized cold read).
3. **Frontier Context-Budget Surfacing & Effort-Dial Cost Hygiene (Claude Opus 5.6 / Sonnet 5.6 System Card, Dec 2026):**
   - Long-context coding benchmarks showed hiding remaining token budget caused `52%` context-exhaustion failures (`78.6%` accuracy), whereas surfacing remaining token budget per step jumped accuracy to `95.4%` (`+16.8` points). Always recommend surfacing remaining token budget in custom harnesses and agent loops.
   - Effort-dial rule: `Max` effort can burn `6.4x` more output tokens for `< 2` points of coding accuracy gain. Default to `Low` or `Medium` effort for routine work and reserve `High` or `Max` for genuinely hard architectural or debugging tasks.
