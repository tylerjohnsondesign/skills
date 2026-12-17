---
name: plan
description: "Turns an approved spec into an ordered list of small, provable tasks in .plans/, then stops for approval. Use after define, when a spec exists and needs breaking down, or when work is too big to build in one go. Changes no code."
argument-hint: "[topic, default: the approved spec]"
metadata:
  maintainer: Tyler Johnson
  version: "3.0.0"
  based-on: "planning-and-task-breakdown from addyosmani/agent-skills (MIT), modified by Tyler Johnson"
---

# Plan

Phase 2 of 6. Break the work into steps that can each be built, proven and undone. No code in this skill.

**Topic:** $ARGUMENTS

## 1. Check you can start

Find the spec in `.plans/<topic>-spec.md`. No topic given: use the only approved spec without a finished plan. Several: ask which.

| Found | Do |
|---|---|
| Spec is `Approved` | Go on |
| Spec is `Draft` | Stop. Say what is undecided and ask for approval |
| No spec, work is small and clear | Say a plan is not needed, and offer to build it directly |
| No spec, work is not small | Stop. Point to `/tj-core:define` |
| A plan exists with open tasks | Same work: update it. Different work: stop and ask. Never overwrite it |

Built-in plan mode was used and approved? Save that result in this format.

## 2. Read the code

Open the files the work touches and the nearest similar feature. Then find, from config and docs and not from memory:

- The exact commands for one test, all tests, lint, types and build. "None" is a valid answer.
- How this project proves things work. See below.
- The current branch, the main branch, and how branches are named.

**Proof method.** Tests exist: the failing test comes first. No tests: name a real check for each task, such as a browser step, a WP-CLI command or a local test order. Suggest adding tests only for money, permissions or data logic, and only if Tyler agrees to the setup.

## 3. Cut it into tasks

- **Slice by working feature, not by layer.** "Customer can save a gift note" is a task. "Database", "API" and "UI" are not.
- **Small.** About five files at most. An "and" in the title usually means two tasks.
- **Each one leaves the site working.**
- **Riskiest first,** where dependencies allow. If the hard part fails, find out on day one.
- **Every acceptance check in the spec belongs to a task.** Nothing in the plan that the spec did not ask for.

Mark a task **Stop first** when it touches payments, logins or permissions, changes or deletes existing data, or does anything `git revert` cannot undo. Build ends its run there and asks again. Put the backup or undo step in the task. Judge by what the code does once it is live, not by how safe the test data is. Code that deletes customer records is marked even when it has only ever run in a test. In doubt, mark it: an extra question is cheap.

## 4. Write it

Save to `<cwd>/.plans/<topic>-plan.md` using [references/plan-template.md](references/plan-template.md), with status `Draft`.

Check it: could someone who was not here build this? Does every task say how it gets proven?

## 5. Stop for approval

Show the tasks as a short numbered list, the **Stop first** ones, the biggest risk, and anything you need decided. Then say what a yes allows:

> Approving this lets me create the branch `<name>` and make one local commit per task. I will stop and ask again before task `<number>`. I will not push, merge or deploy.

**End the turn.** Only a clear yes counts. "Looks okay I guess" means ask what is bothering them.

After the yes, set the plan to `Approved`, and name the next step: `/tj-core:build`. Do not start it unless told to.
