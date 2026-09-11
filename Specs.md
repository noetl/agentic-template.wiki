# Specs

Mirrors [`specs/`](https://github.com/noetl/agentic-template/tree/main/specs) and
[`agents/rules/spec-driven-development.md`](https://github.com/noetl/agentic-template/blob/main/agents/rules/spec-driven-development.md).

For any non-trivial feature or cross-file/cross-repo change: write the spec before the
plan, the plan before the code. The spec is the source of truth for acceptance criteria;
tracked issues execute against it, and verification checks the spec's criteria, not just
"tests pass."

## Structure

```
specs/
  templates/spec.md
  active/<slug>/spec.md     # being drafted, reviewed, or implemented against
  archive/<slug>/spec.md    # shipped (or abandoned, noted as such); every
                            # Acceptance Criteria bullet resolved and cited
```

## Spec sections

`Problem` · `Goals` / `Non-Goals` · `Constraints` · `Acceptance Criteria` (must be
checkable — a test, a demo, or a specific reviewable behavior, never "works well") ·
`Plan / Task Breakdown` · `Open Questions` (a spec is not approved while any remain) ·
`Verification Plan` · `Linked Issues` (filled in by `spec-to-tasks`).

## Lifecycle

1. `spec-new <slug> "<problem statement>"` scaffolds the spec; commit `spec(new):
   <slug>`.
2. Fill in Goals, Non-Goals, Acceptance Criteria, Plan. Resolve every Open Questions
   bullet in writing with stakeholders.
3. `spec-to-tasks <slug>` converts the Plan into tracked issues, each citing the spec
   path in its `## Pointers` section; commit `spec(tasks): <slug>`.
4. Implement per issue, in the source tree that owns the code.
5. Verify each Acceptance Criteria bullet against the Verification Plan before closing
   its issue.
6. Archive once every bullet is checked off and cited to a landing PR/commit.

## Rules

- Don't start multi-file/cross-repo implementation without a spec whose Open Questions
  are resolved, not just listed.
- A spec is append-only once shared for review — log scope changes as new dated notes
  rather than silently rewriting Goals or Acceptance Criteria after implementation has
  started.
- Durable decisions from a shipped spec get promoted to wiki/docs memory before
  archiving.

See [[Tutorial Spec Driven Development]] for a worked example and public references, and
`playbooks/spec_driven_change.md` for the operational checklist.
