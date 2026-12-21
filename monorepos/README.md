# Monorepos

How to build and operate a **Turborepo + Bun-workspaces** monorepo: repository structure and
tooling, CI/CD per project, PR checks, release automation with release-please, and a layered testing
strategy across the workspace.

These docs are generalized patterns — product names and app-specific worker names have been replaced
with generic placeholders (`<app>`, `<scope>`, `apps/web`, `apps/api`, `apps/desktop`). The
patterns, rationale, pipeline shapes, and commands are preserved.

## Contents

| File                                                             | Summary                                                                                                                                                                                                                       |
| ---------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [monorepo-structure.md](./monorepo-structure.md)                 | Workspace layout, Bun catalog, Turbo task graph, lint/format/hooks tooling.                                                                                                                                                   |
| [wrangler-env-config.md](./wrangler-env-config.md)               | Cloudflare Workers config source-of-truth: `.env` over `vars` blocks, catalog-pinned Wrangler, `compatibility_date`.                                                                                                          |
| [worker-secrets-with-deploy.md](./worker-secrets-with-deploy.md) | **Playbook.** Worker secrets ship inside `wrangler deploy --secrets-file`, one version with the code. A separate secrets step deploys on its own and is refused once a preview has uploaded an undeployed version; the empty-value guard; pin Wrangler. |
| [ci-cd-pipelines.md](./ci-cd-pipelines.md)                       | Tag-driven independent release/deploy pipelines to Cloudflare Workers + R2.                                                                                                                                                   |
| [pr-checks.md](./pr-checks.md)                                   | Two PR-gate workflows (validation + desktop E2E) and why they stay split; the gate job; Draft → Ready for review as the verification trigger.                                                                                                                                                     |
| [ci-per-project-pipelines.md](./ci-per-project-pipelines.md)     | Universal compile check plus path-filtered per-project test suites; why docs-only PRs still run the formatter.                                                                                                                |
| [public-repo-production-protection.md](./public-repo-production-protection.md) | **Playbook.** On a public repository: the `production` Environment reachable only from `main` and the release tags, no admin bypass, PR checks in their own Environment, PR required on the trunk, fork approval for all external contributors, secret scanning; the five-read audit for the day a repository goes public. |
| [dependabot-and-pinned-actions.md](./dependabot-and-pinned-actions.md) | Why actions are pinned to a full SHA, why the pin needs Dependabot to stay safe, and what a bump PR does not check for you (skipped CI, majors on the deploy path, lockfile conflicts). |
| [release-gated-verification.md](./release-gated-verification.md) | **Normative.** A publish step never runs without a `verify` job on the same SHA; one `verify` for hook, candidate and release; pick PR-time checks by who merges; platform E2E on the ready candidate and at the tag; bots are billed too; five-minute audit of an existing repo. A required check with candidate-only verification: classify job, immediate pass for ordinary and stacked PRs. |
| [ci-runner-cost.md](./ci-runner-cost.md)                         | The other half of the bill: runner-OS multipliers, the per-PR → on-merge → nightly ladder, and why moving a suite to a cheaper runner can turn it green without testing anything.                                             |
| [ci-runner-hosting.md](./ci-runner-hosting.md)                   | The third axis: who owns the machine. What Depot / Blacksmith / Namespace actually sell (and the GitHub-organization requirement none of them lead with), the four bottlenecks a faster runner cannot fix, and what a self-hosted runner really costs you.                   |
| [actions-cache-lifecycle.md](./actions-cache-lifecycle.md)       | The free-but-capped 10 GB cache: why deleting the branch on merge leaves the PR's caches behind, why a per-SHA key is a leak, why a release-only pipeline can never read its own cache, and the `pull_request: closed` cleanup that deletes by id rather than by key.       |
| [release-automation.md](./release-automation.md)                 | **Why** release-please: manifest mode, drift-free versioning, and the closure rule that decides how many version lines a repo may have.                                                                                       |
| [release-please-playbook.md](./release-please-playbook.md)       | **How**: pick the topology, drop in the four files, wire the PAT, retire the `production` branch, verify the release PR and keep its generated changelogs out of the formatter. Start here when adopting it in a repo.                                                                              |
| [npm-trusted-publishing.md](./npm-trusted-publishing.md) | **Default for npm packages:** CI publishes with trusted publishing (OIDC, Node 24), never a stored token; one placeholder publish by hand claims the name; why npm answers 404 or `EOTP` on a token publish. |
| [testing-strategy.md](./testing-strategy.md)                     | Layered testing model (unit → component → integration → E2E) overview.                                                                                                                                                        |

### testing/

| File                                                             | Summary                                                                |
| ---------------------------------------------------------------- | ---------------------------------------------------------------------- |
| [testing/unit-and-component.md](./testing/unit-and-component.md) | Co-located Vitest unit/component tests, fixtures, selector priority.   |
| [testing/integration.md](./testing/integration.md)               | In-process API tests against a real Neon branch (no mocks, no server). |
| [testing/e2e.md](./testing/e2e.md)                               | Playwright full-stack E2E: hydration, auth reuse, testid selectors.    |
| [testing/ci.md](./testing/ci.md)                                 | Running the suites in CI on a shared Neon branch; drift/quoting traps. |
