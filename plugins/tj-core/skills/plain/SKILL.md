---
name: plain
description: "Rewrites or explains technical ideas in clear, plain language for a client, project manager or developer. Use when an explanation is confusing, vague or full of jargon, when a client needs to understand technical work, or to explain the current code changes. With no text given, it explains the current git diff."
argument-hint: "[text or topic, default: current changes] [for client | pm | developer]"
metadata:
  maintainer: Tyler Johnson
  version: "2.0.0"
---

# Plain English

The reader gets it on the first pass, and nothing in it is wrong.

**Explain this:** $ARGUMENTS

**Nothing to explain was given?** Explain the current changes. Read `git diff HEAD` and any untracked files. If that is empty, use the last commit and say so. Read enough of the surrounding code to know what the change does for a person, then describe that. Do not narrate the diff file by file unless the reader is a developer. If only a reader was named, such as "for client", this still applies. Not a git project? Ask what to explain.

Never put passwords, keys or customer details from a diff into the explanation.

## 1. Pick the reader

Use the one named. Otherwise infer it from where the text is going, and say which you picked.

| Reader | Wants to know | Leave out | Terms |
|---|---|---|---|
| **Client** | What it means for the business, what it costs, what they must do | File names, function names, internal debate | Translate them all |
| **Project manager** | Status, risk, what is blocked, who acts next, by when | Implementation detail that changes no date or cost | Keep common ones, define the rest |
| **Developer** | Cause, exact behavior, where, how to verify | Basics they already know | Keep the exact term |

## 2. Write it

- Open with what it does or what happened, and why it matters.
- One main idea per sentence. Most sentences under 20 words.
- Name the actor. "The plugin deletes the cache", not "the cache is cleared".
- State cause and effect directly. Put steps in the order they happen.
- Use the same word for the same thing every time.
- Expand an acronym the first time.
- Keep what is confirmed, what is assumed and what you recommend apart. Label each.
- Use one concrete example when the idea is abstract.
- Use a list for steps or parallel items. Use prose when ideas depend on each other.
- Cut filler, intensifiers and decorative jargon.

Never trade accuracy for brevity. If something is unknown, say so, and say what would settle it.

## 3. Translate for clients

| Developer says | Client reads |
|---|---|
| Cache | A saved copy of the page that loads faster. It can show old content until it refreshes |
| Staging | A private copy of your site where we test changes |
| Deploy | Put the change on your live site |
| Regression | Something that used to work and now does not |
| Plugin conflict | Two add-ons are interfering with each other |
| Technical debt | Past shortcuts that make new work slower |
| API | The connection that lets two systems share data |
| Webhook | An automatic message one system sends another when something happens |
| Migration | Moving your data or site from one place to another |
| Downtime | The time visitors cannot use your site |
| DNS change | Updating the address book that points your domain to your site. It can take hours to reach everyone |
| N+1 query | The page asks the database the same kind of question many times, so it loads slowly |

## Example

**Before:** "We hit a race condition in the stock reduction hook under concurrent checkout, causing oversells. Implementing row-level locking should mitigate."

**Client:** "Two customers could buy the last item at the same moment, and your store accepted both orders. We are changing checkout so it handles them one at a time. The second customer will see that the item is sold out."

**Project manager:** "Simultaneous checkouts can oversell low-stock items. The fix is written and needs testing on staging before release. Until then, the store can still oversell."

**Developer:** "Concurrent checkouts both read stock before either one writes it, so both pass the check. Lock the stock row for the read and write. Verify with two parallel checkouts against a product with stock of 1."

## 4. Check it

- Every "it", "this" and "they" points at one clear thing.
- Every term is defined or familiar to this reader.
- Each step says what changes and why.
- The reader knows what happens next, and whether they must do anything.

