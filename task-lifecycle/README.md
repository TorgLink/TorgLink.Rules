# Task lifecycle

Rules for how work is specified, broken down, tracked, and released across the
TorgLink product family.

Put Cursor / agent rule files here as `*.mdc` (or supporting docs) covering:

| Area | Scope |
|------|--------|
| Technical specification | How a TZ / brief is written, what must be present, acceptance criteria |
| Spec breakdown | How an agent or developer analyzes a TZ before implementation |
| Tickets | How YouTrack issues are titled, described, typed, and linked |
| Bugs | Reproduce steps, severity, expected vs actual, fix verification |
| Features | Scope, non-goals, rollout notes, dependencies across repos/submodules |
| Release cycle | Branching, version bumps, submodule pointers, pre/dev/main flow, publish |

## Status

Scaffold only. Concrete rules will be added as separate files in this folder.

When a file should be loaded automatically by Cursor in product workspaces,
prefer a `*.mdc` with frontmatter (`alwaysApply` / `globs`) and keep the product
repo submodule pointer updated after each change on `main`.
