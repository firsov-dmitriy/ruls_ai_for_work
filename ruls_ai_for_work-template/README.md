# ruls_ai_for_work

Centralized rules repository for AI-assisted work across ELK microfrontends.

## Recommended Structure

```text
ruls_ai_for_work/
  AGENTS.md
  README.md
  docs/
    microfrontends/
      code-style.md
      architecture.md
      local-agents-template.md
    ui/
      elk-ui-kit.md
      design-tokens.md
```

## Responsibility Split

- `AGENTS.md` — short root entrypoint with navigation rules
- `docs/microfrontends/code-style.md` — shared code style for all microfrontends
- `docs/microfrontends/architecture.md` — layers, ownership, state/data rules
- `docs/microfrontends/local-agents-template.md` — short file to copy into each MF repo
- `docs/ui/elk-ui-kit.md` — UI-lib usage and import examples
- `docs/ui/design-tokens.md` — palette, spacing, radius, token usage rules

## How To Use In Microfrontends

In each microfrontend:

1. keep a very short local `AGENTS.md`
2. point it to this central repo
3. allow only local overrides that are really project-specific

Suggested local pattern:

- central rules live in `ruls_ai_for_work`
- local repo keeps only a minimal `AGENTS.md`
- local repo can add a tiny `LOCAL_NOTES.md` only if it has special constraints
