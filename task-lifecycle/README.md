# Task lifecycle

Process rules for work from a free-form brief through a **Technical Specification**,
implementation, QA, and merge into `dev/X.Y`.

**Document language:** English for all Specs and related written artifacts.
(Chat with the user may stay in the user's language.)

## Files

| Path | Purpose |
|------|---------|
| [`../rules/task-lifecycle.mdc`](../rules/task-lifecycle.mdc) | Always-on Cursor rule (stages and gates) |
| [`../rules/release-cycle.mdc`](../rules/release-cycle.mdc) | Release cycle (`vX.Y`, `dev`/`pre` merge gates) |
| [`tech-spec-template.md`](tech-spec-template.md) | English Markdown template for the Spec (Word export source) |

The always-on rule lives under `rules/` so product repos that symlink
`.cursor/rules` → `TorgLink.Rules/rules` load it automatically.

## Stages (summary)

1. Free-form brief  
2. Draft Technical Specification (technologies + solution variants)  
3. Infrastructure (dev / test / prod)  
4. Final Spec (Markdown + Word) → approval gate  
5. YouTrack **In Progress**  
6. Implementation + developer self-test  
7. YouTrack **Test** (QA)  
8. PR → merge into `dev/X.Y`

Do not use «TZ»; use **Technical Specification** / **Tech Spec** / **Spec**.
