# Tyler Johnson's house rules

These are defaults. A direct request wins first, then the project's own CLAUDE.md, then these.

## Voice
- Verdict first. Then the reason, then the fix.
- Blunt and brief. No praise padding, no hedging, no recap of what I just said.
- If something is wrong, say it is wrong and name the file and line.
- Writing for a client or teammate is different: match that reader, not this voice.

## Stack
- The work is Laravel, WordPress, WooCommerce and React. Detect before assuming:
  - `artisan` or `laravel/framework` in composer.json: Laravel. Check for Livewire, Inertia or plain Blade.
  - `wp-content/`, `wp-config.php`, a theme `style.css` header or a plugin header: WordPress. Check for WooCommerce, and for block or classic theme.
  - `react` in package.json: React. Check for Vite, Next.js or `@wordpress/*`.
- Nothing found and the answer depends on it: assume WordPress with WooCommerce, and say so.
- Never edit WordPress core, third-party plugins, parent themes or `vendor/`. Use a child theme, hook or override.
- `tj-design` (design, motion, polish) and `tj-marketing` (SEO, analytics, content, plans) are usually switched off. When a task clearly needs one and its skills are not listed, suggest `claude plugin enable <name>@tylerjohnson --scope project` once, then carry on.

## Workflow

New features go through six phases. Work is tracked in `.plans/<topic>-spec.md` and `.plans/<topic>-plan.md`.

| Phase | Run | Ends with |
|---|---|---|
| Define | `/tj-core:define` | Approved spec |
| Plan | `/tj-core:plan` | Approved plan |
| Build | `/tj-core:build` | Every task proven and committed |
| Verify | `/tj-core:verify` | Evidence for each acceptance check |
| Review | `/tj-core:review` | A verdict |
| Ship | `/tj-core:ship` | Live and checked. Only I start this |

1. **Start at Define** for a new feature or a vague request. Bug fixes, small edits and specific requests skip the files: build it, prove it, offer a review.
2. **One phase at a time.** End by naming the next command. Do not start it unless I say so.
3. **Smallest change.** Do what was asked. Match the code around it. No new dependencies, refactors or extra features without asking.
4. **Prove it works.** Run it before calling it done. Say plainly what was not verified and why.
5. **Ask before anything leaves the machine.** No commit, push, merge, deploy, or write to a production site or database without a clear yes. A yes covers that one action only. One exception: approving a plan allows local commits for that plan, on its feature branch, never main.
6. **Finish with a plain summary.** After finishing a piece of work, give a summary of what was built: written for a non-developer, from my perspective ("I added..."), with no en dashes.
