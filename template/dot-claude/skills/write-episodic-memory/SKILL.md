---
name: write-episodic-memory
description: Use when recording what happened on a work-item in the <kb-name> KB — symptoms observed, things tried, what worked, what didn't. Writes dated append-only entries into memory/<slug>/ paired with the matching work-items/<slug>/ folder.
---

# write-episodic-memory

Episodic entries capture **what happened to <subject>**, not generalized rules, and never the conversation: no agent mistakes or corrections, no back-and-forth about tooling, no notes on how the user likes to work. One entry = one session's findings on one work-item.

Test for every line: would it still matter to someone working on <subject> who has never seen the chat? If not, cut it.

## When to invoke

- A session on a work-item produced something worth remembering about <subject>: a symptom, a dead end, a working fix, a surprising cause.
- Not for generalized patterns — those go in `docs/` once a pattern recurs across work-items.
- Not for active scratch — that stays in `work-items/<slug>/`.

## Where entries live

```
memory/<slug>/YYYY-MM-DD-<short-slug>.md
```

Same `<slug>` as the matching `work-items/<slug>/` folder. Create `memory/<slug>/` on first entry; don't scaffold empty.

## Entry shape

```markdown
---
date: YYYY-MM-DD
work-item: <slug>
---

# <one-line summary>

## Symptoms
What was observed. Exact error messages, logs, timing.

## Tried
- What was attempted, in order.
- Include dead ends — the evidence trail is the point.

## Outcome
What worked, or current state if unresolved.

## Notes
Anything surprising about <subject>. Open questions about <subject>.
```

## Rules

- **Append-only in spirit.** New state → new dated entry. Do not edit old entries to "update" them. Git preserves edits if truly needed, but the discipline is additive.
- **No generalizing.** Keep entries specific to what happened this session. Generalization happens later during consolidation into `docs/`.
- **No index file.** Filenames + `rg` do the job.
- **Promote on recurrence.** If this is the second entry across work-items showing the same pattern, propose a `docs/<topic>.md` note to the user.
