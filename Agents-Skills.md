# Agents / Skills

Mirrors [`agents/skills/`](https://github.com/noetl/agentic-template/tree/main/agents/skills) —
16 slash-command workflows, each a `SKILL.md` with frontmatter (`name`, `description`,
`argument-hint`, `allowed-tools`) plus numbered steps and hard constraints. Claude Code
exposes these as `/skill-name` slash commands via the `.claude/skills` symlink; other
tools read the same files as documented workflows.

Grouped by lifecycle — most disciplines in this template ship as an open/close or
new/iterate pair, so a change is always recorded as a durable artifact rather than left
in chat history.

## Memory

- **[`memory-add`](https://github.com/noetl/agentic-template/blob/main/agents/skills/memory-add/SKILL.md)**
  `"<title>" "<summary>" "<tags>"` — runs `memory_add.sh`, commits `memory(add): <topic>`.
- **[`memory-compact`](https://github.com/noetl/agentic-template/blob/main/agents/skills/memory-compact/SKILL.md)**
  — runs `memory_compact.sh`, commits `memory(compact): <scope>`.

See [[Memory]] and [[Tutorial Memory and Coordination]].

## Sync & pointers

- **[`sync-note`](https://github.com/noetl/agentic-template/blob/main/agents/skills/sync-note/SKILL.md)**
  `<topic>` — scaffolds `sync/issues/YYYY-MM-DD-<topic>.md` from the template.
- **[`bump-pointer`](https://github.com/noetl/agentic-template/blob/main/agents/skills/bump-pointer/SKILL.md)**
  `<repo-name>` — updates a linked-repo submodule pointer, reconciling code, docs/wiki,
  and issue/board trails in one checkpoint.

See [[Sync]].

## Handoffs

- **[`handoff-open`](https://github.com/noetl/agentic-template/blob/main/agents/skills/handoff-open/SKILL.md)**
  `<slug> "<description>"` — dispatcher side; scaffolds `round-01-prompt.md`.
- **[`handoff-result`](https://github.com/noetl/agentic-template/blob/main/agents/skills/handoff-result/SKILL.md)**
  `<slug>` — executor side; scaffolds the matching `round-NN-result.md`.

See [[Handoffs]].

## Issue tracking

- **[`issue-open`](https://github.com/noetl/agentic-template/blob/main/agents/skills/issue-open/SKILL.md)**
  `"<title>" <repo>` — opens a tracked issue for work that needs to survive session
  compaction.
- **[`issue-close`](https://github.com/noetl/agentic-template/blob/main/agents/skills/issue-close/SKILL.md)**
  `<number>` — closes only once acceptance criteria are actually satisfied, citing the
  landing PR/pointer-bump.

## Spec-driven development

- **[`spec-new`](https://github.com/noetl/agentic-template/blob/main/agents/skills/spec-new/SKILL.md)**
  `<slug> "<problem statement>"` — scaffolds `specs/active/<slug>/spec.md`.
- **[`spec-to-tasks`](https://github.com/noetl/agentic-template/blob/main/agents/skills/spec-to-tasks/SKILL.md)**
  `<slug>` — converts an approved spec's Plan into tracked issues, refusing if Open
  Questions remain or Acceptance Criteria aren't checkable.

See [[Specs]] and [[Tutorial Spec Driven Development]].

## Prompt engineering

- **[`prompt-new`](https://github.com/noetl/agentic-template/blob/main/agents/skills/prompt-new/SKILL.md)**
  `<name> "<intent>"` — scaffolds `prompts/library/<name>.md` at version 1, `draft`.
- **[`prompt-iterate`](https://github.com/noetl/agentic-template/blob/main/agents/skills/prompt-iterate/SKILL.md)**
  `<name>` — version bump, append-only changelog line, eval note; never a silent edit.

See [[Prompts]] and [[Tutorial Prompt Engineering]].

## Loop engineering

- **[`loop-new`](https://github.com/noetl/agentic-template/blob/main/agents/skills/loop-new/SKILL.md)**
  `<slug> "<goal>"` — scaffolds `loops/active/<slug>/loop.md`; refuses to let iterations
  start before Stop Conditions and Escalation Path are filled in.
- **[`loop-close`](https://github.com/noetl/agentic-template/blob/main/agents/skills/loop-close/SKILL.md)**
  `<slug>` — records outcome (`converged` / `stopped-at-bound` / `escalated`), archives.

See [[Loops]] and [[Tutorial Loop Engineering]].

## Agent regression testing

- **[`eval-new`](https://github.com/noetl/agentic-template/blob/main/agents/skills/eval-new/SKILL.md)**
  `<slug> "<behavior to protect>"` — scaffolds `evals/scenarios/<slug>.md`.
- **[`eval-record`](https://github.com/noetl/agentic-template/blob/main/agents/skills/eval-record/SKILL.md)**
  `<slug>` — appends a pass/fail run to the scenario's log; a `fail` blocks calling the
  associated change done.

See [[Evals]] and [[Tutorial Agent Regression Testing]].

## Design pattern across all of them

Every skill: (1) parses `$ARGUMENTS`, (2) refuses to overwrite an existing artifact,
(3) scaffolds from a template rather than freehand, (4) never auto-commits — the human
or agent fills in substance first, (5) prints an explicit "Next:" block with the exact
commit command and message prefix. This is deliberate: skills produce durable,
reviewable artifacts, not silent state changes. See [[Tutorial Agent Regression
Testing]] for why a *change* to a skill itself needs the same discipline.
