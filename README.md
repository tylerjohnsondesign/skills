# Tyler Johnson's Claude plugins

Skills, agents and house rules I carry into every Claude Code session. Built for Laravel, WordPress, WooCommerce and React.

## Install

```
claude plugin marketplace add tylerjohnsondesign/skills
claude plugin install tj-core@tylerjohnson
claude plugin install tj-design@tylerjohnson
claude plugin install tj-marketing@tylerjohnson
```

Inside a session, use `/plugin marketplace add` and `/plugin install` instead. Start a new session afterward.

## What is in it

**tj-core** – loads my house rules when a session starts: blunt voice, stack detection, interview first, prove it works, smallest change, ask before commit or deploy.

| | |
|---|---|
| `/tj-core:interview` | Asks the questions that matter, then writes a spec to `.plans/` |
| `/tj-core:ste` | Explains technical work for a client, project manager or developer |
| `code-reviewer` agent | Read-only review with rules for each stack |

**tj-design**

| | |
|---|---|
| `/tj-design:frontend-design` | Sets a distinct visual direction and builds it |
| `/tj-design:impeccable` | Full design workflow with commands: shape, critique, audit, polish and more. Brings 5 agents |
| `/tj-design:ui-ux-pro-max` | Searchable palettes, fonts, UX rules and stack guidelines. Needs Python 3 |
| `/tj-design:animate` | Builds one animation, or talks you out of it |
| `/tj-design:better-ui` | Final polish on surfaces, icons and motion |
| `/tj-design:agentation` | Adds a visual feedback toolbar to a React app |

**tj-marketing** – written for agency clients: stores and service businesses.

| | |
|---|---|
| `/tj-marketing:product-marketing` | Client context file. Run this first |
| `/tj-marketing:customer-research` | What customers think, starting with store data |
| `/tj-marketing:marketing-plan` | 90-day client plan, or 12 months on request |
| `/tj-marketing:marketing-ideas` | 139 tactics, filtered to the client |
| `/tj-marketing:marketing-loops` | Recurring checks for retainers |
| `/tj-marketing:marketing-psychology` | Why buyers hesitate, page by page |
| `/tj-marketing:content-strategy` | What to publish, sized to the hours available |
| `/tj-marketing:public-relations` | Local and trade press |
| `/tj-marketing:seo-audit` | Why it is not ranking, and where to fix it |
| `/tj-marketing:ai-seo` | Getting cited in AI answers |
| `/tj-marketing:programmatic-seo` | Pages at scale that are not thin |
| `/tj-marketing:site-architecture` | Structure, URLs, navigation, migrations |
| `/tj-marketing:analytics` | Tracking you can trust, starting with the purchase funnel |

## Turn one off for a project

```
claude plugin disable tj-marketing@tylerjohnson --scope project
```

Every enabled skill costs a little context in every session.

## Update

```
claude plugin marketplace update tylerjohnson
claude plugin update tj-core@tylerjohnson
```

## Add something

| Add | Put it in |
|---|---|
| Skill | `plugins/<plugin>/skills/<name>/SKILL.md`. The `name` must match the folder |
| Command | `plugins/<plugin>/commands/<name>.md` |
| Agent | `plugins/<plugin>/agents/<name>.md` |
| Always-on rule | `plugins/tj-core/house-rules.md`. Keep it short, since it loads every time |

Then:

1. Raise `version` in that plugin's `.claude-plugin/plugin.json`. **Without this, installed copies do not update.**
2. Check it: `claude plugin validate --strict plugins/<plugin>`
3. Try it without installing: `claude --plugin-dir plugins/<plugin>`
4. Commit and push.

This repo is public. Keep client names, keys and private URLs out of it.

## Credits

Most of these skills began as other people's work, which I adapted. Sources and licenses are in [CREDITS.md](CREDITS.md).
