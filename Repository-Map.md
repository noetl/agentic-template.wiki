# Repository Map

Full layout of [noetl/agentic-template](https://github.com/noetl/agentic-template), with
a link to the wiki page that explains each part. This mirrors the tree in the repo's own
`README.md` and `CLAUDE.md` — if the repo tree changes, update this page to match.

```
AGENTS.md                          Global rules for all agents             → Entry Points
CLAUDE.md                          Claude Code entry point                 → Entry Points
GEMINI.md                          Gemini CLI entry point                  → Entry Points
.github/copilot-instructions.md    Copilot entry point                     → Entry Points
.cursorrules                       Cursor entry point                      → Entry Points

agents/                            Shared AI agent infrastructure          → Agents
  README.md                          agent mapping and adapter rules
  rules/                              modular, mandatory rule files        → Agents Rules
  skills/                             slash-command workflow definitions   → Agents Skills
  profiles/                           per-agent behavioral profiles        → Agents Profiles

.claude/                           Claude Code integration                 → Agents Profiles
  settings.json                       permissions, hooks, env
  rules -> ../agents/rules            symlink to shared rules
  skills -> ../agents/skills          symlink to shared skills
  agents/                             Claude subagent wrappers (claude.md, codex.md)

memory/                            Git-tracked long memory                 → Memory
  current.md, timeline.md, inbox/, compactions/, archive/

handoffs/                          Durable cross-agent prompt/result threads → Handoffs
  active/, archive/, templates/

sync/                              Cross-repo coordination notes           → Sync
  issues/, TEMPLATE.md

specs/                             Spec-driven development                 → Specs
  active/, archive/, templates/

prompts/                           Versioned prompt library                → Prompts
  library/, templates/

loops/                             Agent loop definitions                  → Loops
  active/, archive/, templates/

evals/                             Agent regression scenarios              → Evals
  scenarios/, templates/

playbooks/                         Operational, repeatable checklists      → Playbooks

scripts/                           Automation helpers                      → Scripts
  memory_add.sh, memory_compact.sh

repos/                             Optional linked repositories/submodules
```

## Reading order for a new fork

1. [[Entry Points]] — which file your agent actually auto-loads.
2. [[Agents]] — how rules/skills/profiles relate.
3. [[Agents Rules]] — the actual behavioral contract, grouped by theme.
4. Whichever of [[Memory]], [[Handoffs]], [[Specs]], [[Prompts]], [[Loops]], [[Evals]]
   matches the work you're about to do.
5. [[Tutorials]] when you want the "why," worked examples, and further reading, not just
   the rule text.

See [[Home]] for the tutorial curriculum built on top of this structure.
