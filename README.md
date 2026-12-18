# workflows
A collection of reusable GitHub Actions workflows for my projects.

## Lint workflows

Run `mise install` once, then `mise exec -- arbitre .github/workflows/arbitre.yml general/codeql.yml`
to check the CI workflow and the copyable example. Add new workflow files and examples to
the CI action's file list.

For staged workflow checks, run `prek install` (or `pre-commit install`). The local
hook installs pinned Arbitre itself; it does not need Mise on Git's PATH.
