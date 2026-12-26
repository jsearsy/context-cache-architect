# Context & Prompt-Cache Architect

**Context & Prompt-Cache Architect** is a read-only advisor that audits repository AI instruction files for **context bloat, duplicated cross-client rules, and prompt-cache-busting volatility**, then drafts **Instruction & Context Modularization (ICM)** blueprints to cut uncached token spend across Claude, Cowork, and Claude Code.

Published by **Hypnotic Assembly LLC**.

## Included Components
- **Skill — `icm-context-architect`**: Encodes the 5-step ICM playbook (Layered `< 2 KiB` Root Router, Canonical Single-Source Policy + Thin Shims, Progressive Disclosure via On-Demand Skills, Prompt-Cache Prefix Stability, and Measured A/B Verification).
- **Command — `audit-context`**: Read-only audit that measures instruction file sizes, estimates per-turn token tax, detects duplicated rules across AI clients, and rates prompt-cache prefix stability.
- **Command — `modularize-plan`**: Generates a review-ready ICM refactoring blueprint without automatically modifying repository or system files.

## Privacy & Safety
This plugin contains exclusively UTF-8 Markdown instructions and runs 100% locally inside your Claude session. It makes zero network calls, stores no personal data, and never alters system or Claude configuration files.

## Source Repository
Source code, documentation, and issue tracking are hosted at [github.com/jsearsy/context-cache-architect](https://github.com/jsearsy/context-cache-architect).

## License
MIT License — Copyright 2026–2027 Hypnotic Assembly LLC.
