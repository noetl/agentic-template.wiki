# Agents / Rules

Mirrors [`agents/rules/`](https://github.com/noetl/agentic-template/tree/main/agents/rules) —
27 modular, mandatory rule files. Every agent reads all of them (directly, or via the
`.claude/rules` symlink). Grouped here by theme; each entry links to the source file,
which stays the actual behavioral contract — this page summarizes and cross-links, it
doesn't restate the full text.

## Foundational architecture

- **[`execution-model.md`](https://github.com/noetl/agentic-template/blob/main/agents/rules/execution-model.md)**
  — the platform boundary: gateway = gatekeeper, workers = atomic compute,
  workflows/playbooks = ephemeral blueprints, shared state = explicit and
  reconstructable, event log = source of truth. Read this before any architecture,
  integration, or deployment proposal.
- **[`data-access-boundary.md`](https://github.com/noetl/agentic-template/blob/main/agents/rules/data-access-boundary.md)**
  — platform-owned data (event logs, queues, catalogs, credential stores) is reached
  only through the owning service API, never directly by workers/gateways/clients.
- **[`no-default-connection.md`](https://github.com/noetl/agentic-template/blob/main/agents/rules/no-default-connection.md)**
  — every credentialed workflow step declares an explicit `auth:` reference; no
  fallback, no ambient default connection.
- **[`observability.md`](https://github.com/noetl/agentic-template/blob/main/agents/rules/observability.md)**
  — every new boundary ships with a span, at least one metric, and a correlation ID;
  metrics over logs.
- **[`logging.md`](https://github.com/noetl/agentic-template/blob/main/agents/rules/logging.md)**
  — keep high-frequency paths quiet by default; INFO is for state transitions, not
  polling loops.
- **[`deployment-validation.md`](https://github.com/noetl/agentic-template/blob/main/agents/rules/deployment-validation.md)**
  — validate locally (unit/integration → build → local deploy → smoke test) before any
  shared environment.
- **[`ops-deploy.md`](https://github.com/noetl/agentic-template/blob/main/agents/rules/ops-deploy.md)**
  — prefer repository playbooks/automation over ad-hoc deploy commands; keep infra
  manifests and application source in their owning repos.
- **[`rust-analyzer.md`](https://github.com/noetl/agentic-template/blob/main/agents/rules/rust-analyzer.md)**
  — path-scoped editor config (`paths:` frontmatter) for keeping rust-analyzer's
  `linkedProjects` current across linked Rust workspaces.

## Coordination & memory

- **[`memory-workflow.md`](https://github.com/noetl/agentic-template/blob/main/agents/rules/memory-workflow.md)**
  — inbox entries via `memory-add`, periodic compaction via `memory-compact`, curation
  of `memory/current.md`; append-only, no secrets. See [[Memory]] and
  [[Tutorial Memory and Coordination]].
- **[`external-memory-systems.md`](https://github.com/noetl/agentic-template/blob/main/agents/rules/external-memory-systems.md)**
  — how local Git memory stays synchronized with GitHub Issues, Jira, GitHub Wiki, and
  Confluence as durable extensions.
- **[`issue-tracking.md`](https://github.com/noetl/agentic-template/blob/main/agents/rules/issue-tracking.md)**
  — the two-tier issue model (umbrella + submodule-round issues), required body
  sections, and when to open one instead of doing work inline. Now explicitly routes
  from a spec's plan via `spec-to-tasks`, and defers to
  [`definition-of-done.md`](#governance--hygiene) for work too small to track.
- **[`roadmap-boards.md`](https://github.com/noetl/agentic-template/blob/main/agents/rules/roadmap-boards.md)**
  — keeping GitHub Projects/Jira board status aligned with issue lifecycle; includes a
  project-specific board registry table to fill in.
- **[`wiki-maintenance.md`](https://github.com/noetl/agentic-template/blob/main/agents/rules/wiki-maintenance.md)**
  — docs move with code: first-touch coverage, update-with-code, pointer-bump checks.
- **[`submodules.md`](https://github.com/noetl/agentic-template/blob/main/agents/rules/submodules.md)**
  — linked-repository conventions: where code changes happen, how pointers get bumped,
  what to verify before committing a bump.

## Cross-agent handoffs

- **[`handoffs.md`](https://github.com/noetl/agentic-template/blob/main/agents/rules/handoffs.md)**
  — the full dispatcher/executor file-based handoff protocol: paths, round numbering,
  gating destructive phases, append-only rounds. See [[Handoffs]].
- **[`handoff-routing.md`](https://github.com/noetl/agentic-template/blob/main/agents/rules/handoff-routing.md)**
  — when to open a handoff versus just doing the work in-session, plus the newer
  loop-vs-handoff distinction (a stalled loop escalates into a handoff — see
  [[Tutorial Loop Engineering]]).

## Governance & hygiene

- **[`safety.md`](https://github.com/noetl/agentic-template/blob/main/agents/rules/safety.md)**
  — no secrets ever, no history rewrites on `main`, append-only memory, public-safe
  handoffs.
- **[`allowed-content.md`](https://github.com/noetl/agentic-template/blob/main/agents/rules/allowed-content.md)**
  — the exhaustive list of what may be committed to this repo (instructions, playbooks,
  memory, handoffs, specs, prompts, loops, evals; product code only when intentionally
  forked).
- **[`commit-conventions.md`](https://github.com/noetl/agentic-template/blob/main/agents/rules/commit-conventions.md)**
  — every commit-message prefix used across every discipline (`memory(...)`,
  `handoff(...)`, `spec(...)`, `prompt(...)`, `loop(...)`, `eval(...)`,
  `chore(sync)`, `docs(agents)`).
- **[`writing-style.md`](https://github.com/noetl/agentic-template/blob/main/agents/rules/writing-style.md)**
  — concrete language, active voice, no filler; name files/commands/outcomes
  explicitly.

## Engineering disciplines

The template's seven working disciplines beyond plain coordination. Each has its own
reference page and a paired tutorial with worked examples and further reading.

| Rule | Reference | Tutorial |
|---|---|---|
| [`spec-driven-development.md`](https://github.com/noetl/agentic-template/blob/main/agents/rules/spec-driven-development.md) | [[Specs]] | [[Tutorial Spec Driven Development]] |
| [`prompt-engineering.md`](https://github.com/noetl/agentic-template/blob/main/agents/rules/prompt-engineering.md) | [[Prompts]] | [[Tutorial Prompt Engineering]] |
| [`loop-engineering.md`](https://github.com/noetl/agentic-template/blob/main/agents/rules/loop-engineering.md) | [[Loops]] | [[Tutorial Loop Engineering]] |
| [`context-engineering.md`](https://github.com/noetl/agentic-template/blob/main/agents/rules/context-engineering.md) | (no dedicated directory — a behavioral rule) | [[Tutorial Context Engineering]] |
| [`agent-regression-testing.md`](https://github.com/noetl/agentic-template/blob/main/agents/rules/agent-regression-testing.md) | [[Evals]] | [[Tutorial Agent Regression Testing]] |
| [`tool-governance.md`](https://github.com/noetl/agentic-template/blob/main/agents/rules/tool-governance.md) | (registry lives inside the rule file itself) | [[Tutorial Tool and MCP Governance]] |
| [`definition-of-done.md`](https://github.com/noetl/agentic-template/blob/main/agents/rules/definition-of-done.md) | (no dedicated directory — a behavioral rule) | [[Tutorial Definition of Done]] |

## How these rules cross-reference each other

The rule files are deliberately interlinked rather than siloed — e.g.
`no-default-connection.md` now points at `tool-governance.md` for credentialed-tool
approval, `issue-tracking.md` points at both `spec-driven-development.md` (scope up) and
`definition-of-done.md` (scope down), and `handoff-routing.md` points at
`loop-engineering.md` for the loop-vs-handoff decision. Read a rule's own "Coordination
with other rules" section for the authoritative cross-links; this page is a map, not a
replacement for it.
