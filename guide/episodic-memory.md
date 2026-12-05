# Episodic memory

`memory/<slug>/` holds the dated record of what happened on a work-item. Same slug as `work-items/<slug>/`. The entry template lives in [../template/dot-claude/skills/write-episodic-memory/SKILL.md](../template/dot-claude/skills/write-episodic-memory/SKILL.md).

## The subject rule

An episodic entry records facts about the KB's **subject** — its state, symptoms, evidence, what was done to it and what resulted. It never records the conversation that produced those facts:
- the agent's mistakes, or the user's corrections of them;
- back-and-forth about tooling, skills, or instruction files;
- the user's working-style preferences.

Those belong in the agent's feedback memory or in instruction files, if anywhere.

**Test:** would this line still matter to someone working on the same subject who has never seen the chat? If not, cut it.

## Rules

- **Append-only in spirit.** New state → new dated entry. Don't edit old entries to "update" or "clean them up." Git preserves edits, but the discipline is additive.
- **No generalizing.** Keep entries specific to what happened. Generalization happens during consolidation into `docs/`.
- **No index file.** Filenames (`YYYY-MM-DD-<short-slug>.md`) + `rg` do the job.
- **Promote on recurrence.** When the same pattern shows up in a second work-item, propose a `docs/<topic>.md` note. See [consolidation.md](consolidation.md).

## Why separate from `work-items/<slug>/`

- `work-items/<slug>/` is scratch — current plan, live evidence, things being actively edited.
- `memory/<slug>/` is the record — what happened, when, what was tried, what worked.

Mixing them clutters the active folder with historical noise and makes "what's current?" hard to see. Parallel structure with matching slugs keeps them paired without entangling them.

## Why NOT Claude Code's auto-memory

Auto-memory (`~/.claude/projects/.../memory/`) is designed as semantic-only:
- 200-line / 25KB cap on `MEMORY.md` — episodic grows unbounded.
- Auto-consolidation ("dreaming") rewrites and dedups notes — would destroy the episodic evidence trail.
- Anthropic's framing: JSONL transcripts *are* the episodic layer; auto-memory is what survives after consolidation.

Adding an "episodic" type there fights the system. Keep episodic in the git repo instead — portable, versioned, owned.
