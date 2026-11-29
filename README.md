# TorgLink.Rules

Canonical Cursor / agent rules for the TorgLink product family
(`TorgLink`, `ShortP2P`, `ShortP2P.LoRa`, and related repos).

**Source of truth:** https://github.com/TorgLink/TorgLink.Rules

Do not maintain a parallel long-lived copy of these rules inside product
repositories. Edit them here, then bump the submodule pointer in each consumer.

## Layout

```
rules/                      # Always-on Cursor project rules (*.mdc)
  git-commit-message.mdc
  project-language.mdc
  youtrack-rest-api.mdc
  youtrack-scrum.mdc
  task-lifecycle.mdc
  release-cycle.mdc
  devops.mdc
task-lifecycle/             # Tech Spec template + lifecycle docs
  README.md
  tech-spec-template.md
ci-cd/                      # Redirect only → TorgLink.CI-CD
  README.md
skills/                     # Project skills (planned)
README.md
```

Cursor loads project rules from `.cursor/rules/*.mdc` in the open workspace.
This repository keeps the canonical always-on files under `rules/` so the same
tree can be attached as a submodule without colliding with other `.cursor`
content.

`rules/task-lifecycle.mdc` is the always-on task lifecycle rule (brief → Technical
Specification → infra → implementation → QA → PR/`dev/X.Y`). All lifecycle
documents are English. `task-lifecycle/tech-spec-template.md` is the Spec
template (Markdown source for Word export).

`rules/release-cycle.mdc` covers irregular releases, YouTrack tag `vX.Y`,
code-freeze TRL Epic + `pre/X.Y`, `dev`/`pre` merge gates, and ticket-bound
branches.

`ci-cd/` is a short redirect. Scripts live in
https://github.com/TorgLink/TorgLink.CI-CD (`scripts/`).


## Use in a product repository

1. Add this repository as a submodule under `.cursor/TorgLink.Rules`:

   ```bash
   git submodule add https://github.com/TorgLink/TorgLink.Rules.git .cursor/TorgLink.Rules
   git submodule update --init --recursive
   ```

2. Expose the rules to Cursor with a **directory symlink** (tracked in git):

   ```text
   .cursor/rules  ->  TorgLink.Rules/rules
   ```

   Examples:

   ```bash
   # Linux / macOS / Git Bash
   ln -s TorgLink.Rules/rules .cursor/rules
   ```

   ```powershell
   # Windows (Developer Mode or elevated shell for symlinks)
   New-Item -ItemType SymbolicLink -Path .cursor\rules -Target TorgLink.Rules\rules
   ```

3. Commit `.gitmodules`, the submodule gitlink, and the `.cursor/rules` symlink.

After clone, consumers still need the usual submodule init; the symlink is
checked out by git when `core.symlinks` is enabled (recommended).

## Changing a rule

1. Change the `.mdc` file in this repository (`rules/`).
2. Commit and push on `TorgLink.Rules` (ticket + English bullets, same format as
   product repos; use the ticket for the product work that motivated the change,
   or a dedicated rules ticket when one exists).
3. In each product repo, update the submodule to the new commit and commit the
   pointer bump.

## Rule index

| Path | Purpose |
|------|---------|
| `rules/git-commit-message.mdc` | Commit message: ticket line + English bullets |
| `rules/project-language.mdc` | English for repository artifacts |
| `rules/youtrack-rest-api.mdc` | YouTrack via REST API; tokens stay local |
| `rules/youtrack-scrum.mdc` | TRL board and `TRL-` / `SHO-` / `SMT-` prefixes |
| `rules/task-lifecycle.mdc` | Task lifecycle + Technical Specification gates |
| `rules/release-cycle.mdc` | Release cycle: `vX.Y`, `dev`/`pre` gates, release PR `pre`→`main` |
| `rules/devops.mdc` | DevOps role: GitHub Actions; ask for target repo URLs; bash / PowerShell / SSH; secrets in memory only |
| `task-lifecycle/tech-spec-template.md` | English Spec template (Word export source) |
| `ci-cd/` | Redirect to https://github.com/TorgLink/TorgLink.CI-CD |
