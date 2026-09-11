# Agentic Template Wiki

This wiki documents [noetl/agentic-template](https://github.com/noetl/agentic-template),
a forkable coordination template for AI-assisted, multi-agent, multi-repo project work.
It has two halves:

1. **Reference** — a page-per-directory mirror of the repository: what lives where, and
   why, one level at a time.
2. **Tutorials** — a living curriculum, one lesson per working discipline, kept up to
   date as the template evolves. Unlike the reference pages, these are meant to grow:
   add examples, add pitfalls you hit, add better external references as you find them.

## Start here

- New to the template? Read [[Repository Map]] for the full layout, then [[Agents]] for
  how rules, skills, and profiles fit together.
- Want to learn a discipline hands-on? Go to [[Tutorials]].
- Looking for a specific rule or skill? Jump straight to [[Agents Rules]] or
  [[Agents Skills]].

## Reference (mirrors the repo)

| Wiki page | Mirrors |
|---|---|
| [[Repository Map]] | the full repo tree |
| [[Agents]] | `agents/README.md` |
| [[Agents Rules]] | `agents/rules/` |
| [[Agents Skills]] | `agents/skills/` |
| [[Agents Profiles]] | `agents/profiles/`, `.claude/agents/` |
| [[Memory]] | `memory/` |
| [[Handoffs]] | `handoffs/` |
| [[Sync]] | `sync/` |
| [[Specs]] | `specs/` |
| [[Prompts]] | `prompts/` |
| [[Loops]] | `loops/` |
| [[Evals]] | `evals/` |
| [[Playbooks]] | `playbooks/` |
| [[Scripts]] | `scripts/` |
| [[Entry Points]] | `CLAUDE.md`, `AGENTS.md`, `GEMINI.md`, `.cursorrules`, `.github/copilot-instructions.md` |

## Tutorials (living curriculum)

| Lesson | Discipline |
|---|---|
| [[Tutorial Memory and Coordination]] | The original memory/handoff/issue backbone |
| [[Tutorial Spec Driven Development]] | Spec before plan before code |
| [[Tutorial Prompt Engineering]] | Versioned, testable prompts |
| [[Tutorial Loop Engineering]] | Bounded, resumable agent loops |
| [[Tutorial Context Engineering]] | What belongs in an agent's context window |
| [[Tutorial Agent Regression Testing]] | Protecting shared agent behavior |
| [[Tutorial Tool and MCP Governance]] | Vetting agent capability |
| [[Tutorial Definition of Done]] | The lightweight default completion bar |

## How this wiki stays honest

The repo is the source of truth for actual rule/skill behavior — this wiki explains and
teaches, it doesn't redefine. Every reference page links back to the exact file it
mirrors. If a wiki page and the repo disagree, the repo wins; fix the wiki, don't treat
it as an alternate spec.

The [[Tutorials]] pages are explicitly living documents — update them whenever a rule
changes, a new pitfall surfaces, or a better public reference turns up. See
[[Tutorial Agent Regression Testing]] before editing anything that describes agent
behavior other people rely on.
