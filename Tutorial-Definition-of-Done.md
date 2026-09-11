# Tutorial: Definition of Done

## Problem

Not every task deserves a spec. But without *some* default bar, small tasks swing
between two failure modes: over-specced (a one-line config change gets a full spec with
Open Questions and a Verification Plan, which is pure overhead), or under-verified (the
change "looks done" but nobody checked whether the commit message follows convention, a
memory entry was needed, or a linked issue's status still says "in progress" after the
work landed).

## Core idea

Give same-session, single-scope work a short, default completion checklist instead of
either extreme:

1. The change matches what was actually asked.
2. Local validation ran where applicable.
3. The commit message follows convention.
4. A memory entry was added, if the task represents a decision worth recalling later.
5. A linked issue's status reflects what actually landed, if one exists.
6. No secrets were introduced.
7. Docs/wiki were updated in the same change set, if a public surface changed.

The other half of this discipline is the **escalation rule**: specific, named
conditions under which this checklist is *not enough*, and the task should become a
spec (scope is the issue — see [[Tutorial Spec Driven Development]]) or a tracked issue
(durability is the issue — see [[Tutorial Memory and Coordination]]). Naming the
escalation conditions explicitly is what keeps this checklist from becoming an excuse to
under-scope work that actually needed more process.

## Worked example

A genuinely small task — fixing a typo'd environment variable name in a deploy script,
done and verified in one sitting:

- ✅ Change matches the ask: yes, only the variable name changed.
- ✅ Local validation: ran the script's dry-run mode, confirmed it reads the corrected
  name.
- ✅ Commit message: `fix(deploy): correct DATABSE_URL typo to DATABASE_URL`.
- ➖ Memory entry: skipped — trivial typo fix, nothing to recall later.
- ➖ Linked issue: none existed; not needed for a task this small.
- ✅ No secrets introduced.
- ➖ Docs: no public surface changed.

Now contrast a task that *starts* this small but grows mid-session: while fixing the
typo, you notice the same variable is wrong across four services, in different
environments, and fixing it correctly requires coordinating a rollout order. That's the
signal to stop and open a spec or an issue rather than quietly turning a five-minute fix
into an unrecorded multi-repo change.

## Common pitfalls

- **Skipping the checklist because the task "feels small."** It costs seconds; the
  failure mode it prevents (an issue nobody updated, a memory entry nobody wrote) costs
  much more later.
- **Writing a full spec for checklist-sized work.** Manufactured overhead in the other
  direction — reserve specs for the conditions `spec-driven-development.md` actually
  names.
- **Not noticing scope growth mid-task.** The checklist doesn't self-limit scope; it's
  on the agent (or the person) to notice when a task has crossed into
  spec/issue territory and stop expanding it unrecorded.

## Further reading

- [Scrum Guide](https://scrumguides.org/scrum-guide.html) — the origin of "Definition of
  Done" as a shared, team-level bar for calling work complete.
- Atlassian, [Definition of Done](https://www.atlassian.com/agile/project-management/definition-of-done) —
  a practical walkthrough of writing and using a DoD checklist.
- Bill Wake, [INVEST in Good Stories, and SMART Tasks](https://xp123.com/articles/invest-in-good-stories-and-smart-tasks/) —
  useful for judging whether a task is actually checklist-sized or secretly needs to be
  broken down (or escalated to a spec) first.

## In this repo

- Rule: `agents/rules/definition-of-done.md`.
- No dedicated skill or artifact directory — this is the default path, referenced from
  `agents/rules/issue-tracking.md` and `playbooks/how_to_use_template_day_to_day.md`.
