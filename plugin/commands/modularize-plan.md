---
description: Draft a read-only Instruction & Context Modularization (ICM) refactoring plan to slim bloated root instruction files, maximize prompt-cache hit rates, avoid 300s TTL cliffs, and add budget/effort cost hygiene.
---
Draft a strictly read-only **Instruction & Context Modularization (ICM)** blueprint for the current repository without modifying files automatically:

1. Inspect the repository's existing AI instruction files and custom harness loop configs (read-only, ignoring symlinks and files over 512 KiB).
2. Output review-ready Markdown blueprints in your response:
   - A proposed **< 2 KiB Root Router** containing only static architecture orientation, test/lint commands, and pointers to scoped docs/skills.
   - A **Stage-Scoped Documentation Map** (`docs/research/`, `docs/design/`, `docs/implementation/`) showing which bloated sections move where.
   - A list of **On-Demand Skill Candidates** for repeatable procedures currently paying per-turn context tax.
   - A **Prompt-Cache Prefix Order & Equation 2 Guardrail** keeping immutable rules first, moving volatile state out of always-loaded files, forbidding blind mid-context history rewrites (which invalidate cached prefixes and raise net spend), and specifying **pre-context tool-output compaction** (strip passing test lines, ANSI noise, and repeated output before context entry to cut `89%` unused test logs and `73%` unused tool outputs at zero cache penalty).
   - A **Cache-TTL Cadence Policy** avoiding the 5-minute (`300s`) cache TTL cliff (`< 270s` for warm cache loops or `1200s+` for amortized cold reads).
   - A **Context-Budget & Effort-Dial Policy** recommending per-step remaining token budget surfacing in custom loops (`78.6%` -> `95.4%` long-context accuracy) and defaulting routine tasks to `Low` or `Medium` effort while reserving `High` or `Max` (`6.4x` output burn for `< 2` points gain) for genuinely hard architecture or debugging.
3. Include a simple 3-task A/B verification checklist so the user can confirm real cached-input, output, and total-token savings after applying the blueprint manually.
