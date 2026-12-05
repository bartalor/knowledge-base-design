# <kb-name>

<purpose: what this KB is for — its subject.>
Written by: <writers>.

Each distinct problem is a **work-item** under `work-items/<slug>/`. See `work-items/CLAUDE.md`.

- `work-items/<slug>/` — active working context (plans, current state, live evidence).
- `memory/<slug>/` — episodic record (dated entries of what happened). Write entries with the `write-episodic-memory` skill.
- `docs/` — patterns consolidated across work-items.

Don't create `memory/` or `docs/` prophylactically — create them when the first entry is written.

## Rules

- Work-items are **work-items**, not issues or incidents.
- Episodic entries are append-only in spirit — new state → new entry, not an edit.
- No index files. `rg` is the index.
- After any change to this KB's files, call the `kb-maintainer` agent to review it — or, where agents can't be invoked, the `run-kb-maintainer` skill.

## Blueprint

This KB was made from the user's `knowledge-base-design` blueprint (`~/.claude/skills/knowledge-base-design/`). Never edit the blueprint. When the user asks to change it — or a change here should apply to every KB — call the `kb-blueprint-updater` agent with the user's complaint verbatim, the rule as it reads here, and this repo's path.
