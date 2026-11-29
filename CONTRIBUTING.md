# Contributing

saas-platform is proprietary software; see [`LICENSE`](LICENSE). Contributions are accepted only from people who have the owner's written permission. Pull requests from others are closed without review. Bug reports are welcome.

## Before you start

- Read [`README.md`](README.md) and [`docs/dev-setup.md`](docs/dev-setup.md).
- Follow [`docs/platform/code-style.md`](docs/platform/code-style.md) and [`docs/platform/architecture-constraints.md`](docs/platform/architecture-constraints.md): layer rules, no cross-module imports, no tenant-specific conditionals.
- Every task starts from an issue ([`docs/workflow/issue-management.md`](docs/workflow/issue-management.md)).
- Agents also follow [`CLAUDE.md`](CLAUDE.md).

## Workflow

1. Branch from `main`: `feature/<module>-<feature>` or `fix/<module>-<topic>`, for example `feature/fitness-qr-checkin` ([`docs/workflow/branch-strategy.md`](docs/workflow/branch-strategy.md)). Touch only one module's folder where possible. `main` is protected: no direct pushes and no force pushes.
2. Make one logical change per pull request and keep it small enough to review in one sitting.
3. Commit with [Conventional Commits](https://www.conventionalcommits.org/), for example `feat(auth): add refresh-token rotation` or `fix(api): validate page size`.
4. Run the checks below. Add or update tests for new behaviour.
5. Open a pull request against `main` with the template in [`docs/workflow/pr-and-definition-of-done.md`](docs/workflow/pr-and-definition-of-done.md), and link the issue with `Closes #<number>`.
6. CI must pass and the code owner must approve. Pull requests are squash-merged and the branch is deleted.

## Checks

```bash
# API (Java 21, Gradle)
cd apps/api && ./gradlew build

# Web (Node 20)
cd apps/web && npm ci && npm run lint && npm run build
```

A pull request is ready only when it meets the Definition of Done in [`docs/workflow/pr-and-definition-of-done.md`](docs/workflow/pr-and-definition-of-done.md). Reviewers use [`docs/workflow/code-review-checklist.md`](docs/workflow/code-review-checklist.md).

## Reporting bugs and vulnerabilities

- Bugs: open an issue using the bug report template, with steps to reproduce, expected and actual behaviour, and the version or commit.
- Security problems: never in a public issue. Follow [`SECURITY.md`](SECURITY.md).
