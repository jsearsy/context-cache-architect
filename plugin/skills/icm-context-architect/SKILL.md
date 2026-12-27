---
name: icm-context-architect
description: Read-only auditor for repository AI instruction files that detects context bloat (>4 KiB), duplicated cross-client rules, prompt-cache-busting volatility, TTL cliff traps, and budget/effort waste, and drafts Instruction & Context Modularization (ICM) blueprints.
---
# ICM Context & Prompt-Cache Architect

Audit repository AI guidance files safely and design **Instruction & Context Modularization (ICM)** architectures so coding agents load minimal relevant context while preserving prompt-cache hit rates and controlling total token spend.

## Safety & Scope Invariants
- Inspect only project instruction files (root instruction guides, cursor/windsurf rules, copilot instructions, and harness loop configs) and skill directory names.
- Ignore symlinks, skip files over 512 KiB, never execute discovered skill contents during auditing, and never print secrets or raw sensitive snippets.
- Treat byte-to-token estimates (~4 bytes per token) as heuristics rather than exact tokenizer counts.
- Keep audits and blueprints strictly read-only: output proposed refactors for manual review and application.

## ICM Playbook (Apply in Order)
1. **Layered Context Routing (`< 2 KiB` Root Router):** When always-loaded root instruction files exceed **4 KiB**, slim the root file into a concise routing index (repo map, verification commands, static safety invariants) and move deep playbooks into stage-scoped folders (`docs/research/`, `docs/design/`, `docs/implementation/`).
2. **Canonical Single-Source Policy + Thin Shims:** When long rules (>= 60 chars normalized) repeat across multiple AI clients, pick one canonical policy document and draft 3 to 5 line pointer shims for secondary clients.
3. **Progressive Disclosure via On-Demand Skills:** Move repeatable procedures (deploy checklists, migrations, release workflows) out of always-loaded root context into on-demand skills for minimal idle metadata overhead.
4. **Prompt-Cache Prefix Stability:** Keep static invariants at the top of root instruction files and move volatile timestamps, sprint checklists, or rapidly changing logs out of the static prefix so prompt caches stay warm.
5. **Prompt-Cache Economics & Equation 2 Guardrail (UC Berkeley cost-efficiency study, Nov 2026):** Cache reads represent `53% to 73%` of total agent spend in long sessions, and extra turns compound cost quadratically (`1.6x to 26x`). Never rewrite or trim *already-cached* mid-context history blindly: invalidating the prompt-cache prefix forces costly cache writes and re-retrieval turns that can raise total cost. Instead, apply **pre-context tool-output compaction** (strip passing test lines, ANSI noise, and repeated output *before* context entry, targeting the `89%` unused test logs and `73%` unused tool outputs) with zero cache-invalidation penalty.
6. **5-Minute (`300s`) Prompt-Cache TTL Cliff Rule:** Default prompt-cache TTL is 5 minutes (`300s`). Never schedule polling or sleeps right at `300s` (worst of both worlds: paying a cache miss without amortizing it). Stay under `270s` (warm cache) or commit to `1200s+` (20 to 30 min amortized cold read).
7. **Context-Budget Surfacing & Effort-Dial Hygiene (Claude Opus 5.6 / Sonnet 5.6 System Card, Dec 2026):** Hiding remaining token budget in long-context coding benchmarks caused `52%` context-exhaustion failures (`78.6%` accuracy), whereas surfacing remaining token budget per step jumped accuracy to `95.4%` (`+16.8` points); always surface remaining budget in custom harnesses/loops. For effort dials, `Max` effort can burn `6.4x` more output tokens for `< 2` points of coding gain; default to `Low` or `Medium` effort for routine work and reserve `High`/`Max` for genuinely hard architecture or debugging.
8. **Measured A/B Verification:** Compare total input, cached input, output, and retry tokens across 3 matched tasks before and after compaction to verify real savings.
