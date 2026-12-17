---
name: review
description: "Reviews current changes, a branch, a PR or a file with fresh reviewers: code always, security when the change is sensitive. Then fixes what is chosen and offers to simplify the new code. Use after verify, before merging, or when asked for a code review."
argument-hint: "[file, branch, PR number or topic, default: current work]"
metadata:
  maintainer: Tyler Johnson
  version: "3.0.0"
  based-on: "code-review-and-quality and code-simplification from addyosmani/agent-skills (MIT), modified by Tyler Johnson"
---

# Review

Phase 5 of 6. A second read by someone who did not write it. Also works alone on any change.

**Target:** $ARGUMENTS

## 1. Set the target

Nothing named: use the open plan in `.plans/`, its branch against the main branch. No plan: the uncommitted changes, including untracked files. None of those: the current branch against its base. Say what is being reviewed.

If the work has a plan that is not `Verified`, say so and suggest `/tj-core:verify` first. Review anyway if asked.

## 2. Start the reviewers

- **Always:** the `tj-core:code-reviewer` agent.
- **At the same time,** the `tj-core:security-reviewer` agent, if the change touches logins, permissions, payments, uploads, customer data, webhooks, database queries with outside input, or any public form, route or endpoint. Not sure? Run it.

**Already reviewed?** If the plan's **Review** section holds findings for this exact commit and nothing is uncommitted, do not run the reviewers again. Pick up from those findings at step 4.

Start both in one message so they run together. Give each the target, the project path, the spec and plan paths, and who else is reviewing. Leave out your opinion of the code and why you wrote it that way. The point is a read that is not anchored on yours.

## 3. One verdict

Merge the reports. Same problem found twice is one finding, at the higher level.

**Block** for any Critical or High. **Fix then ship** for Medium or Low. **Ship** for nothing worth changing.

Then every finding, worst first, with file and line. Combine their "Not checked" lists and keep them. Disagree with a finding? Show it, say why, and let Tyler decide. Never drop one quietly.

Reviewing someone else's pull request? Stop here. Post nothing to it without a yes.

With a plan, write the date, commit, verdict and every finding under **Review** now, marked `Open`. The answer may come in another session.

**Ask which findings to fix, and end the turn.** No findings: go to step 5.

## 4. Fix what was chosen

1. **Fix the cause,** nothing else. Where tests exist, add one that fails without the fix.
2. **Rerun** the project's checks and any acceptance check the fix could affect. Update its evidence.
3. **Commit** the code to the feature branch if the plan was approved. Otherwise ask. Leave `.plans/` out unless the project already tracks it.
4. **Was it Critical, High or a large fix? Start the `tj-core:code-reviewer` agent on that commit,** and `tj-core:security-reviewer` too if it is a security fix. Passing tests do not replace this, and neither does your own reading of it. Wait for the result.

Two rounds at most. If it still fails, the design is the problem, so go back to `/tj-core:plan`.

## 5. Offer to simplify

Only once nothing Critical or High is open. Read the new code once more and look for:

- Code that can go: unused options, helpers used once, checks for things that cannot happen
- Nesting that an early return would flatten
- Names that need a comment to make sense
- Something the project or framework already does

List up to five, each with what it saves, and ask. None worth it? Say so in one line.

**Same behavior, exactly.** Same results, errors and side effects. Only code from this change. Tests must pass without being edited. Rerun the checks, and commit separately from the fixes.

## 6. Finish

Update **Review** in the plan: the current commit, and each finding as `Fixed in <commit>` or `Accepted`. Set `Reviewed` only when all of these are true:

- The work was already verified.
- Every finding is fixed or accepted.
- Every Critical or High fix has a reviewer agent's result from step 4 written next to it.
- Every accepted Critical or High has Tyler's reason next to it. "I accept everything" is not a reason. Missing one? Leave that finding `Open` and the status alone, ask "Why is it okay to ship this?", and end the turn.

**Accepted findings carry Tyler's reason, in Tyler's own words.** Never invent one. Medium and Low never need one: write "no reason given" and do not ask.

Read the plan file back before reporting. The status you report is the one in the file.

Next step: `/tj-core:ship`, which only Tyler starts.
