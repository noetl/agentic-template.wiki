# Prompts

Mirrors [`prompts/`](https://github.com/noetl/agentic-template/tree/main/prompts) and
[`agents/rules/prompt-engineering.md`](https://github.com/noetl/agentic-template/blob/main/agents/rules/prompt-engineering.md).

A versioned library of prompts — system prompts, reusable task prompts, subagent
briefs, eval prompts — treated as durable artifacts, not throwaway chat text.

## Structure

```
prompts/
  templates/prompt.md
  library/<name>.md      # one file per prompt
```

Each prompt file's frontmatter: `name`, `version`, `status` (`draft` / `stable` /
`deprecated`), `target_models`, `created`. Body: `Intent` · `Inputs / Variables` ·
`Prompt Body` (the literal, copy-pasteable text) · `Known Failure Modes` · `Eval Notes`
· `Changelog` (append-only).

## Lifecycle

1. `prompt-new <name> "<intent>"` scaffolds the file at version 1, `draft`; commit
   `prompt(add): <name>`.
2. Test against representative inputs, including edge cases and adversarial inputs.
   Record results in Eval Notes before promoting status.
3. `prompt-iterate <name>` handles every later revision: version bump, an append-only
   Changelog line, an Eval Notes line — never a silent in-place edit. Commit
   `prompt(iterate): <name> vN`.
4. Mark `deprecated` (never delete) once superseded, noting the replacement in the
   changelog line.

## Rules

- Never bake secrets or credentials into a prompt body — reference by alias at runtime
  per `agents/rules/no-default-connection.md`.
- Never promote `draft` → `stable` without at least one recorded eval pass.
- A prompt used inside a loop's stop condition needs its eval notes updated whenever the
  loop's success/failure signal changes meaning — see [[Loops]].

See [[Tutorial Prompt Engineering]] for technique-level guidance and public references.
