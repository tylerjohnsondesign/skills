---
name: next
description: "Shows where each piece of work in .plans/ stands and the exact command to run next."
argument-hint: "[topic, default: everything open]"
disable-model-invocation: true
metadata:
  maintainer: Tyler Johnson
  version: "3.0.0"
---

# Next

Read only. Change nothing and start nothing.

**Topic:** $ARGUMENTS

## 1. Look

Read every `*-spec.md` and `*-plan.md` in `.plans/`. For each plan with a branch, check git: does the branch exist, what was its last commit, and is anything uncommitted?

The file and the code can disagree. Trust what git shows, and say so. Commits made after the **Review** commit mean it is no longer reviewed. `.plans/` files do not count.

## 2. Work out the next step

| State | Next |
|---|---|
| Spec `Draft` | Answer its open questions, then approve it |
| Spec `Approved`, no plan | `/tj-core:plan <topic>` |
| Plan `Draft` | Read it and say yes or what to change |
| `Approved` or `Building` | `/tj-core:build <topic>` |
| `Built` | `/tj-core:verify <topic>` |
| `Verified` | `/tj-core:review <topic>` |
| `Reviewed` | `/tj-core:ship <topic>` |
| `Shipped` | Nothing. Leave it out, and count it at the end |
| Has a **Blocked** line | Whatever clears it, and who can |

A spec with no status came from an older version. Treat it as `Draft` unless the code shows it was built, and say you are guessing.

## 3. Report

One open item: say it in three lines. Several: a table, with the one closest to done first.

| Work | Phase | Last finished | Waiting on | Run |
|---|---|---|---|---|

Then one line: which to do first, and why. Finish what is started before opening something new.

Nothing open? Say so, and point to `/tj-core:define`.
