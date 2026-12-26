# Documentation — Context & Prompt-Cache Architect

## Slash Commands
| Command | Purpose |
| :--- | :--- |
| `/context-cache-architect:audit-context` | Audits AI instruction files (`CLAUDE.md`, `AGENTS.md`, `GEMINI.md`, `.cursorrules`, `.github/copilot-instructions.md`) for >4 KiB bloat, duplicated rules, and prompt-cache busters. |
| `/context-cache-architect:modularize-plan` | Generates a read-only ICM refactoring blueprint (`< 2 KiB` root router, stage-scoped docs map, on-demand skills, and cache-prefix ordering). |

## Bundled Skill
- **`icm-context-architect`** — Guides Instruction & Context Modularization (ICM) and prompt-cache prefix stability with strict read-only safety invariants.
