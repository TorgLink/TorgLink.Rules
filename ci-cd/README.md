# CI / CD — moved

CI/CD scripts for the TorgLink product family live in a dedicated repository:

**https://github.com/TorgLink/TorgLink.CI-CD**

Canonical tree: `scripts/` (build, publish, NSIS, Android, `scripts/ci/`).

This folder is only a pointer. Do not add scripts here again; edit and bump
`TorgLink.CI-CD` instead. Product repos attach that repository as a submodule
and expose it via a root `scripts` symlink (see that repo's README).
