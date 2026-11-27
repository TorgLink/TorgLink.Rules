# CI / CD

Shared CI/CD scripts and workflow fragments for the TorgLink product family.

Put here:

| Area | Scope |
|------|--------|
| Build | Reusable build/restore/test scripts across repos |
| Publish | Release packaging, artifacts, version stamping |
| Pipelines | GitHub Actions (or other) workflow templates and helpers |
| Submodules | Checkout/init patterns used by product pipelines |

## Status

Scaffold only. Concrete scripts and workflow files will be added in this folder.

Product repositories should call or copy from this source of truth rather than
maintaining divergent long-lived CI helpers. After changes on `main`, bump the
`TorgLink.Rules` submodule pointer in each consumer that needs them.
