---
description: Run a read-only audit of repository AI instruction and harness files for >4 KiB context bloat, duplicated cross-client rules, prompt-cache-busting volatility, 300s TTL cliff traps, and budget/effort waste.
---
Perform a read-only Instruction & Context Modularization (ICM) audit of the current repository:

1. Locate project AI instruction files and custom harness loop configs (root instruction files, cursor/windsurf rules, copilot instructions, agent loop scripts or settings) while skipping symlinks and files over 512 KiB. Never print secrets.
2. Measure each file's byte size and estimated per-turn token overhead (~4 bytes per token), flagging any always-loaded file over **4 KiB**.
3. Detect duplicated policy blocks repeated across multiple AI client entry points.
4. Detect **prompt-cache busters** inside the static prefix (timestamps, dates, active task logs, or frequently churned TODO lists placed near the top of always-loaded instruction files), as well as any instructions or harness rules that rewrite or trim *already-cached* mid-context history blindly (Equation 2 cache-invalidation trap; cache reads drive `53% to 73%` of long-session spend and extra turns scale cost `1.6x to 26x`).
5. Flag uncompacted test/tool output piping (`89%` of test-run logs and `73%` of tool outputs go unused) and recommend **pre-context tool-output compaction** (strip passing lines, ANSI noise, and repeated output before context entry for zero cache-invalidation penalty).
6. Flag polling or sleep intervals scheduled near the **5-minute (`300s`) prompt-cache TTL cliff** (recommend staying under `270s` for a warm cache or jumping to `1200s+` for amortized cold reads).
7. Check custom harnesses and agent loops for **context-budget blindness** (hiding remaining token budget caused `52%` context-exhaustion failures at `78.6%` accuracy vs `95.4%` when surfaced per step) and **effort-dial waste** (hardcoded `Max` effort burning `6.4x` more output tokens for `< 2` points of coding gain; recommend `Low`/`Medium` default and `High`/`Max` only for genuinely hard architecture or debugging).
8. Output a crisp **Context & Prompt-Cache Scorecard** with:
   - File inventory table (file, size KiB, estimated tokens/turn, status)
   - Duplicated-rule findings (count and affected files, without printing secrets)
   - Prompt-cache stability & TTL hygiene rating (`HIGH`, `MEDIUM`, `LOW`)
   - Budget-surfacing & effort-dial readiness (`READY`, `NEEDS_TUNING`, `NOT_APPLICABLE`)
   - Top 3 prioritized ICM and cost-efficiency optimizations with estimated token reduction.
