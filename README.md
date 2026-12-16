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

**tj-core** – loads my house rules when a session starts: blunt voice, stack detection, interview first, prove it works, smallest change, ask before commit or deploy, finish with a plain summary.

| | |
|---|---|
| `/tj-core:interview` | Asks the questions that matter, then writes a spec to `.plans/`, plus a question list for the client |
| `/tj-core:plain` | Explains technical work for a client, project manager or developer. With no text, explains the current changes |
| `/tj-core:review` | Runs the reviewer on the current changes |
| `code-reviewer` agent | Review with rules for each stack. Checks the spec, can run the project's linters and tests, never edits |

**tj-design**

| | |
|---|---|
| `/tj-design:frontend-design` | Two directions to pick from, then builds one. Extends the look a site already has |
| `/tj-design:impeccable` | Full design workflow with commands: shape, critique, audit, polish and more. Brings 5 agents |
| `/tj-design:animate` | Builds one animation, or talks you out of it. `review` judges the motion already there |
| `/tj-design:better-ui` | Final polish on surfaces, icons and motion. `store` walks category to checkout |

**tj-marketing** – written for agency clients: stores and service businesses.

| | |
|---|---|
| `/tj-marketing:product-marketing` | Client context file. Run this first |
| `/tj-marketing:customer-research` | What customers think, starting with store data |
| `/tj-marketing:marketing-plan` | 90-day client plan, or 12 months on request. `ideas` picks from 139 tactics |
| `/tj-marketing:marketing-loops` | Recurring checks for retainers |
| `/tj-marketing:marketing-psychology` | Why buyers hesitate. `review` gives five fixes with the exact words |
| `/tj-marketing:content-strategy` | What to keep, fix and publish, with three ready briefs |
| `/tj-marketing:seo-audit` | Why it is not ranking, and where to fix it. `launch` for go-live checks, `ai` for AI answers |
| `/tj-marketing:programmatic-seo` | Pages at scale that are not thin, starting with 10 |
| `/tj-marketing:site-architecture` | Structure, URLs, navigation, migrations, redirect files |
| `/tj-marketing:analytics` | Tracking you can trust. `check` for a quick test, `report` for the client's month |

## Turn one on or off for a project

I keep `tj-core` on everywhere and the other two off until a project needs them.

```
claude plugin enable tj-design@tylerjohnson --scope project
claude plugin disable tj-design@tylerjohnson --scope project
```

Every enabled skill costs a little context in every session.

## Update

```
claude plugin marketplace update tylerjohnson
claude plugin update tj-core@tylerjohnson
claude plugin update tj-design@tylerjohnson
claude plugin update tj-marketing@tylerjohnson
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
