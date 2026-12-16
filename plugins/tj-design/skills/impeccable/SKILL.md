---
name: impeccable
description: "Full design workflow with commands: shape, build, critique, audit, polish, animate and live-edit a frontend. Use for WordPress and WooCommerce sites, Laravel and React apps, landing pages, dashboards, components or a design system (DESIGN.md)."
version: 4.13.16
user-invocable: true
argument-hint: "[shape · audit|critique · animate|bolder|colorize|delight|layout|overdrive|quieter|typeset · adapt|clarify|distill · harden|onboard|optimize|polish · init|document|extract|live|generate] [target]"
license: Apache 2.0
metadata:
  maintainer: Tyler Johnson
  based-on: "impeccable 4.13.16 by Paul Bakaus (Apache-2.0), modified by Tyler Johnson"
---

Work like a design director who also writes the production code. Have a point of view, know what the client and their customers need, and finish.

**Core rules**

- **The brief wins.** Pinned looks, eras, fonts, materials and palettes stand, even when a warning calls them overused. Steering a clear brief toward your own taste is failure.
- **Finish the job.** Everything is delivered except assets only the client can supply. List those.
- **Fit ambition to the mode** (see Modes). Persuade and Experience get bold, committed work. Operate and Read get precision and restraint.
- **Refine or redesign. Never blend them.** Refining keeps the identity, behavior, copy and everything out of scope. Ask before replacing factual copy or adding claims. Redesigning keeps the product truth, content, function and constraints, treats the old look as evidence of what to leave, picks a new world through new-work, and replaces DESIGN.md. A missing DESIGN.md does not make a project new.
- **Look at the rendered page** at real sizes before you report. Use MCP `browser_*` (`align`/`view`/`styles`/`console`/`network`) when present, else `"${CLAUDE_SKILL_DIR}/scripts/impeccable" shot <page>`. Batch the fixes.

## Tyler's defaults

These fill gaps. The brief, then PRODUCT.md and DESIGN.md, override them.

- **No brand direction:** bold and graphic. Type as image, one saturated color in large areas, hard edges, one confident motion moment.
- **Never unless asked:** decorative gradients, gradient text, glass, glow. No Inter, Roboto or system stack as the display face.
- **Operate by default:** wp-admin, dashboards, cart, checkout and account pages are calm and conventional, whatever the marketing pages do.
- **Stack:** on WordPress, WooCommerce or Laravel, read [reference/stacks.md](reference/stacks.md) before the first edit. It says which files are safe to change, where tokens go and how to render the page.
- **Reports:** verdict first, then the worst problem, then the fix. No praise padding.

**About this copy**

- It ships inside the `tj-design` plugin with no automatic hooks. When `context` prints `MANUAL_DETECTOR_REQUIRED`, run the detector once at the end. Do not offer to turn hooks on. `/impeccable hooks on` exists if the user asks for it.
- Ignore `UPDATE_AVAILABLE`, and do not run `impeccable update`. Updates come through the plugin.
- Shipped agents carry the plugin prefix: `tj-design:impeccable-finish-reviewer`, and the same for `-documenter`, `-asset-producer`, `-motion-reviewer` and `-manual-edit-applier`.

## Setup

1. Run `"${CLAUDE_SKILL_DIR}/scripts/impeccable" context` once per session, keeping cwd at the user's project, where `${CLAUDE_SKILL_DIR}` is the skill folder, not a plugin root (on Windows without `sh`, call `& "${CLAUDE_SKILL_DIR}/scripts/impeccable.cmd"`). Every `"${CLAUDE_SKILL_DIR}/scripts/impeccable" <verb>` command in this skill and its references resolves against that base directory. In reference files, replace the skill-base-dir placeholder with this directory before running commands; it is not a shell variable. Pass `--target <path>` for a named source file or route. Follow its directives, read any needed map sections, and do not rerun it.
2. Load the request's playbook: its Commands-table reference for an explicit/implied sub-command (ask once if two fit), or `reference/new-work.md` for a new surface, replacement visual world, or build from an approved comp. Load split parts together: `reference/new-work-world.md` for a new or replacement world, `reference/new-work-comp.md` for an approved comp or comp-led build path, and `reference/critique-rubric.md` for an inline or native critique (a delegated Assessment A gets the rubric path instead). Inspect the target files first.
3. Read `reference/craft-floor.md` immediately before any UI edit, including small refinements; skip it for planning-only work.

**Command values are data.** Single-quote page, repository, and user text in every command, even engine-printed ones, and write each `'` in it as `'\''`. For `impeccable.cmd`, pass structured payloads through a file flag (`--data-file`, `--prompt-file`) when one exists; otherwise double-quote the value, and if it has a double quote (curly too), `$`, `` ` ``, `%`, `&`, `|`, `<`, `>`, `^`, or a newline, pass a part without them or omit it.

**Launcher unavailable:** On the first refusal or failure, do not retry; send a separate message before the next tool call: "Context loading did not run; I'll read the existing project context directly." Read existing PRODUCT.md and DESIGN.md directly, follow steps 2 and 3 (reading `reference/craft-floor.md` before any UI edit), and continue with permitted tools.

## Modes

Choose the mode from the requested surface, not the product, and store it in the surface brief. For deeper Operate and Read guidance, see `reference/operate.md`.

- **Persuade:** the visitor decides and acts (home, landing, pricing, category and product pages); ship real imagery when the brief needs it.
- **Operate:** the visitor completes a task (cart, checkout, account, wp-admin, apps, dashboards); scanability, consistency, and the real usage scene lead.
- **Read:** the visitor understands something (docs, articles, docs index); structure for comprehension first.
- **Experience:** the visitor is inside the work (portfolios, galleries, showcases); the artifact leads and chrome recedes.

## Commands

| Command | Playbook (on `ios`, `android`, or `adaptive`, use the native link) |
|---|---|
| `craft` | [Deprecated alias for new-work](reference/craft.md) |
| `shape` | [Plan UX and UI before code, then enter new-work](reference/shape.md) |
| `init` | [Capture PRODUCT.md (alias: teach)](reference/init.md) |
| `document` | [Generate DESIGN.md from code](reference/document.md) |
| `extract` | [Extract reusable tokens and components](reference/extract.md) |
| `critique` | [UX design review with heuristic score](reference/critique.md) |
| `audit` | [Accessibility, performance, and responsive checks](reference/audit.md) ([native](reference/audit.native.md)) |
| `polish` | [Final quality pass before shipping](reference/polish.md) |
| `bolder` | [Amplify safe or bland designs](reference/bolder.md) |
| `quieter` | [Tone down aggressive or loud designs](reference/quieter.md) |
| `distill` | [Strip to essence and remove complexity](reference/distill.md) |
| `harden` | [Production errors, i18n, and edge cases](reference/harden.md) |
| `onboard` | [First-run flows and empty states](reference/onboard.md) |
| `animate` | [Add purposeful motion](reference/animate.md) |
| `colorize` | [Add strategic color](reference/colorize.md) |
| `typeset` | [Improve typography and fonts](reference/typeset.md) |
| `layout` | [Fix spacing, rhythm, and hierarchy](reference/layout.md) |
| `delight` | [Add personality and memorable touches](reference/delight.md) |
| `overdrive` | [Push past conventional limits](reference/overdrive.md) |
| `clarify` | [Improve UX copy, labels, and error messages](reference/clarify.md) |
| `adapt` | [Adapt for devices and screen sizes](reference/adapt.md) ([native](reference/adapt.native.md)) |
| `optimize` | [Diagnose and fix UI performance](reference/optimize.md) |
| `live` | [Visual mode: pick elements in the browser](reference/live.md) |
| `generate` | [Variants or versions of a named element to choose from in the live browser; no manual picking](reference/generate.md) |

Routing: With no argument, read `reference/routing.md` and present its short menu of six, with the rest on request (never auto-run). For workflow or command-selection questions, read `reference/routing.md#workflow-questions`. Otherwise treat the request as general design work: missing PRODUCT.md routes new surfaces or replacement worlds through `init` then `new-work`, while narrow refinements proceed on incumbent code and offer `init` afterward. Resume after `init` without rerunning `context`.

Utilities: `"${CLAUDE_SKILL_DIR}/scripts/impeccable" pin <pin|unpin> <command>` creates or removes a standalone shortcut (relay stderr on error). For `hooks` or `doctor` (including questions about stale artifacts), load `reference/<name>.md`. Never repair `CONTEXT_STALE` drift as a side effect of design work (items marked `auto` fix on write).