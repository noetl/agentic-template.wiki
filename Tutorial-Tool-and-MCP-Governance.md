# Tutorial: Tool and MCP Governance

## Problem

Every tool, MCP server, or subagent an agent profile can call is capability — and risk.
It's easy for a new integration to arrive as a side effect of an agent profile edit
("I just added this MCP server to my `tools:` list to try something") without anyone
having decided, deliberately, what that tool can reach and who approved it. This is
especially sharp for MCP servers, which can expose arbitrary external systems (email,
calendars, databases, cloud consoles) behind a uniform tool-call interface that looks
the same regardless of what's actually behind it.

## Core idea

New capability requires a registry entry before it requires an agent profile reference,
not the other way around. The registry (a table embedded directly in
`agents/rules/tool-governance.md`, the same pattern `roadmap-boards.md` uses for board
registries) records, per tool/MCP server:

- **Scope** — what it can actually reach.
- **Risk tier** — `read-only` / `write` / `credentialed` / `destructive`.
- **Approved for** — which agent profile(s).
- **Owner** and **approved date** — who signed off, and when.

The risk tiers aren't decorative — `credentialed` tools must declare an explicit
`auth:` reference (never an ambient default, per `agents/rules/no-default-connection.md`),
and `destructive` tools require the same explicit human gate a handoff's gated phase
requires, regardless of which agent or tool triggers the call.

## Worked example

A new agent profile wants to use an MCP server that can create and comment on GitHub
issues:

```markdown
<!-- in agents/rules/tool-governance.md's registry table -->
| GitHub Issues MCP | create/comment/close issues in noetl/* repos | write | claude, codex | @alexis | 2026-03-01 |
```

Only after that row exists does `agents/profiles/claude.md` (or the relevant
`.claude/agents/*.md` frontmatter `skills:`/`tools:` list) get to reference it. If the
same server also exposed a "delete repository" capability, that specific capability
would need its own row at `destructive` tier, with an explicit note that it requires a
human gate exactly like a handoff's gated phase — not blanket approval just because the
server as a whole is approved for `write`.

Retiring it later: mark the row retired (don't delete it — the history of what was once
approved matters) and remove the reference from every profile that used it, in the same
change.

## Common pitfalls

- **Approving the server, not the capability.** An MCP server can bundle read-only,
  write, and destructive operations behind one connection — the registry entry should
  reflect the riskiest capability actually granted, or split into multiple rows if the
  server's capabilities are genuinely separable.
- **Skipping the gate because "the tool call is automated."** Automation is exactly why
  the gate matters more, not less — see `agents/rules/safety.md`.
- **Silent default credentials.** A `credentialed` tool that falls back to an ambient
  connection instead of an explicit `auth:` reference violates
  `agents/rules/no-default-connection.md` regardless of what the registry says.

## Further reading

- [Model Context Protocol](https://modelcontextprotocol.io/) — the official
  specification and docs for the protocol most of this governance model is written
  with in mind.
- [Model Context Protocol on GitHub](https://github.com/modelcontextprotocol) — the
  open-source servers, SDKs, and spec source.
- OWASP, [API Security Top 10](https://owasp.org/www-project-api-security/) — a
  vendor-neutral risk-tiering reference; useful when deciding whether a new
  tool/MCP server's capability belongs at `write` or `destructive`.

## In this repo

- Rule: `agents/rules/tool-governance.md` (registry lives inside the rule file).
- No dedicated skill — registry updates happen as part of the `docs(agents)` change
  that adds or edits an agent profile.
- Coordinates with: `agents/rules/no-default-connection.md`,
  `agents/rules/data-access-boundary.md`, `agents/rules/safety.md`.
