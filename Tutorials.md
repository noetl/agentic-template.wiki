# Tutorials

A living curriculum, one lesson per working discipline this template supports. Unlike
the [[Repository Map]] reference pages, these are meant to grow over time: add worked
examples you actually hit, pitfalls that bit you, and better public references as you
find them. Treat edits here as ordinary documentation edits — they don't need an
`evals/` scenario unless you're also changing a rule/skill's actual behavior (see
[[Tutorial Agent Regression Testing]] for that distinction).

## Lessons

1. [[Tutorial Memory and Coordination]] — the original backbone: durable memory,
   file-based handoffs, tracked issues, and sync notes.
2. [[Tutorial Spec Driven Development]] — spec before plan before code.
3. [[Tutorial Prompt Engineering]] — prompts as versioned, testable artifacts.
4. [[Tutorial Loop Engineering]] — bounded, resumable agent loops.
5. [[Tutorial Context Engineering]] — what belongs in an agent's context window.
6. [[Tutorial Agent Regression Testing]] — protecting shared agent behavior.
7. [[Tutorial Tool and MCP Governance]] — vetting what an agent is allowed to reach.
8. [[Tutorial Definition of Done]] — the lightweight default completion bar.

## How each lesson is structured

Every lesson follows the same shape, so they stay easy to skim and easy to extend:

- **Problem** — what goes wrong without this discipline.
- **Core idea** — the mental model in a few sentences.
- **Worked example** — using this template's actual skills and files.
- **Common pitfalls** — mistakes worth naming explicitly.
- **Further reading** — public, freely available material for going deeper. These are
  general references (research papers, vendor docs, well-known practices), not
  endorsements of a specific product — pick what's useful and skip what isn't.
- **In this repo** — links back to the rule, skill, and reference page.

## Keeping this curriculum current

- When a rule under `agents/rules/` changes in a way that affects the mental model,
  update the matching lesson in the same change, not "later."
- When you find a better public reference, replace the stale one — don't just append
  forever.
- When a new working discipline gets added to the template, add a lesson here and link
  it from [[Home]] and the sidebar.
