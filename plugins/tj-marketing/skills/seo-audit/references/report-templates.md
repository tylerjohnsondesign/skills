# Audit report templates

Two readers, two files. Write the developer file first, since the summary comes from it. The two must agree.

## Client summary

One page, about 350 words. No tables of findings, no tool scores, no acronyms without a plain meaning.

```markdown
# How [business] shows up in search
[Month year]

**In short:** [Two or three sentences. Is it healthy? What is the main problem? What do we do first?]

## What is working
- [One or two true things. Leave this out if there are none.]

## What is holding you back
1. **[Problem in plain words].** [What a customer sees or what it costs, with a number if we have one.]
2. **[Problem].** [...]
3. **[Problem].** [...]

## What we do next
| When | What | Who | Time |
|---|---|---|---|
| This week | | | |
| This month | | | |
| Later | | | |

## What you can ignore
[The warnings an automated tool will send them, and why they don't matter.]

## What we need from you
- [Access, a decision or a fact, with a date]
```

- Five problems at most. The rest stay in the developer file.
- Lead with the effect: "Google can't see 40 of your products", not "noindex on product archives".
- No promised rankings, traffic or dates. "This removes what is blocking these pages" is fine.
- Don't blame whoever built it.
- Read it as the client. Any word you would have to explain on a call gets changed.

## Developer task list

Someone who wasn't on the audit should be able to do each task without asking.

````markdown
# SEO tasks: [site]
[Date] | Stack: [theme, plugins, versions seen] | Checked: [pages, tools]

| # | Finding | Evidence | Impact | Fix | Fix location | Who |
|---|---|---|---|---|---|---|

## Do now
### 1. [Task as an action]
- **Where:** [exact setting, file, template or plugin screen]
- **Change:** [from, to]
- **Why:** [one line]
- **Affects:** [URLs or template, how many]
- **Check it worked:** [command or screen, and the expected result]
- **Risk:** [what could break, and how to undo it]

## Do this month
## Later
## Ignore
## Not checked
[What, and which access would settle it.]
````

- One task per root cause, not per URL. Put long URL lists in a CSV beside it.
- Fix locations are never core, a third-party plugin's files or a parent theme.
- If you don't know the location, write "Location not confirmed" and how to find it.
- The numbers match the summary, so "problem 2" can be traced to its tasks.
- No passwords, keys or customer details.
