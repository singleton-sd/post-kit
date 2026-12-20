# Releasing PostKit packages

How `@singleton-sd/post-kit-*` versions are computed and published. Describes the
automation as implemented in `.github/workflows/release.yml` and
`scripts/release-changed.mjs`.

On merge to `main`, the Release workflow commits version bumps and
`CHANGELOG.md`, pushes that commit plus tags with the **singleton-release**
GitHub App, then publishes to npmjs and creates GitHub Releases.

Consumer install / semver guidance:
[`guides/packages.md`](../guides/packages.md). Pipeline overview and secrets
policy: [`pr-pipelines.md`](../pr-pipelines.md). Human npm gates:
[`SETUP.md`](../../SETUP.md).

## What triggers a release

| Trigger | Behavior |
| --- | --- |
| Push to **`main`** whose subject does **not** start with `chore(release):` | Runs `release.yml` |
| `workflow_dispatch` | Same job, manual (also used to reconcile missing npm / GitHub Releases) |

The `chore(release): Release package versions [skip ci]` commit does **not**
re-run the job. Loop prevention is that commit message, not the GitHub actor.

The workflow has two jobs (.github#110):

1. **prepare** (untrusted, `contents: read` only: no `id-token`, no App token,
   no secrets). Checks out `main` (`fetch-depth: 0`,
   `persist-credentials: false`), installs with **pnpm 9.15.0** (must match
   root `packageManager`) and **Node 24**, runs
   `node scripts/release-changed.mjs --prepare <dir>` (plans, writes the bumped
   package.json files and `CHANGELOG.md` into the tree, no commit, tag, push or
   publish, and writes `plan.json`), builds the released packages and their
   workspace dependencies, and `pnpm pack`s each one (`workspace:*` is
   rewritten to the bumped versions, as `pnpm publish` did). It uploads
   `plan.json`, the changed files and the tarballs.
2. **publish** (runs no repo code: no install, no `node`/`pnpm`, no repo scripts
   or hooks; `contents: read` + `id-token: write`). Upgrades the runner to
   **npm 11.5.1**, then checks the artifact with bash, git, jq, perl and tar
   against the prepared `main` commit: plan shape, package names and paths,
   that each package.json changes only its version line, that `CHANGELOG.md`
   is exactly the new section on top of the old file, the artifact file list,
   and each tarball's name, version and workspace dependency versions. It
   commits and tags as `singleton-release[bot]`, mints the App token with
   `singleton-sd/.github/actions/release-app-token@v1` (key read from Azure Key
   Vault over main-only OIDC), pushes, publishes the tarballs with
   `npm publish --ignore-scripts`, and creates the GitHub Releases.

The split keeps the App token and the npm OIDC token away from repo code. It
does not prove the built `dist/` is clean: publish checks each tarball's
package.json, not its code.

If nothing needs a bump and no last tag sits at HEAD, prepare writes a `none`
plan and publish is skipped. If last tags sit at HEAD, the plan is `reconcile`:
publish packs nothing new, and only publishes missing npm versions and creates
missing GitHub Releases.

## Which packages are released

Every workspace package whose name starts with `@singleton-sd/post-kit-` and is
not private. Today that is:

- `@singleton-sd/post-kit-types`
- `@singleton-sd/post-kit-email`
- `@singleton-sd/post-kit-compiler`
- `@singleton-sd/post-kit-client`
- `@singleton-sd/post-kit-publisher`
- `@singleton-sd/post-kit-editor`

Each package bumps **independently** when it has releasable conventional commits
since its last reachable `@scope/name@version` tag (path-aware: only commits that
touch that package’s paths count). The next version is the max of `package.json`
and the last tag, then incremented. Bump rules:

| Conventional commit | Increment |
| --- | --- |
| `fix:` / `perf:` | patch |
| `feat:` | minor |
| `BREAKING CHANGE` footer or `type!:` / `type(scope)!:` | major |

After planning bumps, CI (prepare, then publish):

1. Writes the new version into each package.json. Those versions are what
   `pnpm pack` uses to rewrite `workspace:*`.
2. Prepends a dated section to `CHANGELOG.md`.
3. Commits `chore(release): Release package versions [skip ci]`.
4. Pushes **HEAD:main** and annotated tags in **one atomic** `git push`
   (`refs/tags/@singleton-sd/post-kit-*@x.y.z`) with the App token in a
   one-command `http.extraheader`, never stored in git config. If
   `main` has moved, the push fails closed; a later run re-plans from the new
   tip instead of tagging a stale version.
5. Publishes changed packages to **npmjs** via **Trusted Publishing (OIDC)** —
   `permissions: id-token: write` on the publish job; **no `NPM_TOKEN`**. It
   publishes the tarballs prepare packed, with `--ignore-scripts`, and skips
   versions already on npmjs.
6. Creates **GitHub Releases** per tag with `gh release create --generate-notes`
   in the format of `scripts/github-releases.mjs`, skipping existing ones.

Commit and tags are pushed **before** publish so a later retry cannot bind an
already-published version to a newer HEAD. If publish stops after the push,
use **Re-run all jobs** (or `workflow_dispatch`), not **Re-run failed jobs**:
prepare must re-plan on the release commit to produce a `reconcile` plan. A
retry with no new bump republishes
any **tag-at-HEAD** still missing on npm and creates missing GitHub Releases
(annotated tags are peeled to the commit they point at).

That retry does **not** cover a tag that is **behind HEAD** (for example npm
publish failed, then more commits landed on `main`). Recover that version
from the tag’s own tree:

1. `git fetch --tags` and `git switch --detach <tag>`
   (example: `@singleton-sd/post-kit-email@0.6.0`).
2. From that commit, publish the package to npm and
   `gh release create <tag> --generate-notes`.
3. Do not move the tag onto HEAD or bump past the missing version until it
   exists on npm.

## Contributor requirements (so a release is correct)

For product PRs that should affect published packages:

1. Use conventional commit subjects that match the intended bump (`feat`,
   `fix`, `perf`, or a breaking marker when the public API breaks).
2. Touch only the package(s) that own the change; path filtering drives bumps.
3. Keep hub churn minimal (`pnpm-lock.yaml` only via `pnpm install`, etc. — see
   `AGENTS.md`).
4. Do **not** hand-edit package versions for release; the Release workflow owns
   version numbers.

Humans merge PRs. Merging to `main` is what starts the release path.

## Maintainer checklist

Before relying on automated publish:

1. npmjs org access for `@singleton-sd`.
2. Per-package **Trusted Publisher** (GitHub Actions): org `singleton-sd`,
   repository `post-kit`, workflow filename `release.yml`, allowed action
   `npm publish` — details in [`SETUP.md`](../../SETUP.md).
3. After OIDC publish works: npm **Publishing access → Require 2FA and disallow
   tokens** (human setting on each package).
4. Install the **singleton-release** GitHub App on this repository. Set
   `RELEASE_APP_ID` and the `AZURE_RELEASE_CLIENT_ID`, `AZURE_TENANT_ID`,
   `AZURE_SUBSCRIPTION_ID` and `AZURE_RELEASE_KEY_VAULT_NAME` variables (the
   App key lives in Key Vault; `RELEASE_APP_PRIVATE_KEY` is only the fallback
   when no Azure variable is set). Put that
   App on the main ruleset **bypass list**. Do not add a PAT or GitHub Actions
   as a bypass actor.
5. Default-branch rulesets (required PR, CodeRabbit, status checks) may stay
   on. They must **not** apply to `refs/tags/**`.

After a release run:

1. Confirm the Release workflow succeeded.
2. Confirm the release commit is on `main`, each intended tag exists, and each
   has a GitHub Release.
3. Spot-check npm (`npm pack @singleton-sd/<pkg>@<version>` or the registry
   version URL) if anything looks off.

## Authentication (no tokens in GitHub Secrets except the App key)

npm publish uses **GitHub Actions OIDC → npm Trusted Publishing**. Do not add
`NPM_TOKEN` / `NODE_AUTH_TOKEN` or Key Vault publish secrets for this path.

The workflow sets `permissions: {}` at the workflow level (deny by default).
prepare gets `contents: read` only. publish gets:

| Permission | Why |
| --- | --- |
| `contents: read` | Checkout metadata on `GITHUB_TOKEN` (the App token does the writes) |
| `id-token: write` | npm Trusted Publishing (OIDC) and the Key Vault login |

Push and tags use the singleton-release installation token for the atomic push
only. `gh release` receives that token as `GH_TOKEN`. The job that holds these
tokens runs no repo code.

App/runtime secrets (API keys, provider credentials) stay in Azure Key Vault
and are unrelated to package publish. Do not document or paste credentials
here — follow [`pr-pipelines.md`](../pr-pipelines.md).

## Out of scope for agents

- Agents **never** merge PRs to `main`.
- Agents **never** publish to npm interactively and **never** run
  `pnpm release:ci` against production as a substitute for the workflow.
- Agents open PRs with `Closes #N`; humans merge; releases follow from `main`.
