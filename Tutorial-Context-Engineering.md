# Tutorial: Context Engineering

## Problem

Memory, specs, prompts, loops, and handoffs all accumulate over the life of a project.
Every one of them is a candidate for "things the agent should read" — and every one of
them competes for the same finite context window. Load too little and the agent makes
decisions on stale or missing information; load too much (especially archived history
"just in case") and signal drowns in noise, cost goes up, and the agent's attention gets
diluted across irrelevant material.

## Core idea

Context is a scarce, explicit resource, not an afterthought. Two defaults do most of the
work:

1. **Prefer pointers and summaries over full reproduction.** A memory entry links to a
   sync note instead of repeating it; a loop's checkpoint records enough to resume, not
   a full transcript; a spec's Verification Plan references current state, not the
   spec's entire edit history.
2. **Load in priority order, and only what the task needs.** This template's own
   `CLAUDE.md` read order is the worked example: hard rules and safety boundaries first,
   then *active* working state (`memory/current.md`, the one relevant
   `specs/active/<slug>/` or `loops/active/<slug>/`), then task-relevant rule files,
   with *archived* material (`memory/archive/`, `specs/archive/`, `loops/archive/`,
   `handoffs/archive/`, `evals/scenarios/`) loaded only on demand when the active task
   actually cites it.

## Worked example

A task that touches a loop and needs one prior decision from memory:

- **Do** load `memory/current.md` (small, current) and the specific
  `loops/active/2026-03-01-fix-flaky-integration-test/loop.md` this task concerns.
- **Don't** load every file under `loops/archive/` "in case something's relevant" —
  if a past loop's outcome is actually needed, the active loop or memory entry should
  cite it by path, and only that cited section gets pulled in.
- **Do** compact `memory/inbox/` *before* starting a large task if it's grown stale,
  not after — a bloated, uncompacted inbox is context cost with no signal (see
  [[Memory]]).
- **Do** have a prompt's `Inputs / Variables` section declare exactly what it needs
  (see [[Tutorial Prompt Engineering]]) so a caller doesn't over-supply context
  defensively.

## Common pitfalls

- **Loading history "just in case."** If nothing in the active task cites an archived
  spec/loop/handoff, don't load it — that's a decision to make deliberately when a
  specific question requires it, not a default.
- **Reproducing a wiki page instead of linking it.** The same discipline that applies to
  memory entries (summarize + link, don't paste in full) applies to anything staged for
  an agent's own context.
- **Chatty loop checkpoints.** A loop's `## Iterations` entries should be short and
  resumable, with verbose output linked externally, not inlined — see
  [[Tutorial Loop Engineering]].
- **Treating "can't fit in context" as a token-budget problem only.** Often it's a
  signal the task itself is too large and should be split — see
  [[Tutorial Spec Driven Development]] and [[Tutorial Loop Engineering]] for splitting
  large work into smaller, separately-scoped units.

## Further reading

- Anthropic, [Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) —
  the article this template's terminology is drawn from directly.
- Liu et al., [Lost in the Middle: How Language Models Use Long Contexts](https://arxiv.org/abs/2307.03172) —
  why simply fitting more into the window isn't the same as the model using it well.
- Packer et al., [MemGPT: Towards LLMs as Operating Systems](https://arxiv.org/abs/2310.08560) —
  paging/eviction as a mental model for what to keep "in memory" (context) versus
  "on disk" (archived, on-demand).
- Lewis et al., [Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks](https://arxiv.org/abs/2005.11401) —
  the retrieve-then-summarize-then-cite pattern behind "pointers over reproduction."

## In this repo

- Rule: `agents/rules/context-engineering.md`.
- No dedicated skill or artifact directory — this is a behavioral default every other
  discipline's rule file cross-references (see each rule's own "Coordination with other
  rules" section).
- Worked example: [[Entry Points]] → Claude Code's read order.
