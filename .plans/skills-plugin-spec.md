# Skills plugin marketplace

**Status:** Built · **Date:** 2026-12-16 · **Stack:** Claude Code plugins

## Problem
Skills collected from several authors, with no shared voice or stack, and no easy way to carry them between machines.

## Decisions
| Decision | Choice | Why |
|---|---|---|
| Branding | Tyler Johnson as maintainer, original credits kept | The repo is public and the licenses require it |
| Structure | One marketplace, three plugins | Any one can be turned off per project to save context |
| Overlap | Bundle impeccable, ui-ux-pro-max and frontend-design | One install covers everything |
| Voice | Blunt and brief, verdict first | |
| Stack | Detect first, then assume WordPress with WooCommerce | Most of the work |
| Taste | Bold and graphic with no brief. No gradients, glass or default display fonts. Calm admin and checkout | |
| Workflow | Interview first, prove it works, smallest change, ask before commit or deploy | |
| Reach | SessionStart hook plus defaults in each skill | Rules apply even when no skill runs |
| Impeccable hooks | Left out | They fire on every edit, including backend work |
| Marketing audience | Agency clients | |

## Out of scope
Commands, more agents, the marketing skills not in the original set, and automatic upstream updates.

## Acceptance checks
- [x] `claude plugin validate --strict` passes for the marketplace and each plugin
- [ ] All three install from GitHub on a clean setup
- [ ] A new session loads the house rules
- [x] Every third-party skill has its license in the repo
