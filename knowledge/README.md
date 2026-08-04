# knowledge

Everything worth remembering about the business. Plain markdown files, nothing clever.

Claude searches this before starting anything non-trivial, and writes to it at the end
of a session. Over time it becomes the reason the answers are any good.

## The folders

| Folder | What goes in it |
|---|---|
| `sops/` | How to do a thing. Procedures you repeat. |
| `decisions/` | What was decided and **why**. The why is the valuable part. |
| `reference/` | Facts about outside systems. Suppliers, platforms, rules, rates. |
| `research/` | Anything looked into properly. **In full, never summarised.** |
| `sessions/` | What happened each time you worked on something. `/wrapup` writes these. |

Five folders is enough to start. Add more only when something genuinely does not fit.

## Two conventions worth following

**Link between notes with `[[double square brackets]]`.** Link generously, including to
notes that do not exist yet. A link to a missing note is a marker for something worth
writing, not a mistake. If you install Obsidian and point it at this folder, those
links become a map that visibly fills in as you go.

**Put a `review_by` date on things that can go stale.** Procedures, reference facts,
supplier terms. Six months for a procedure, a year for reference. Reset it whenever you
edit the file.

```markdown
---
title: How we handle a deposit
type: sop
review_by: 2027-02-04
---
```

**Do not put a review date on decisions or session records.** Those describe what
happened on a day. They cannot go out of date, and marking them for review buries the
things that genuinely have.

## Research goes in whole

When Claude researches something, the full findings go in `research/`, with sources.
Not a summary, not the three bullets that seemed useful on the day.

The detail you throw away is the detail you need in three months, and you cannot get it
back without doing the work again. A summary also strips the sources, which is what
lets a later session tell a checked fact from a confident guess.

## If it starts feeling slow to find things

Once there are a couple of hundred notes, searching by hand gets tedious. That is the
point to look at Basic Memory, which indexes these same files and makes them properly
searchable. Not before. It is an extra install and it earns its place only once the
pile is big enough to be annoying.

Nothing about it changes the files. They stay plain markdown either way.
