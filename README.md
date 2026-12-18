# workflows
A collection of reusable GitHub Actions workflows for my projects.

## Lint workflows

Run `mise install` once. Use `mise exec -- arbitre` for the repository's live
workflows and `mise exec -- arbitre general/codeql.yml` for the copyable example.
CI discovers live workflows and also lints all tracked YAML examples under
`general/`.

For staged workflow checks, run `prek install` (or `pre-commit install`). The local
hook installs pinned Arbitre itself; it does not need Mise on Git's PATH.
