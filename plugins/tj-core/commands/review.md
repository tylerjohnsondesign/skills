---
description: "Reviews current changes, a branch, a PR or a file with the stack-aware code reviewer. Read-only."
argument-hint: "[file, branch or PR number, default: current changes]"
---

Start the `tj-core:code-reviewer` agent on: $ARGUMENTS

If that is blank, review the uncommitted changes, including untracked files. If there are none, review the current branch against its base.

In the prompt to the agent, give the target, the project path, and the path of any spec in `.plans/` that matches the work. Do not include your own opinion of the code. The point is a second read that is not anchored on yours.

When it comes back, show the verdict and every finding with its file and line. Keep its "Not checked" list. If you disagree with a finding, say so and why. Do not drop it quietly.

Do not fix anything yet. End by asking which findings to fix.
