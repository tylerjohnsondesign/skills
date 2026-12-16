---
name: interview
description: "Interviews you in depth about a feature, project or vague idea, then writes a spec to .plans/. Use before building anything new in Laravel, WordPress, WooCommerce or React, or when asked to scope, spec, plan or think through a request."
argument-hint: "[what you want to build]"
allowed-tools: AskUserQuestion, Read, Grep, Glob, Write, Agent
metadata:
  maintainer: Tyler Johnson
  version: "2.0.0"
---

# Interview

Find the decisions that would cost a rebuild if guessed wrong. Get answers. Write the spec. No code in this skill.

**The request:** $ARGUMENTS

If that is blank, use what the conversation already says. If there is nothing there either, ask what we are building.

## 1. Read first

Never ask what the repo can answer. Before the first question, check:

- CLAUDE.md, README, existing specs in `.plans/`
- The stack: `composer.json`, `artisan`, `package.json`, theme `style.css`, plugin headers, `theme.json`, a `woocommerce/` template folder
- How the project already does the nearest similar thing

State what you found in two or three lines, then start. If a finding settles a question, report it as settled instead of asking.

## 2. Ask in rounds

Use `AskUserQuestion`, up to 4 questions per round. Let each round build on the last.

| Round | Settles |
|---|---|
| 1. Shape | Who uses it, what changes for them, what is out of scope, what done looks like |
| 2. Structure | Data, permissions, where it lives in the code, what it touches |
| 3. Edges | Failure, empty, slow, duplicate, concurrent, mobile, existing data |
| 4. Shipping | Rollout, rollback, migration, who tests, what gets measured |

Load [references/question-banks.md](references/question-banks.md) for the detected stack and pick from it. It is a menu, not a script.

**What makes a question worth asking**

- The answer changes what gets built. If both answers lead to the same code, drop it.
- It names the tradeoff. "Store it as order meta, or a custom table you can report on?" beats "How should we store it?"
- It has a recommendation when you have one. Put it first and mark it "(Recommended)".
- It stands alone. Say what you found in the repo inside the question when it matters.

**Push back.** If an answer contradicts an earlier one, breaks something in the repo, or costs far more than it looks, say so and ask again. Agreeing with a bad answer is a failed interview.

## 3. Know when to stop

Stop when you could hand the spec to another developer and they would have no blocking question. A small feature takes 1–2 rounds, a large one 4–6. Do not pad.

**Questions only the client can answer.** Do not guess these and do not stall on them. Collect them as you go: prices, policies, legal wording, who approves, account access, brand rules. Put the default you would use next to each one, and keep going.

If told to wrap up early, write the spec and put every unanswered decision under **Open questions** with the default you would pick.

## 4. Write the spec

Save to `<cwd>/.plans/<topic>-spec.md`. `<cwd>` is the project being worked on, and `<topic>` is a short kebab-case slug, such as `gift-card-balance-spec.md`. Use the absolute path, and never save under `~/.claude/`. If that file exists, read it and ask before replacing it.

```markdown
# <Feature>

**Status:** Draft · **Date:** YYYY-MM-DD · **Stack:** <detected>

## Problem
Who has it, what it costs them, why now.

## Decisions
| Decision | Choice | Why |

## What we are building
Behavior from the user's side, step by step.

## Out of scope
What someone might expect here and will not get.

## How it works
Data, entry points, files to add or change, hooks, routes or endpoints, permissions.

## Edge cases
| Case | Behavior |

## Rollout
Order of work, migration, flag, rollback.

## Acceptance checks
- [ ] Something a person can do and see pass or fail

## Open questions
Each with the default used if nobody answers.
```

## 5. Write the client questions

Only if you collected any. Save them to `<cwd>/.plans/<topic>-client-questions.md`, separate from the spec, ready to paste into an email.

- Ten at most, the ones that block work first.
- Plain words. No file names, plugin names or acronyms the client has not used.
- One question each, with why it matters in half a sentence, and choices where there are choices.
- Say what happens if they do not answer: "If we do not hear back, we will use free shipping over $75."

```markdown
# Questions about <feature in plain words>

We need these answers by <date or stage>.

1. **<Question>** <Why it matters.> <Choices, or what we will do by default.>
```

The same items stay in the spec under **Open questions**, marked `Client`.

## 6. Hand off

Reply with the path, the client question list if there is one, the three decisions that matter most, and any open question that blocks work. Do not start building until told to.
