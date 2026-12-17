# Credits

I maintain and adapt this collection. I did not write all of it. Original copyright and license terms still apply to each skill below.

| Skill | Original author | License | License file |
|---|---|---|---|
| `animate` | Emil Kowalski, [emilkowalski/skills](https://github.com/emilkowalski/skills) | MIT | [LICENSE](plugins/tj-design/skills/animate/LICENSE) |
| `better-ui` | Jakub Krehel, [jakubkrehel/skills](https://github.com/jakubkrehel/skills) | MIT | [LICENSE](plugins/tj-design/skills/better-ui/LICENSE) |
| `frontend-design` | Anthropic | Apache 2.0 | [LICENSE.txt](plugins/tj-design/skills/frontend-design/LICENSE.txt) |
| `impeccable` and its 5 agents | Paul Bakaus, [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | Apache 2.0 | [LICENSE](plugins/tj-design/skills/impeccable/LICENSE), [NOTICE](plugins/tj-design/skills/impeccable/NOTICE.md) |
| All 10 skills in `tj-marketing` | Corey Haines, [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | MIT | [LICENSE](plugins/tj-marketing/LICENSE) |
| `plan`, `build`, `verify`, `review`, `ship`, the `security-reviewer` agent and parts of `define` | Addy Osmani, [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) | MIT | [LICENSE](plugins/tj-core/licenses/agent-skills-LICENSE) |
| `define` (was `interview`), `plain` (was `ste`) | Source not recorded | Not recorded | None |

## What I changed

- Rewrote the `SKILL.md` files for voice, structure and defaults for Laravel, WordPress, WooCommerce and React. Impeccable's was edited, not rewritten.
- Added new reference files for those stacks. Each skill's `based-on` field names its source.
- Removed pointers to skills and vendor links that are not part of this collection.
- **animate, better-ui:** one shared motion scale replaces two that disagreed.
- **impeccable:** based on version 4.13.16. Changed `SKILL.md` and added `reference/stacks.md`. Shortened the menu in `reference/routing.md`. Left out its automatic hooks. Scripts, agents and other references are unchanged.
- **Marketing skills:** moved the default reader from software founders to agency clients. Left out the evals. `ai-seo` is now part of `seo-audit`, and `marketing-ideas` is part of `marketing-plan`. Cut the loop catalog from 61 to 37. Replaced the example plan with one for a made-up store.

- **tj-core flow:** took the six phases from agent-skills and rewrote them much shorter around two shared files, with my approval and commit rules and checks for my stacks. The `security-reviewer` agent started from its security auditor.

Mine from scratch: the `code-reviewer` agent, the `next` command and the house rules.

Version 1 also carried `ui-ux-pro-max`, `agentation` and `public-relations`. I removed them in version 2.
