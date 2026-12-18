---
name: ship
description: "Go or no-go, then push, merge and deploy with a yes for each."
argument-hint: "[topic, default: the reviewed plan]"
disable-model-invocation: true
metadata:
  maintainer: Tyler Johnson
  version: "3.0.0"
  based-on: "shipping-and-launch and git-workflow-and-versioning from addyosmani/agent-skills (MIT), modified by Tyler Johnson"
---

# Ship

Phase 6 of 6. Get it live without surprises, and know how to take it back.

**Topic:** $ARGUMENTS

Running this command is not a yes to any release step. Each one is asked for below.

A whole new site, redesign or migration? Also run `/tj-marketing:seo-audit launch`.

## 1. Go or no-go

Read the plan and spec, then look at the real state. Do not take the file's word for it.

| Check | No-go when |
|---|---|
| Plan is `Reviewed` | It is not. Name the missing phase |
| Code matches what was reviewed | There are later commits, or uncommitted changes outside `.plans/` and `.devcontainer/` |
| Project checks | Tests, lint or build fail when run now |
| Evidence | An acceptance check failed, or an important one was not checked |
| Findings | A Critical or High is open and was not accepted in writing |
| The diff | Has secrets, debug code, test data, `.plans/` files that should stay private, or changes nobody asked for |
| Rollback | Nobody can say how to undo it |

Start with **Go** or **No-go**. On a Go, list every accepted Critical or High right under it, with what could go wrong. Nobody should ship one because they forgot it. No-go: give the reasons and the command that fixes each, then stop. Tyler can override a no-go. Write down what was accepted.

## 2. Find out how this project deploys

Look in `.github/workflows/`, host config files, deploy scripts and the README. Work out what a push or merge sets off. **On many sites, merging to main is the deploy.** If so, say that when asking about the merge.

Cannot tell? Ask. Never guess a deploy command.

## 3. Write the release plan

Five lines or so, saved under **Release** in the plan. Steps, rollback and checks per stack are in [references/release-by-stack.md](references/release-by-stack.md).

- **What goes live,** in one sentence
- **Order:** backup, code, database, caches
- **Rollback:** exact steps, how long it takes, and what it cannot undo
- **Roll back if:** the signs that decide it, such as checkout failing or new errors in the log
- **When:** not during a sale, a busy hour or late on a Friday, unless it is fixing something worse

**Git does not undo database changes.** If the release changes data, a fresh backup that someone knows how to restore is part of the plan.

## 4. Release, one yes at a time

Ask, wait, do it, report. Then ask for the next.

1. **Push and open a pull request.** Title and text say what changed, why, how it was tested and how to undo it, for a reviewer who was not here. No Claude attribution in the title or text.
2. **Merge.** Say what it sets off. Wait for the automatic checks to pass first.
3. **Deploy,** if it is a separate step. Name the site and the environment.

A yes covers the step it was given for. Leave out steps the project does not use. Never force push, skip checks or work around a failed one. If something fails halfway, stop, say what state things are in, and give the choices.

No access to deploy? Hand over the exact steps and the checks for after. Do not mark it shipped until someone confirms it is live.

## 5. Check it live

Right after, look only. No test orders, form entries or data changes on a live site without a yes.

- The changed page or feature loads and shows the new version, in a private window
- The main path next to it still works: home, login, cart, checkout page
- No new errors in the log or browser console
- Queues and scheduled jobs still run, if they were touched

A rollback sign shows up? Say so at once and recommend rolling back. It still needs a yes.

## 6. Close it out

- Record the date, commit, how it was checked and anything still being watched under **Release**.
- Set the plan and the spec to `Shipped`, once it is confirmed live.
- List the spec's **Later** ideas and what was **Noticed, not touched**. Ask if any should be defined next.
- Offer to delete the feature branch. Ask first.

End with the **Summary for my PM** from the house rules.
