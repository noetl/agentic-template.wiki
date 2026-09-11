# Loops

Mirrors [`loops/`](https://github.com/noetl/agentic-template/tree/main/loops) and
[`agents/rules/loop-engineering.md`](https://github.com/noetl/agentic-template/blob/main/agents/rules/loop-engineering.md).

Definitions for repeatable agent loops — retry, plan-execute-verify, self-correction,
CI-fix, autonomous background loops — treated as coordination state, the same way
memory and handoffs are: a loop's goal, bounds, and progress must be recorded somewhere
a future session or agent can read.

## Structure

```
loops/
  templates/loop.md
  active/<slug>/loop.md    # running or paused, with iteration checkpoints appended
  archive/<slug>/loop.md   # closed, with a recorded outcome
```

## What a loop declares before the first iteration

1. **Goal** — a concrete, checkable definition of done, not "improve X."
2. **Stop conditions** — success condition *and* hard bounds (max iterations, max
   wall-clock, max cost/token budget). No loop starts without both.
3. **Checkpoint cadence** — what gets recorded per iteration, and where.
4. **State source** — where the loop resumes from if interrupted.
5. **Escalation path** — issue, handoff, or human, decided before the loop runs, not
   after it fails.

## Lifecycle

1. `loop-new <slug> "<goal>"` scaffolds the file; commit `loop(open): <slug>` only after
   Stop Conditions and Escalation Path are filled in.
2. Run iterations; append a dated entry under `## Iterations` after each one.
3. Gate destructive actions inside an iteration exactly like a handoff phase.
4. `loop-close <slug>` records the outcome (`converged` / `stopped-at-bound` /
   `escalated`) and archives; an `escalated` loop must link its issue/handoff first.

## Loop vs. handoff

A loop is mechanical repetition toward a checkable goal, resumable from recorded state.
A handoff is a cross-agent/cross-session brief. When a loop stalls against its bounds,
or its next step needs a different agent or tool, escalate into a handoff — see
`agents/rules/handoff-routing.md` — rather than quietly widening the loop's bounds.

See [[Tutorial Loop Engineering]] for the ReAct/self-refine research this pattern draws
on, and `playbooks/loop_engineering.md` for the operational checklist.
