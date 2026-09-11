# Playbooks

Mirrors [`playbooks/`](https://github.com/noetl/agentic-template/tree/main/playbooks) —
repeatable, operational checklists. Where a rule file says *what must always be true*, a
playbook says *do these steps in this order* for one recurring kind of task.

- **[`how_to_use_template_day_to_day.md`](https://github.com/noetl/agentic-template/blob/main/playbooks/how_to_use_template_day_to_day.md)**
  — the full daily loop: start-of-day sync, pick work and create a trace, implement in
  project source, record merged state, end-of-day memory capture, and the rules to
  enforce every day (including the Definition of Done checklist and the agent
  regression-testing checklist before touching shared behavior).
- **[`cross_repo_change.md`](https://github.com/noetl/agentic-template/blob/main/playbooks/cross_repo_change.md)**
  — canonical checklist for a change spanning multiple repos/services: confirm scope →
  branch → implement/validate per repo → merge → update issue/docs → bump pointers →
  sync note.
- **[`spec_driven_change.md`](https://github.com/noetl/agentic-template/blob/main/playbooks/spec_driven_change.md)**
  — spec → resolve Open Questions → `spec-to-tasks` → implement per issue → verify
  against the spec → archive. See [[Tutorial Spec Driven Development]].
- **[`prompt_engineering.md`](https://github.com/noetl/agentic-template/blob/main/playbooks/prompt_engineering.md)**
  — new-prompt and revise-prompt checklists. See [[Tutorial Prompt Engineering]].
- **[`loop_engineering.md`](https://github.com/noetl/agentic-template/blob/main/playbooks/loop_engineering.md)**
  — open → declare bounds → run iterations, checkpointed → stop/escalate → close. See
  [[Tutorial Loop Engineering]].
- **[`agent_regression_testing.md`](https://github.com/noetl/agentic-template/blob/main/playbooks/agent_regression_testing.md)**
  — check for scenario coverage → add if missing → change → verify → record → commit
  citing the scenario. See [[Tutorial Agent Regression Testing]].
- **[`memory_compaction.md`](https://github.com/noetl/agentic-template/blob/main/playbooks/memory_compaction.md)**
  — the inbox → compaction → current-state checklist. See [[Memory]].
- **[`cursor_loop_handover.md`](https://github.com/noetl/agentic-template/blob/main/playbooks/cursor_loop_handover.md)**
  — the original dispatcher/executor handover pattern (predates the generalized
  `handoffs/` protocol; still useful as the minimal-case version). See [[Handoffs]].

A playbook is the right place for "steps to follow"; a rule file is the right place for
"constraints that must hold." If you're writing new operational guidance, ask which one
it actually is before deciding where it goes.
