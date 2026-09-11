# Memory

Mirrors [`memory/`](https://github.com/noetl/agentic-template/tree/main/memory) and
[`agents/rules/memory-workflow.md`](https://github.com/noetl/agentic-template/blob/main/agents/rules/memory-workflow.md).

The long-lived memory store for cross-repo AI work. Git is the durable source of truth;
this is the "local repository memory" layer described in the root `README.md`'s layered
memory model (local repo → work-item tracker → knowledge/wiki → coordination/`sync/`).

## Structure

```
memory/
  current.md       # compact active memory for current context
  timeline.md       # high-level chronological index
  inbox/            # new, un-compacted entries (one topic per entry)
  compactions/      # periodic summaries generated from inbox entries
  archive/          # processed inbox entries, moved by compaction
```

## Lifecycle

1. `memory-add "<title>" "<summary>" "<tags>"` writes a timestamped file under
   `memory/inbox/<year>/<month>/`, then commits `memory(add): <topic>`.
2. `memory-compact` consolidates all pending inbox entries into
   `memory/compactions/<timestamp>.md`, appends a summary to `memory/current.md` and
   `memory/timeline.md`, and moves the source files to `memory/archive/`, then commits
   `memory(compact): <scope>`.
3. Periodic curation of `memory/current.md` (commit `memory(curate): <scope>`) keeps it
   readable — it's meant to be short enough to read at the start of every session.

## Rules

- Append-only through Git history — never delete or rewrite an inbox entry.
- One topic per entry; never store secrets, tokens, or credentials.
- Compact regularly (daily/weekly, or after significant work); only one compaction at a
  time.
- Cross-reference sync notes and other entries via the `## Related` section.

## Coordination with other systems

For substantive cross-repo work, keep these synchronized in the same session: local
memory (`memory/`, `sync/issues/`), the work tracker (GitHub Issues/Jira), and
documentation memory (GitHub Wiki/Confluence) when public surfaces changed — see
`agents/rules/external-memory-systems.md`.

See [[Tutorial Memory and Coordination]] for a worked walkthrough, and
[[Tutorial Context Engineering]] for why `memory/current.md` should stay small rather
than growing without bound.
