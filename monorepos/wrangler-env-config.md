# Wrangler & env config: single source of truth

_How to keep Cloudflare Workers configuration and environment variables from drifting across a
Turborepo + Bun monorepo. One source of truth per concern, no duplication in `wrangler.jsonc`._

Every app that deploys to Cloudflare Workers carries a `wrangler.jsonc`. The trap is letting that
file accumulate config that already lives elsewhere — env vars, secrets, per-environment blocks —
until the two drift apart and a deploy picks up stale values. These rules keep each concern in
exactly one place.

## Env vars live in `.env`, never in a `vars` block

**Never declare a `vars` / `[vars]` / `[env.*]` block in `wrangler.jsonc`.** Recent Wrangler
versions auto-load `.env` and `.env.local` at dev and build time, so a `vars` block duplicates
config and drifts from `.env` — which is the single source of truth.

- **Local:** each app has its own `.env` for every local variable, public/build vars and local
  Worker secrets alike (`.env.local` for a personal override; later wins). Copy the app's
  `.env.example` and fill it in, or generate `.env` from the secret store (gitignored, owner-only).
  Wrangler reads `.dev.vars` next to the config first, and loads `.env` then `.env.local` only when
  that file does not exist (verified in Wrangler 4.110, `getVarsForDev`; `@cloudflare/vite-plugin`
  calls the same function).
- **Never create `.dev.vars`.** If one exists, Wrangler silently ignores `.env` and `.env.local`,
  so values go missing or stale with no error. Delete it and move its keys into `.env`.
- **Production:** values travel in the same `wrangler deploy` as the code, through
  `--secrets-file` — never as a separate `secret put` step and never through the action's
  `secrets:` input, which deploys on its own and is refused once a version has been uploaded
  without being deployed. See [worker-secrets-with-deploy.md](./worker-secrets-with-deploy.md);
  the secret/variable matrix is in [ci-cd-pipelines.md](./ci-cd-pipelines.md).

## Deploy with Wrangler, not a parallel deploy path

The apps ship through `wrangler deploy`, from CI only (either `cloudflare/wrangler-action` or a
repo script that pins the wrangler version and passes `--secrets-file`). Don't introduce a second,
redundant deploy path (e.g. an `alchemy.run.ts` orchestrator) alongside it — two paths that both
"deploy the Worker" drift and one silently wins.

This rule forbids a parallel path; it is not an evaluation of Alchemy as the single path. That
evaluation, with what an adoption would cost and what would reopen it, is in
[infra/alchemy-evaluation.md](../infra/alchemy-evaluation.md).

## Pin Wrangler once, in the Bun catalog

Wrangler is pinned in the root `package.json` → `workspaces.catalog.wrangler`, and every app
references it as `"wrangler": "catalog:"`. Bump it in the catalog (one edit) and mirror that version
in **every** CI step that installs it globally (`bun add -g wrangler@<version>`): the release
workflows and any preview that stands in for them. An unpinned `bun add -g wrangler` installs
whatever is latest on the day, so two runs of the same tag can deploy with different tools.

## Keep `compatibility_date` current and identical

Keep `compatibility_date` current and **identical across all `wrangler.jsonc` files**. When you bump
it, set today's date and review the Cloudflare compatibility-flags changelog for behavior changes.

## After editing `wrangler.jsonc`, regenerate types

Run `wrangler types` to regenerate `worker-configuration.d.ts` after any `wrangler.jsonc` change
(bindings, services, compatibility date). Stale generated types are a common source of confusing
Worker build errors.
