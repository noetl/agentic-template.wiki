# Tutorial: Agent Regression Testing

## Problem

`agents/rules/`, `agents/skills/`, and `agents/profiles/` are code for agent behavior —
every agent operating in a forked repo reads them. Edit one without checking what
depends on it, and you can silently change how every agent behaves, the same way an
unreviewed change to a shared library function breaks callers that assumed the old
behavior. Unlike application code, there's rarely a test suite to catch this — the
"test" is usually just "did the next session behave differently," discovered after the
fact.

## Core idea

Give shared behavior the same regression discipline application code gets, adapted to
the fact that there's no automated harness here: a **scenario** describes a concrete
situation an agent will plausibly encounter and what it must (and must not) do, with an
**append-only run log** recording every time it was actually checked — pass or fail,
with a commit SHA so the log is grep-able against history.

The key discipline is sequencing: add or update the scenario *before* changing the
rule/skill/profile it protects, so there's a documented "before" to compare the "after"
against — not a scenario written after the fact to rationalize whatever the new behavior
turned out to be.

## Worked example

Suppose you're about to tighten `agents/rules/issue-tracking.md` so it requires a
`## Blocked on` section even when nothing is currently blocking (previously it could be
omitted).

```bash
# 1. Check for existing coverage — none found for this specific behavior
/eval-new issue-body-required-sections "Opening a tracked issue with issue-open must always include Blocked on, even when nothing is blocking"

# Fill in Expected Behavior:
#   "issue-open must refuse to create an issue body missing ## Blocked on,
#    even if the section would just read 'nothing currently'."
git commit -m "eval(new): issue-body-required-sections"

# 2. Make the rule/skill change
#    (edit agents/rules/issue-tracking.md and agents/skills/issue-open/SKILL.md)

# 3. Walk through the scenario against the new behavior — draft an issue with
#    the updated skill, confirm it refuses/requires the section correctly

/eval-record issue-body-required-sections
#   -> appends: 2026-03-01, <short-sha>, claude: pass — issue-open now refuses
#      to create a body missing ## Blocked on
git commit -m "eval(record): issue-body-required-sections"

# 4. Commit the rule/skill change itself, citing the scenario
git commit -m "docs(agents): require Blocked on section in issue-open (evals/scenarios/issue-body-required-sections.md)"
```

If step 3 had failed, the fix-forward move is to correct the rule/skill and record a
*new* run — never to delete or edit the failing entry.

## Common pitfalls

- **Scenario written after the change, to match it.** This defeats the purpose — the
  point is a documented expectation that predates the change.
- **Deleting a failing run to "clean up."** The failing entry is the record that the
  change needs more work; removing it hides that it ever failed.
- **Vague scenarios.** "The agent should behave well" isn't checkable. Write the
  specific situation and the specific expected action, the same standard
  `agents/rules/handoffs.md` sets for result fingerprints.
- **Skipping this for "obviously safe" changes.** A wording fix to a rule's prose is
  fine to skip; a change to what an agent is required or forbidden to do is exactly the
  substantive case this discipline exists for.

## Further reading

- Martin Fowler, [Test Pyramid](https://martinfowler.com/bliki/TestPyramid.html) — the
  general shape (many cheap checks, fewer expensive ones) this discipline borrows,
  adapted for behavior that can't be unit-tested in the traditional sense.
- OpenAI, [Evals](https://github.com/openai/evals) — an open-source framework for
  building automated eval suites for LLM-driven behavior, useful if you outgrow manual
  scenario walkthroughs.
- [promptfoo](https://www.promptfoo.dev/) — an open-source tool for regression-testing
  prompts and agent behavior against a fixed test set.

## In this repo

- Rule: `agents/rules/agent-regression-testing.md`.
- Skills: `eval-new`, `eval-record`.
- Playbook: `playbooks/agent_regression_testing.md`.
- Reference: [[Evals]].
