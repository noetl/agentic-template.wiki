# Agents / Profiles

Mirrors [`agents/profiles/`](https://github.com/noetl/agentic-template/tree/main/agents/profiles)
and [`.claude/agents/`](https://github.com/noetl/agentic-template/tree/main/.claude/agents).

A profile describes one agent's role, strengths, constraints, and available skills. The
same three profiles ship today, and all three currently list the same 16 skills — the
distinction between agents is about role emphasis and execution order, not tool access.

## `claude` — [profiles/claude.md](https://github.com/noetl/agentic-template/blob/main/agents/profiles/claude.md)

- **Role**: orchestration, memory management, documentation, cross-repo coordination.
- **Strengths**: architecture reasoning, multi-file coordination, documentation, sync
  notes, memory curation.
- Imported by `.claude/agents/claude.md` as the default Claude Code subagent — that
  wrapper adds `model: sonnet` and a `tools:`/`skills:` frontmatter list, then
  `@agents/profiles/claude.md`.

## `codex` — [profiles/codex.md](https://github.com/noetl/agentic-template/blob/main/agents/profiles/codex.md)

- **Role**: code changes, test-driven development, repository navigation inside project
  source trees, including linked repositories.
- **Execution order**: identify affected trees → change each independently → validate
  locally → commit/prepare PR per repo → update pointers → document sync notes.
- Also carries a "Loop engineering for code work" section: retry/test-fix/CI-fix loops
  are common here, so the profile explicitly points at `loop-new` and
  [[Tutorial Loop Engineering]] before running one unbounded.
- Imported both by `.claude/agents/codex.md` (a Claude Code subagent for Codex-style
  work) and read directly by a standalone Codex runtime via `AGENTS.md`.

## `gemini` — [profiles/gemini.md](https://github.com/noetl/agentic-template/blob/main/agents/profiles/gemini.md)

- **Role**: same coordination/orchestration role as `claude`, read via `GEMINI.md`
  rather than a Claude Code subagent wrapper.
- **Strengths**: deep codebase analysis, multi-file coordination, documentation, sync
  notes, memory curation.

## Available skills (all three profiles)

memory-add · memory-compact · sync-note · bump-pointer · handoff-open · handoff-result ·
issue-open · issue-close · spec-new · spec-to-tasks · prompt-new · prompt-iterate ·
loop-new · loop-close · eval-new · eval-record

See [[Agents Skills]] for what each one does.

## Adding a new agent/tool

1. Write `agents/profiles/<name>.md` with Role, Strengths, Constraints, Available
   Skills.
2. If the tool needs a dedicated entry point file (like `GEMINI.md`), add it at the
   repo root, following the shape of the existing ones — see [[Entry Points]].
3. If the tool is a Claude Code subagent, add `.claude/agents/<name>.md` with
   frontmatter plus `@agents/profiles/<name>.md`.
4. Any new tool/MCP server the agent needs must be registered first — see
   [[Tutorial Tool and MCP Governance]] and `agents/rules/tool-governance.md`.
