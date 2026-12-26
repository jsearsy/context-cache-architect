---
description: Run a read-only audit of repository AI instruction files for >4 KiB context bloat, duplicated cross-client rules, and prompt-cache-busting volatility.
---
Perform a read-only Instruction & Context Modularization (ICM) audit of the current repository:

1. Locate project AI instruction files (root instruction files, cursor/windsurf rules, copilot instructions) while skipping symlinks and files over 512 KiB. Never print secrets.
2. Measure each file's byte size and estimated per-turn token overhead (~4 bytes per token), flagging any always-loaded file over **4 KiB**.
3. Detect duplicated policy blocks repeated across multiple AI client entry points.
4. Detect **prompt-cache busters** inside the static prefix (timestamps, dates, active task logs, or frequently churned TODO lists placed near the top of always-loaded instruction files).
5. Output a crisp **Context & Prompt-Cache Scorecard** with:
   - File inventory table (file, size KiB, estimated tokens/turn, status)
   - Duplicated-rule findings (count and affected files, without printing secrets)
   - Prompt-cache stability rating (`HIGH`, `MEDIUM`, `LOW`)
   - Top 3 prioritized ICM optimizations with estimated token reduction.
