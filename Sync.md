# Sync

Mirrors [`sync/`](https://github.com/noetl/agentic-template/tree/main/sync) and the
`sync-note` and `bump-pointer` skills.

Concise synchronization notes that capture what changed across repositories or project
areas, and link the trails that otherwise drift apart: code (submodule pointers), issues
and tickets, wiki/Confluence pages, and PR/SHA references.

## Structure

```
sync/
  TEMPLATE.md      # the sync note template
  issues/          # YYYY-MM-DD-<repo>-issue-<id>-<topic>.md, or YYYY-MM-DD-<topic>.md
```

## Sync note sections

`Summary`, `Scope (Repos)`, `PRs / Links`, `External Tracker Links`, `Documentation
Memory Links`, `Resulting SHAs / Tags`, `Compatibility / Notes`, `Follow-ups`, `Memory
Entries`, `Verification` — see
[`sync/TEMPLATE.md`](https://github.com/noetl/agentic-template/blob/main/sync/TEMPLATE.md)
for the exact shape.

## When a sync note gets created

- `sync-note "<topic>"` — ad hoc, for any cross-project change, asking for repos
  involved, PR links, SHAs, tracker links, and follow-ups.
- `bump-pointer <repo-name>` — as part of updating a linked-repo submodule pointer,
  which is the checkpoint where code, docs/wiki, and issue/board trails are reconciled
  in one commit. See `agents/rules/submodules.md` and
  `agents/skills/bump-pointer/SKILL.md`.

## Rules

- Commit with `chore(sync): <description>` (see `agents/rules/commit-conventions.md`).
- Keep entries public-safe — no secrets.
- Cross-link to `memory/inbox/` entries so the two trails stay walkable in either
  direction.

See [[Tutorial Memory and Coordination]] for how memory, sync notes, and issue tracking
work together across a real cross-repo change.
