# Tutorial: Spec-Driven Development

## Problem

Non-trivial features implemented straight from a chat conversation tend to drift: the
acceptance bar was never written down, so "done" gets renegotiated after the fact, scope
creeps mid-implementation, and nobody can point to what was actually agreed. This bites
hardest in multi-session or multi-agent work, where the person who agreed to the scope
and the agent implementing it may not even overlap in time.

## Core idea

Write the spec before the plan, the plan before the code. A spec is not a design
document nobody rereads — it's a small, living contract with three load-bearing parts:

1. **Problem / Goals / Non-Goals** — scope, stated positively and negatively.
2. **Acceptance Criteria** — must be *checkable*: a test, a demo script, or a specific
   reviewable behavior. "Works well" is not a criterion; "returns HTTP 429 after the
   6th request in 60s per tenant" is.
3. **Open Questions** — a spec is not approved while any remain unresolved *in writing*.
   Discussing a question in chat and forgetting to write the answer down is the single
   most common way this discipline quietly fails.

Implementation issues are generated *from* the spec's plan (not written by hand
alongside it), so every tracked task points back to the acceptance criteria it exists to
satisfy.

## Worked example

```bash
# 1. Open the spec with a one-line problem statement
/spec-new tenant-rate-limits "Noisy tenants can starve shared gateway capacity"

# 2. Fill in specs/active/2026-03-01-tenant-rate-limits/spec.md:
#    - Goals: per-tenant request ceiling; Non-Goals: cross-region limits (later)
#    - Acceptance Criteria:
#      - [ ] A tenant exceeding N req/60s gets HTTP 429 with Retry-After
#      - [ ] Limit is configurable per tenant tier via existing config service
#      - [ ] p99 added latency for non-throttled requests < 2ms
#    - Open Questions:
#      - [ ] What's the default N for existing tenants? -> resolved: 100 req/60s,
#            confirmed with platform team 2026-03-01
#
git add specs/active/2026-03-01-tenant-rate-limits/spec.md
git commit -m "spec(new): 2026-03-01-tenant-rate-limits"

# 3. Convert the plan into tracked issues once Open Questions are resolved
/spec-to-tasks 2026-03-01-tenant-rate-limits
# -> refuses if any Open Question is still unchecked, or Acceptance Criteria is empty

# 4. Implement per issue in the owning repo, verify against the Verification Plan
#    (not just "tests pass" — check each Acceptance Criteria bullet explicitly)

# 5. Archive once every bullet is checked and cited to a landing PR/commit
git mv specs/active/2026-03-01-tenant-rate-limits specs/archive/2026-03-01-tenant-rate-limits
git commit -m "spec(tasks): 2026-03-01-tenant-rate-limits closed, see #123, #124"
```

## Common pitfalls

- **"Resolved" only in chat.** If the answer to an Open Question lives only in
  conversation, a future reader (including a future agent) can't see it. Write it into
  the spec.
- **Vague acceptance criteria.** If you can't tell, mechanically, whether a bullet is
  satisfied, rewrite it before approving the spec — don't approve and hope.
- **Silent scope rewrites.** Once a spec is under implementation, don't quietly edit
  Goals or Acceptance Criteria to match what got built. Log the scope change as a new
  dated note and say why.
- **Using a spec for everything.** Small, same-session work should use
  [[Tutorial Definition of Done]] instead — a spec for a one-line config change is
  manufactured overhead in the other direction.

## Further reading

- GitHub, [spec-kit](https://github.com/github/spec-kit) — an open-source toolkit built
  specifically around spec-driven AI-assisted development; a good comparison point for
  this template's lighter-weight version.
- Martin Fowler, [Specification by Example](https://martinfowler.com/bliki/SpecificationByExample.html) —
  the "acceptance criteria as executable examples" mental model.
- Cucumber, [BDD documentation](https://cucumber.io/docs/bdd/) — Given/When/Then as one
  concrete way to make acceptance criteria checkable.
- [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119) — the MUST/SHOULD/MAY vocabulary,
  useful for writing Constraints and Acceptance Criteria unambiguously.

## In this repo

- Rule: `agents/rules/spec-driven-development.md`.
- Skills: `spec-new`, `spec-to-tasks`.
- Playbook: `playbooks/spec_driven_change.md`.
- Reference: [[Specs]].
