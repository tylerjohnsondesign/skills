# Plan template

One file carries the work from here to release. Each phase reads it, adds its part and updates the status. If it is not written here, the next session will not know it.

```markdown
# Plan: <Feature>

**Status:** Draft
**Spec:** .plans/<topic>-spec.md · **Branch:** <feature/topic> from <main branch>
**Commands:** one test `<...>` · all tests `<...>` · lint `<...>` · build `<...>`
**Proof:** <tests first, or the real checks used here>
**Build stops before:** <task number and why, for every Stop first task, or "nothing">

## Approach
Three or four sentences. The main choice, and what was turned down.

## Tasks

### [ ] 1. <What someone can do when this is done>
- **Checks:** <acceptance checks from the spec that this covers>
- **Prove it:** <test name, or the exact steps and expected result>
- **Files:** <likely files>
- **Needs:** <task numbers, or none>

### [ ] 2. <...> (Stop first: <why>)
- **Undo:** <backup or rollback step, before anything runs>
- ...

## Risks
| Risk | If it happens |
|---|---|

## Noticed, not touched
<Build adds unrelated problems here.>

## Evidence
<Verify fills this in.>

| Acceptance check | Result | Evidence |
|---|---|---|

## Review
<Review fills this in: date, commit, verdict, what was fixed, what was accepted and why.>

## Release
<Ship fills this in: how, when, rollback, what was checked after.>
```

## Status

| Status | Set by | Means |
|---|---|---|
| `Draft` | Plan | Waiting for a yes |
| `Approved` | Plan, after the yes | Ready to build |
| `Building` | Build | Tasks in progress |
| `Built` | Build | Every task checked off |
| `Verified` | Verify | Every acceptance check has a result, none failed |
| `Reviewed` | Review | Verdict is Ship, or what is left was accepted |
| `Shipped` | Ship | Live and checked |

Stuck? Keep the status and add a line under it: `**Blocked:** <what, and who can unblock it>`. Remove it when it clears.

Code changed after `Verified` or `Reviewed`? Set the status back to `Built`, because the old evidence no longer proves anything. Fixes made and rechecked inside Review are the exception.

## Keeping .plans/ private

Some sites deploy the whole repo, so a committed `.plans/` can end up public. Commit these files only if the project already tracks `.plans/`. Otherwise leave them uncommitted and say so once. No passwords, keys or customer details in them, ever.
