# Bootstrapping a new KB

1. Ask the user:
   - What is the KB for? (its **subject** — e.g. "a home server", "project X's infrastructure")
   - Who/what writes to it?
2. Copy [../template/](../template/) to the new repo's root and rename `dot-claude/` to `.claude/`. (It is stored as `dot-claude/` so Claude Code doesn't load the template's skills and agents as real ones.)
3. Fill every `<placeholder>`:
   - `CLAUDE.md` — `<kb-name>`, `<purpose>`, `<writers>`.
   - `.claude/skills/write-episodic-memory/SKILL.md` — `<kb-name>`, `<subject>`.
   - `.claude/agents/kb-maintainer.md` — `<kb-name>`, `<subject>`.
4. `git init` and commit.

That's the minimum: `CLAUDE.md` + `work-items/` + the episodic skill + the `kb-maintainer` agent + `.git`. `memory/<slug>/` is created when a work-item first produces something worth recording; `docs/` when a pattern shows up across two or more work-items. See [consolidation.md](consolidation.md).

## What NOT to do

- Don't scaffold `incidents/`, `runbooks/`, `skills/`, `lib/`, `notes/`, `topics/`, `reference/` folders prophylactically. Those come from the SRE / Zettelkasten / CLS literature (see [theory.md](theory.md)) — useful framings, but adding the folders before there's content for them is overhead with zero payoff.
- Don't create empty `memory/` or `docs/`.
- Don't build indexes until grep breaks down.
