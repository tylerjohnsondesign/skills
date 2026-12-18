# Skills plugin marketplace

**Status:** Built · **Date:** 2026-12-16 · **Stack:** Claude Code plugins

## Problem
Skills collected from several authors, with no shared voice or stack, and no easy way to carry them between machines.

## Decisions
| Decision | Choice | Why |
|---|---|---|
| Branding | Tyler Johnson as maintainer, original credits kept | The repo is public and the licenses require it |
| Structure | One marketplace, three plugins | Any one can be turned off per project to save context |
| Overlap | Bundle impeccable and frontend-design. ui-ux-pro-max dropped in version 2 | Two design skills are enough |
| Voice | Blunt and brief, verdict first | |
| Stack | Detect first, then assume WordPress with WooCommerce | Most of the work |
| Taste | Bold and graphic with no brief. No gradients, glass or default display fonts. Calm admin and checkout | |
| Workflow | Interview first, prove it works, smallest change, ask before commit or deploy | |
| Reach | SessionStart hook plus defaults in each skill | Rules apply even when no skill runs |
| Impeccable hooks | Left out | They fire on every edit, including backend work |
| Marketing audience | Agency clients | |

## Version 2
Each skill was reviewed and changes were approved one by one.

- **Removed:** ui-ux-pro-max, agentation, public-relations.
- **Merged:** ai-seo into seo-audit, marketing-ideas into marketing-plan.
- **Renamed:** ste to plain.
- **New modes:** `animate review`, `better-ui store`, `seo-audit launch` and `ai`, `analytics check` and `report`, `marketing-plan ideas`, `marketing-psychology review`.
- **New command:** `/tj-core:review`.
- **New house rules:** finish with a plain summary, and commits stay in the developer's name, never `.devcontainer/`.

## Version 3 (tj-core only)
The six-phase flow: Define, Plan, Build, Verify, Review, Ship.

| Decision | Choice |
|---|---|
| Build pace | Runs the whole approved plan. Stops when stuck or at a risky step |
| Commits | Plan approval covers one local commit per task on a feature branch. Push, merge and deploy each need a yes |
| Proof | Tests first where tests exist, recorded real checks where they do not |
| Added | `plan`, `build`, `verify`, `ship`, `next`, the `security-reviewer` agent |
| Renamed | `interview` to `define` |
| Left out | A debug skill, and the rest of agent-skills |

## Out of scope
More agents, the marketing skills not in the original set, and automatic upstream updates.

## Acceptance checks
- [x] `claude plugin validate --strict` passes for the marketplace and each plugin
- [ ] All three install from GitHub on a clean setup
- [ ] A new session loads the house rules
- [x] Every third-party skill has its license in the repo
