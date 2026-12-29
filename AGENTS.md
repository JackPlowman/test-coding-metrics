# Test Coding Metrics — AI Agent Instructions

## Project Overview

Live integration-test repository for the `JackPlowman/coding-metrics` GitHub Action, generating and displaying all 4 colour profiles (`default.svg`, `dark.svg`, `ocean.svg`, `sunset.svg`) in `README.md`.

## Key Files

- `.github/workflows/coding-metrics.yml`: runs daily, on pushes to `main`, and on `workflow_dispatch`, executing `JackPlowman/coding-metrics` for `default`, `dark`, `ocean`, and `sunset` profiles with `debug: true` and `secrets.GH_TOKEN`.
- `default.svg`, `dark.svg`, `ocean.svg`, `sunset.svg`: auto-generated SVG outputs committed by `coding-metrics.yml`. Do **not** hand-edit these files.
- `README.md`: displays all 4 generated SVGs.
- `.github/workflows/`: self-contained CI and automation workflows (`coding-metrics.yml`, `code-checks.yml`, `pull-request-tasks.yml`, `sync-labels.yml`, `clean-caches.yml`, `verify-actions-lock.yml`).
- `.github/tool-configurations/`: centralized linter and scanner configs (`.markdownlint-cli2.jsonc`, `.linkspector.yml`, `.yaml-lint.yml`, `trivy.yml`, `labeller.yml`, `labels.yml`, `pinact.yml`).
- `Justfile` and `.pre-commit-config.yaml`: local quality checks and `prek` hook definitions.

## Commands & Workflows

Run checks from the repository root (`Justfile`):

```bash
just prettier-check       # Check formatting across the repo
just prettier-format      # Format files with Prettier
just format               # Format Justfile
just format-check         # Check Justfile formatting
just editorconfig-check   # Validate .editorconfig compliance
just gitleaks-detect      # Secret scanning
just actionlint-check     # GitHub Actions syntax/lint checks
just zizmor-check         # GitHub Actions security audit (--persona=auditor)
just prek-check           # Validate .pre-commit-config.yaml
just actions-lock-check   # Verify .github/workflows/actions.lock
just install-git-hooks    # Install git hooks via prek
just update               # Relock actions and update prek hooks
```

## Conventions & CI Gates

- **PR title check (required):** `.github/workflows/pull-request-tasks.yml` enforces Conventional Commits prefixes (`feat:`, `fix:`, `bug:`, `ci:`, `refactor:`, `docs:`, `build:`, `chore:`, `chore(`, `deps(`, `feat!:`, `fix!:`, `refactor!:`, `test:`, `build(deps):`, with a trailing space after `:`).
- **Action pinning:** SHA-pin every GitHub Action and keep `.github/workflows/actions.lock` in sync (`just actions-lock-check`).
- **Generated assets:** Do not hand-edit `default.svg`, `dark.svg`, `ocean.svg`, or `sunset.svg`; let `coding-metrics.yml` regenerate them.
- **Repository hygiene:** Use LF (`\n`) line endings with a single trailing newline, signed commits, and squash-merge PRs.
