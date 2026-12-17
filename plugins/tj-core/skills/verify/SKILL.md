---
name: verify
description: "Proves finished work does what its spec says, with recorded evidence for every acceptance check, by using it for real on local or staging. Use after build, or when asked to test, confirm or prove that something works in WordPress, WooCommerce, Laravel or React."
argument-hint: "[topic or feature, default: the built plan]"
metadata:
  maintainer: Tyler Johnson
  version: "3.0.0"
  based-on: "test-driven-development, browser-testing-with-devtools and the definition of done from addyosmani/agent-skills (MIT), modified by Tyler Johnson"
---

# Verify

Phase 4 of 6. Try to show that it does not work. What survives is verified.

**Topic:** $ARGUMENTS

## 1. Check you can start

Read the spec first, then `.plans/<topic>-plan.md`. Take the acceptance checks from the **spec**. Reading the code first makes you test what was built instead of what was asked for.

- Plan is `Built`: go on.
- Tasks still open: stop. Point to `/tj-core:build`.
- No plan or spec: ask what should be true, or take it from the request. Write the checks down before testing.

**Where.** Local or staging, with test accounts and the payment gateway in test mode. Never place a test order, send email to real customers or change data on a live site. Cannot tell which one you are on? Stop and ask.

## 2. Test it like a person

For each acceptance check, use the feature the way its user would. Passing unit tests support a check. They do not replace it.

Then try to break it, with only the cases that fit:

- Empty, too long, wrong type, special characters
- Twice: double click, reload, back button
- Wrong person: logged out, lower role, someone else's record
- Missing: no data, service down, slow response
- Phone width, and keyboard only
- The feature next door still works

Stack list: [references/checks-by-stack.md](references/checks-by-stack.md). Use only the parts this change touches.

No browser tool? Use `curl`, WP-CLI, `tinker` or the test runner for what they can show. List the rest as not checked, with steps Tyler can follow in two minutes.

## 3. Record it

Fill in **Evidence** in the plan:

| Acceptance check | Result | Evidence |
|---|---|---|
| Guest can add a gift note at checkout | Pass | Order 1042 on local, note shown on the order screen and in the email |
| Note over 200 characters is refused | **Fail** | 240 characters saved. No error |
| Note shows on the packing slip | Not checked | The packing slip plugin is not installed locally |

- **Evidence is something you saw:** a command and its output, a screenshot, an order number, a query result.
- "Should work", "looks right" and "the code handles it" are not evidence. Mark those **Not checked**.
- Never change a check so that it passes. If the spec is wrong, say so.
- No customer details, passwords or keys.

## 4. Deal with failures

- **Small miss:** find the cause, fix it, rerun that check and anything the fix touches. Commit it to the feature branch if the plan was approved. Keep the first result in the table: "Failed, fixed in `abc123`, now passes."
- **Missing piece or wrong design:** do not patch around it. Say what is wrong and go back to `/tj-core:plan`.
- **Risky fix** (payments, permissions, data): ask first.

## 5. Finish

Set the status to `Verified` only when nothing is failing. Work with no plan file just gets the report.

Start the report with one line: **Works**, **Works except** or **Does not work**. Then failures, then **Not checked** and why, then the table. If something important was not checked, say it before the good news.

Next step: `/tj-core:review`.
