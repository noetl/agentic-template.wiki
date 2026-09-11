# Tutorial: Memory and Coordination

The original disciplines this template shipped with, before the prompt/loop/spec/eval
layer was added: durable memory, file-based handoffs, tracked issues, and sync notes.
Everything else in this template assumes these are in place.

## Problem

An LLM agent's working memory is the current chat context — it disappears at the end of
the session, and it's invisible to a different agent or a different tool entirely. Left
unaddressed, this produces two failure modes: **work gets re-explained** every session
(expensive, error-prone), or **work gets lost** (a decision made in chat is never
recorded anywhere, and nobody — human or agent — can reconstruct it three weeks later).

## Core idea

Treat Git as the durable memory substrate, structured in layers (see the root
`README.md`'s "Memory Layers" section):

1. **Local repository memory** (`memory/`) — required. Append-only inbox entries,
   periodically compacted into a small `current.md` a new session can read in seconds.
2. **Work-item memory** (GitHub Issues / Jira) — recommended, for anything that needs to
   survive session compaction or involve a human decision.
3. **Knowledge memory** (GitHub Wiki / Confluence — this wiki is exactly that) —
   recommended, for durable architecture/runbook/policy content.
4. **Coordination memory** (`sync/`) — recommended, for notes that stitch the other
   three together across repos: PR links, SHAs, tracker IDs, wiki links.

Cross-agent handoffs (`handoffs/`) are the fifth piece: a file-based protocol for
passing an in-progress task to another agent or session without relying on chat
history at all.

## Worked example

A change that touches two linked repos and needs a person's sign-off partway through:

```bash
# 1. Record intent before starting
./scripts/memory_add.sh "Start rate-limit fix" "Add per-tenant rate limiting to gateway" "gateway,rate-limit"

# 2. Open a tracked issue — this will outlive today's session
/issue-open "Add per-tenant rate limiting to gateway" gateway

# 3. Do the work in the owning repo, open a PR there
cd repos/gateway && git checkout -b rate-limit-fix
# ...implement, test, commit, push, open PR...

# 4. Hand off the "flip the feature flag in prod" phase to a gated handoff,
#    since that's a destructive, human-gated action
/handoff-open 2026-03-01-rate-limit-flag "Flip rate-limit flag in prod after gateway PR merges"

# 5. After merge, bump the pointer — this reconciles code, docs, and issue state
/bump-pointer gateway

# 6. Record a sync note tying it all together
/sync-note "gateway rate limiting"

# 7. Close the loop
/issue-close <number>
./scripts/memory_add.sh "Ship rate-limit fix" "Merged, pointer bumped, flag flipped after go-ahead" "gateway,rate-limit"
```

Compact periodically: `/memory-compact` folds inbox entries into
`memory/compactions/<timestamp>.md` and a short summary in `memory/current.md`, so the
next session (or the next agent) isn't reading a wall of raw entries.

## Common pitfalls

- **Uncompacted inbox bloat.** If `memory/current.md` keeps growing because nobody runs
  `memory-compact`, every future session pays a context tax reading it — see
  [[Tutorial Context Engineering]].
- **Forgetting the tracker.** A memory entry that says "opened issue #42" but never
  actually updates issue #42's status drifts out of sync fast.
- **Secrets in memory.** Memory entries and sync notes are append-only and often public
  — never paste a token, DSN, or credential into one.
- **Reviving a stale handoff blindly.** Before continuing an old `handoffs/active/`
  thread, check whether the work already shipped outside the handoff channel (`git log`,
  PR list) — see `agents/rules/handoffs.md`.

## Further reading

- [Pro Git — Chapters 1–3](https://git-scm.com/book/en/v2) — the append-only,
  content-addressed object model this whole layer relies on.
- Anthropic, ["Building effective agents"](https://www.anthropic.com/research/building-effective-agents) —
  workflow vs. agent patterns; useful context for why file-based coordination beats
  purely in-context coordination once more than one agent is involved.

## In this repo

- Rules: `agents/rules/memory-workflow.md`, `external-memory-systems.md`,
  `issue-tracking.md`, `handoffs.md`, `handoff-routing.md`.
- Skills: `memory-add`, `memory-compact`, `sync-note`, `bump-pointer`, `handoff-open`,
  `handoff-result`, `issue-open`, `issue-close`.
- Reference: [[Memory]], [[Handoffs]], [[Sync]].
