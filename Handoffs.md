# Handoffs

Mirrors [`handoffs/`](https://github.com/noetl/agentic-template/tree/main/handoffs),
[`agents/rules/handoffs.md`](https://github.com/noetl/agentic-template/blob/main/agents/rules/handoffs.md),
and [`agents/rules/handoff-routing.md`](https://github.com/noetl/agentic-template/blob/main/agents/rules/handoff-routing.md).

A file-based protocol for passing work between AI agents (Claude Code, Codex, Cursor,
Gemini, or a person picking up later) without relying on shared chat history.

## Structure

```
handoffs/
  templates/
    prompt.md     # dispatcher scaffold
    result.md     # executor scaffold
  active/
    <YYYY-MM-DD-slug>/
      round-01-prompt.md
      round-01-result.md
      round-02-prompt.md   # only if a follow-up round is needed
      round-02-result.md
  archive/
    <YYYY-MM-DD-slug>/     # closed threads, moved verbatim
```

## Lifecycle

1. Dispatcher runs `handoff-open <slug> "<description>"`, edits the prompt body to add
   phases and gates, commits `handoff(open): <slug>`.
2. Executor reads the highest-numbered `round-NN-prompt.md`, runs `handoff-result
   <slug>` to scaffold the matching result, fills it in, sets `status` to `complete` /
   `partial` / `blocked`, commits `handoff(result): <slug> round NN`.
3. Dispatcher either closes the thread (`handoff(close): <slug>`, move to `archive/`) or
   opens a new round with a follow-up prompt.

## Rules

- One thread per topic; one round is one prompt + one result file.
- Never rewrite a prior round — append a new one instead.
- Any phase that pushes, deploys, cancels, or otherwise touches shared state is gated:
  `*** Run only after explicit human go-ahead. Wait phrase: <phrase> ***`. Pure
  read-only/build-time phases run unattended.
- Public-safe: no secrets, tokens, or customer data in either file.
- A stale "active" thread should be checked against upstream `git log`/PR state before
  resuming — the work may have already shipped outside the handoff channel.

## When to use one (and when not to)

Use a handoff when the receiver won't have your chat context, the work has gated or
destructive phases, or a future agent may need to pick up the thread. Stay in chat for a
one-shot edit the current agent can finish end to end. See
`agents/rules/handoff-routing.md` for the full decision, including the newer
loop-vs-handoff distinction in [[Tutorial Loop Engineering]]: a loop that stalls against
its hard bounds escalates into a handoff rather than quietly widening its bounds.
