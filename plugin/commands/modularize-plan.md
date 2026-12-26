---
description: Draft a read-only Instruction & Context Modularization (ICM) refactoring plan to slim bloated root instruction files and maximize prompt-cache hit rates.
---
Draft a strictly read-only **Instruction & Context Modularization (ICM)** blueprint for the current repository without modifying files automatically:

1. Inspect the repository's existing AI instruction files (read-only, ignoring symlinks and files over 512 KiB).
2. Output review-ready Markdown blueprints in your response:
   - A proposed **< 2 KiB Root Router** containing only static architecture orientation, test/lint commands, and pointers to scoped docs/skills.
   - A **Stage-Scoped Documentation Map** (`docs/research/`, `docs/design/`, `docs/implementation/`) showing which bloated sections move where.
   - A list of **On-Demand Skill Candidates** for repeatable procedures currently paying per-turn context tax.
   - A **Prompt-Cache Prefix Order** keeping immutable rules first and volatile state out of always-loaded files.
3. Include a simple 3-task A/B verification checklist so the user can confirm real cached-input and total-token savings after applying the blueprint manually.
