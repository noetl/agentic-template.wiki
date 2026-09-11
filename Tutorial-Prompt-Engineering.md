# Tutorial: Prompt Engineering

## Problem

A prompt that works gets copy-pasted between sessions, tweaked slightly each time, and
eventually nobody knows which version is "the real one" or why a specific line is
there. When a model upgrade or a scope change quietly breaks it, there's no eval history
to compare against — just a vague sense that "it used to work better."

## Core idea

Treat a prompt as a versioned artifact with the same rigor as code: a single source of
truth (`prompts/library/<name>.md`), an explicit version number, a `status` lifecycle
(`draft` → `stable` → `deprecated`), and an append-only changelog. The prompt body is
stored literally — copy-pasteable as-is — not described in prose, because a description
of a prompt is not testable and a prompt is.

Two disciplines make this durable rather than decorative:

1. **Eval before promote.** `draft` → `stable` requires at least one recorded eval pass
   against representative *and* adversarial inputs — not just the happy path.
2. **Version, don't overwrite.** Any semantic change is a new version with a new
   changelog line. Old versions and their changelog entries stay, so a regression can be
   traced to the exact edit that caused it.

## Worked example

```bash
/prompt-new pr-summarizer "Summarize a PR diff into a one-paragraph description for reviewers"

# Fill in prompts/library/pr-summarizer.md:
#   Inputs / Variables: {{diff}}, {{pr_title}}
#   Prompt Body: the literal system+user prompt text
#   Eval Notes: tested against 5 real PR diffs (small/large/rename-heavy/binary/merge-commit)

git add prompts/library/pr-summarizer.md
git commit -m "prompt(add): pr-summarizer"

# Later: a rename-heavy diff confuses the summarizer
/prompt-iterate pr-summarizer
#   -> bumps to v2, appends:
#      Changelog: v2 (2026-03-01): added explicit rename-vs-edit distinction to prompt
#      Eval Notes: v2 (2026-03-01): rename-heavy diff now correctly summarized
git commit -m "prompt(iterate): pr-summarizer v2"
```

## Common pitfalls

- **Baking in a credential.** A prompt body should reference a capability by name, never
  embed a token or connection string — see `agents/rules/no-default-connection.md`.
- **Promoting on vibes.** "Seemed to work in testing" is not an eval note. Write down
  what inputs were tried and what happened.
- **Deleting instead of deprecating.** Mark `status: deprecated` and note the
  replacement; don't delete a prompt that something might still reference.
- **Over-supplying context.** A prompt's `Inputs / Variables` section should say exactly
  what it needs — see [[Tutorial Context Engineering]] for why callers shouldn't guess.

## Further reading

- Anthropic, [Prompt engineering overview](https://docs.claude.com/en/docs/build-with-claude/prompt-engineering/overview) —
  the technique catalog (clear/direct instructions, examples, chain-of-thought, XML
  tags, prompt chaining).
- OpenAI, [Prompt engineering guide](https://platform.openai.com/docs/guides/prompt-engineering) —
  a second vendor's take on the same core techniques.
- [promptingguide.ai](https://www.promptingguide.ai/) — a broad, continuously updated,
  vendor-neutral reference covering techniques and failure modes.
- Wei et al., [Chain-of-Thought Prompting Elicits Reasoning in Large Language Models](https://arxiv.org/abs/2201.11903) —
  the original research behind one of the most load-bearing techniques.

## In this repo

- Rule: `agents/rules/prompt-engineering.md`.
- Skills: `prompt-new`, `prompt-iterate`.
- Playbook: `playbooks/prompt_engineering.md`.
- Reference: [[Prompts]].
