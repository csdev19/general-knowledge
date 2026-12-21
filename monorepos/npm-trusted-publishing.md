# npm publishing: trusted publishing, never a stored token

> **The default for every npm package we publish.** CI publishes with npm **trusted publishing**
> (GitHub OIDC). No npm token lives in GitHub, in a laptop `.npmrc`, or anywhere else. The only
> manual publish is a one-time **placeholder** that creates the package name, because npm cannot
> trust a publisher for a package that does not exist yet.

## Why not a token

A granular token with write access works only if it also **bypasses 2FA**: without that, npm stops
the CI publish with `EOTP` ("requires a one-time password"). A 2FA-bypass token is a long-lived
credential that can publish without the owner, and the owner uses one in no other flow. Trusted
publishing replaces it with a short-lived OIDC token that only one workflow, in one environment, of
one repository can get.

Seen on admin-kit (2026-12-21): three releases failed before the switch.

- `404 Not Found - PUT https://registry.npmjs.org/<name>`: npm answers **404, not 401/403**, when
  the credential it got cannot publish that package (wrong scope, read-only, revoked, or a scope
  that does not exist). It does not mean the name is taken or missing.
- `EOTP` after replacing the token with a working one: the token lacked the 2FA bypass.

## Setup for a new package (in order)

1. **Claim the name with a placeholder, once, from a laptop, with 2FA.** A `package.json` with
   the real `name`, version `0.0.1`, a `repository` field pointing at the repo, and a README that
   says real releases come from CI. Nothing else in the tarball.

   ```bash
   npm login
   cd <placeholder-dir> && npm publish --access public   # asks for the 2FA code
   ```

   Why a placeholder and not the real first version: every real version then comes from CI with
   provenance. Publishing the real code by hand would leave that version without provenance forever
   (a version number can never be republished).

2. **Connect the publisher:** npmjs.com → the package → Settings → **Trusted publisher** → GitHub
   Actions: organization or user, repository, workflow file name (`release.yml`), environment
   (`release`). The names must match the workflow exactly, or npm answers the same misleading 404.

3. **Lock it:** same page, Publishing access → **require 2FA and disallow tokens**. From then on
   only the trusted workflow can publish.

4. **Revoke every npm token** created while setting this up.

5. **Release normally.** The first version after the placeholder publishes from CI; `latest` moves
   off the placeholder.

## The workflow

```yaml
publish:
  environment: release # must match the trusted publisher
  permissions:
    contents: read
    id-token: write # the OIDC token; only this job holds it
  steps:
    - uses: actions/download-artifact@<sha> # the tarball a read-only job built and verified
    - uses: actions/setup-node@<sha>
      with:
        node-version: 24 # npm 11.5.1+, the first npm that publishes with OIDC
        registry-url: https://registry.npmjs.org
    - run: npm publish ./tarball/*.tgz --provenance --access public
```

- **Node 24, not 22.** Node 22 ships npm 10, which cannot publish with OIDC and fails with 404.
- **No `NODE_AUTH_TOKEN`.** Add a workflow test that fails if `NPM_TOKEN` or `NODE_AUTH_TOKEN`
  reappears in `release.yml` (admin-kit's `scripts/workflows.test.ts` does).
- **`./tarball/*.tgz`, with the leading `./`.** Without it npm reads `tarball/<file>.tgz` as a
  GitHub `owner/repo` shorthand and tries to git-clone it.
- **Unscoped names publish under the personal account.** A scope (`@org/name`) needs that npm
  organization to exist first; a missing scope also answers 404 on publish.

## Repo rule wording

Where a repo says "never publish from a laptop", the placeholder in step 1 is the single exception:
it carries no code and exists only so the trusted publisher can be configured.

## Related

- [release-please-playbook.md](./release-please-playbook.md): the release PR and tag that start the
  publish workflow.
- [release-gated-verification.md](./release-gated-verification.md): the verify gate before publish.
- npm docs: [Trusted publishing for npm packages](https://docs.npmjs.com/trusted-publishers/).
