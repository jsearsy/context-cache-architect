# Context & Prompt-Cache Architect

**Context & Prompt-Cache Architect** (v1.1.0) is a read-only advisor that audits repository AI instruction and harness files for **context bloat, duplicated cross-client rules, prompt-cache-busting volatility, 300s TTL cliff traps, and budget/effort waste**, then drafts **Instruction & Context Modularization (ICM)** blueprints to cut uncached token spend across Claude, Cowork, and Claude Code.

Published by **Hypnotic Assembly LLC**.

## Included Components
- **Skill (`icm-context-architect`)**: Encodes the 8-step ICM and cost-efficiency playbook (Layered `< 2 KiB` Root Router, Canonical Single-Source Policy + Thin Shims, Progressive Disclosure via On-Demand Skills, Prompt-Cache Prefix Stability, Equation 2 Pre-Context Compaction Guardrail, 5-Minute `300s` Prompt-Cache TTL Cliff Rule, Context-Budget Surfacing + Effort-Dial Hygiene, and Measured A/B Verification).
- **Command (`audit-context`)**: Read-only audit that measures instruction file sizes, estimates per-turn token tax, detects duplicated rules across AI clients, checks Equation 2 cache-invalidation and `300s` TTL hazards, and audits budget-surfacing and effort-dial hygiene.
- **Command (`modularize-plan`)**: Generates a review-ready ICM, pre-context compaction, TTL cadence, and budget/effort blueprint without automatically modifying repository or system files.

## Privacy & Safety
This plugin contains exclusively UTF-8 Markdown instructions and runs 100% locally inside your Claude session. It makes zero network calls, stores no personal data, and never alters system or Claude configuration files.

## Source Repository
Source code, documentation, and issue tracking are hosted at [github.com/jsearsy/context-cache-architect](https://github.com/jsearsy/context-cache-architect).

## License
MIT License - Copyright 2026-2027 Hypnotic Assembly LLC.
