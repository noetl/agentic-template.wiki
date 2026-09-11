# Tutorial: Loop Engineering

## Problem

"Keep trying until it works" is a natural instinct for an agent fixing a failing test or
retrying a flaky deploy — and also a great way to burn an unbounded amount of time,
tokens, or money with no record of what was already attempted, if nobody declares when
to stop.

## Core idea

Any repeatable agent loop — retry, plan-execute-verify, self-correction, CI-fix,
autonomous background loop — is coordination state, not just control flow. Before the
first iteration runs, a loop declares:

- **Goal** — a concrete, checkable definition of done.
- **Stop conditions** — *both* a success condition and hard bounds (max iterations,
  max wall-clock, max cost/token budget). A loop without hard bounds does not start.
- **Checkpoint cadence** — what gets recorded each iteration, and where, so a later
  session can tell what was already tried without replaying the whole run.
- **Escalation path** — decided in advance: open an issue, open a handoff, or stop and
  ask a human, if the hard bounds are hit without success.

The loop-vs-handoff distinction matters: a loop is mechanical repetition toward a
checkable goal by one agent, resumable from recorded state. The moment it needs a
different tool, a different agent, or an explicit human decision, it should escalate
into a handoff rather than have its bounds quietly widened.

## Worked example

```bash
/loop-new fix-flaky-integration-test "tests/integration/test_checkout.py passes 10/10 consecutive runs"

# Fill in loops/active/2026-03-01-fix-flaky-integration-test/loop.md:
#   Stop Conditions:
#     Success: 10 consecutive green runs of the target test
#     Hard bounds: max 8 iterations, max 45 minutes wall-clock
#   Escalation Path: if not converged, open a tracked issue and hand off to
#     the platform team with the failure pattern observed across iterations
git commit -m "loop(open): 2026-03-01-fix-flaky-integration-test"

# Iteration 1: reproduce, hypothesize timing issue, add explicit wait, run test 10x -> 7/10 green
# -> append to ## Iterations with the diff reference and the 7/10 result

# Iteration 2: fix a real race condition, run 10x -> 10/10 green -> converged

/loop-close fix-flaky-integration-test
#   -> Outcome: converged, 2 iterations, links the fixing commit
git commit -m "loop(close): 2026-03-01-fix-flaky-integration-test"
```

If iteration 8 arrives and the test is still flaky, the loop stops at its bound and
escalates per the Escalation Path — it does not quietly become iteration 9.

## Common pitfalls

- **No hard bound at all.** "It'll converge eventually" is exactly the assumption this
  discipline exists to prevent.
- **Verbose per-iteration logging inline.** Checkpoint enough to resume, not a full
  transcript — dump verbose output to an external log the loop file links to. See
  [[Tutorial Context Engineering]].
- **Silently widening bounds on failure.** If 8 iterations wasn't enough, that's a
  decision to escalate, not a reason to quietly try 8 more.
- **Skipping the gate on a destructive iteration.** A loop that pushes, deploys, or
  cancels something mid-iteration needs the same human gate a handoff phase would.

## Further reading

- Yao et al., [ReAct: Synergizing Reasoning and Acting in Language Models](https://arxiv.org/abs/2210.03629) —
  the interleaved reason/act/observe loop pattern this template's loops formalize with
  explicit bounds.
- Madaan et al., [Self-Refine: Iterative Refinement with Self-Feedback](https://arxiv.org/abs/2303.17651) —
  self-correction loops, and why a stop condition based on a feedback signal matters.
- Shinn et al., [Reflexion: Language Agents with Verbal Reinforcement Learning](https://arxiv.org/abs/2303.11366) —
  what a loop does with a failed iteration's signal before trying again.
- Anthropic, [Building effective agents](https://www.anthropic.com/research/building-effective-agents) —
  the evaluator-optimizer pattern is essentially a loop with a declared stop condition.

## In this repo

- Rule: `agents/rules/loop-engineering.md`.
- Skills: `loop-new`, `loop-close`.
- Playbook: `playbooks/loop_engineering.md`.
- Reference: [[Loops]].
