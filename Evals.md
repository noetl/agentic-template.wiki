# Evals

Mirrors [`evals/`](https://github.com/noetl/agentic-template/tree/main/evals) and
[`agents/rules/agent-regression-testing.md`](https://github.com/noetl/agentic-template/blob/main/agents/rules/agent-regression-testing.md).

Regression scenarios for the shared agent instruction set — `agents/rules/`,
`agents/skills/`, `agents/profiles/` — protected the same way a test suite protects
code. Distinct from [[Prompts]]' eval notes: those cover one prompt's behavior, this
covers the instruction set every agent reads.

## Structure

```
evals/
  templates/scenario.md
  scenarios/<slug>.md      # durable, not dated — one per protected behavior
```

Each scenario: `covers` (which rule/skill/profile file(s)), `Scenario` (a concrete
situation), `Expected Behavior` (what the agent must and must not do), `Run Log`
(append-only: date, short SHA, agent/model, pass/fail, note).

## Lifecycle

1. Before changing a rule/skill/profile other agents depend on, check
   `evals/scenarios/` for coverage. If none exists and the change is substantive,
   `eval-new <slug> "<behavior>"` first — commit `eval(new): <slug>`.
2. Make the change.
3. Walk through the scenario manually (there is no automated harness here).
4. `eval-record <slug>` appends a pass/fail line with commit SHA and a short, grep-able
   note — commit `eval(record): <slug>`.

## Rules

- Never rewrite a prior Run Log entry — append only.
- A scenario whose most recent run is `fail` blocks calling the associated change done;
  fix forward and record a new run, don't delete the failing entry.
- Keep scenarios concrete (real commands, real paths), the same standard
  `agents/rules/handoffs.md` sets for result fingerprints.

See [[Tutorial Agent Regression Testing]] and `playbooks/agent_regression_testing.md`
for the full walkthrough.
