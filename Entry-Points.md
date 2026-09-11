# Entry Points

Mirrors the "Agent Entry Points" table in
[`agents/README.md`](https://github.com/noetl/agentic-template/blob/main/agents/README.md)
and the read-order lists in `CLAUDE.md` / `GEMINI.md`.

Every supported tool has exactly one file it auto-loads at session start; that file
points into the shared `agents/` content rather than duplicating it.

| Agent / tool | Entry point | How it uses shared files |
|---|---|---|
| Claude Code | `CLAUDE.md` + `.claude/settings.json` | Auto-loads Claude settings; uses `.claude/rules` / `.claude/skills` symlinks into `agents/`. Subagents in `.claude/agents/` import shared profiles. |
| Standalone Codex | `AGENTS.md` + repo context | Reads shared rules directly; should use `agents/profiles/codex.md` for role guidance. Does not read `.claude/agents/codex.md` (that's the Claude Code subagent wrapper, not the standalone runtime). |
| Gemini CLI | `GEMINI.md` | Reads `AGENTS.md`, shared memory, `agents/rules/`, `agents/profiles/gemini.md`; treats skills as documented workflows/scripts. |
| GitHub Copilot | `.github/copilot-instructions.md` | Reads shared rules, profiles, and skill docs as instructions — skills are not native Copilot commands. |
| Cursor | `.cursorrules` | Same as Copilot: reads shared rules/profiles/skill docs as instructions. |

## Claude Code's read order (from `CLAUDE.md`)

1. `AGENTS.md`
2. `agents/README.md`
3. `agents/rules/execution-model.md`
4. `memory/current.md`
5. Latest entries in `memory/inbox/`
6. Open tracked work items (if used)
7. Linked roadmap boards (if used)
8. Linked wiki/doc surfaces for impacted areas (if used)
9. `sync/issues/` in-flight notes (if used)
10. `handoffs/active/` threads whose latest result is missing/partial/blocked
11. `specs/active/` — specs currently being drafted or implemented against
12. `loops/active/` — loops currently running or paused

This is also the canonical worked example for [[Tutorial Context Engineering]]: notice
that it loads *active* state by default and defers *archived* state (`memory/archive/`,
`specs/archive/`, `loops/archive/`, `handoffs/archive/`, `evals/scenarios/`) to on-demand
lookup only.

## Adding a new tool

See [[Agents Profiles]] → "Adding a new agent/tool" for the steps: write a profile,
add an entry-point file if the tool needs one, keep it thin (frontmatter/imports only),
and register any new tool/MCP capability per [[Tutorial Tool and MCP Governance]] before
an agent profile can reference it.
