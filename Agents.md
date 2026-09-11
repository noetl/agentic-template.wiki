# Agents

Mirrors [`agents/README.md`](https://github.com/noetl/agentic-template/blob/main/agents/README.md).

`agents/` is the shared source of truth for how every AI coding agent behaves in a
project forked from this template. Nothing tool-specific belongs here — `agents/` holds
only policy, workflow, and profile content that every agent (Claude Code, Codex, Cursor,
Copilot, Gemini, or a future tool) reads the same way.

## The three subdirectories

| Directory | Contains | Wiki page |
|---|---|---|
| `agents/rules/` | Mandatory, modular rule files — the actual behavioral contract | [[Agents Rules]] |
| `agents/skills/` | Slash-command workflow definitions (`SKILL.md` + frontmatter) | [[Agents Skills]] |
| `agents/profiles/` | Per-agent behavioral profiles (role, strengths, constraints, skill list) | [[Agents Profiles]] |

Do not duplicate rules, skills, or profiles under tool-specific directories.
Tool-specific directories adapt these shared files to the format that tool expects.

## The Claude adapter

`.claude/` is Claude Code's adapter layer, not a second source of truth:

- `.claude/rules` and `.claude/skills` are symlinks into `agents/rules` and
  `agents/skills`, created by `init.sh` at fork time.
- `.claude/agents/*.md` are thin Claude Code subagent wrappers: frontmatter (name,
  model, tools, skills) plus a single `@agents/profiles/<name>.md` import. All the
  actual behavioral content lives in the imported profile — see [[Agents Profiles]].
- `.claude/settings.json` defines Claude Code permissions, hooks, and env. This is
  genuinely Claude-specific and has no shared-file equivalent; see [[Entry Points]].

Every other tool (Copilot, Cursor, Gemini) reads the same `agents/rules/` and
`agents/skills/` files directly as documentation, since they don't have Claude Code's
skill/subagent machinery. See [[Entry Points]] for the full per-tool mapping.

## Refactoring rule

When changing agent behavior:

1. Put the actual policy or workflow content in `agents/`.
2. Keep tool-specific files (`.claude/agents/*.md`, `.cursorrules`, etc.) thin —
   frontmatter and import/reference only.
3. If a rule applies to every agent, link to it from the tool entry point instead of
   copying its content.
4. If a Claude subagent needs new behavior, update the shared profile or skill first,
   then adjust `.claude/agents/*.md` only for Claude-specific metadata.
5. Before landing a behavior change other agents rely on, follow
   [[Tutorial Agent Regression Testing]] — add or update a scenario in `evals/`.

See [[Repository Map]] for where this fits in the overall layout.
