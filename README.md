# ci

Reusable GitHub Actions workflows: verify a Node/Bun project, build one
immutable container image per commit, and deploy it through the Dokploy API.

Callers pin a full commit SHA, pass their own configuration as repository
variables and their own secrets explicitly. This repository holds no secrets
and no environment-specific values.

| Workflow | Purpose |
|---|---|
| `verify-node.yml` | Install with Bun or npm, then run `lint`, `typecheck`, `test` when defined |
| `build-image.yml` | Build with Buildx and registry cache, push `<image>:<sha>`, output `<image>:<sha>@<digest>` |
| `deploy-dokploy.yml` | Point a Dokploy application at that image, deploy, wait until the health URL reports the commit |
