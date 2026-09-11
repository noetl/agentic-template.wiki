# Scripts

Mirrors [`scripts/`](https://github.com/noetl/agentic-template/tree/main/scripts) — the
two shell helpers the memory workflow runs on top of. Both are `set -euo pipefail` bash,
resolve the repo root via `git rev-parse --show-toplevel`, and refuse to run outside a
git repo.

## `memory_add.sh`

```
./scripts/memory_add.sh "<title>" "<summary>" [tags] [author]
```

Slugifies the title, stamps a UTC timestamp, and writes
`memory/inbox/<year>/<month>/<stamp>-<slug>.md` with `Timestamp` / `Author` / `Tags`
frontmatter-style fields and `## Summary` / `## Actions` / `## Repos` / `## Related`
section stubs. Prints the created path. Called by the `memory-add` skill.

## `memory_compact.sh`

Finds every `*.md` under `memory/inbox/`, and if any exist:

1. Writes `memory/compactions/<timestamp>.md` with a `## Source Entries` list and a
   `## Consolidated Notes` section (title + first 16 lines of each entry's body).
2. Appends a `## Compaction <timestamp>` block to `memory/current.md` listing the
   entries just compacted.
3. Appends a dated bullet to `memory/timeline.md` under the current `YYYY-MM` heading.
4. Moves every compacted source file from `memory/inbox/` to `memory/archive/`,
   preserving its year/month subpath.

If the inbox is empty, it prints "No inbox entries to compact." and exits cleanly.
Called by the `memory-compact` skill.

## Why these are scripts and not skills doing the work inline

Both scripts are deterministic file/text operations with no judgment calls — exactly
the kind of thing that belongs in a script rather than repeated free-form by an agent
each time. The matching skills (`memory-add`, `memory-compact`) exist to wrap the
script call with the surrounding judgment: confirming the file looks right, committing
with the correct message, and asking whether to push. See [[Agents Skills]].
