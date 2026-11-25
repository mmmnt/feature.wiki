# CI/CD

Feature's automation is five GitHub Actions workflows in [`.github/workflows/`](https://github.com/mmmnt/feature/tree/main/.github/workflows), a merge queue on `main`, and a local gate that runs CI's ubuntu jobs before a push.

| Workflow | Runs on | What it does |
| --- | --- | --- |
| [`ci.yml`](https://github.com/mmmnt/feature/blob/main/.github/workflows/ci.yml) | Push to `main`, pull requests, the merge queue | Build, type-check, test, and run Feature's own spec chain |
| [`release.yml`](https://github.com/mmmnt/feature/blob/main/.github/workflows/release.yml) | A successful CI run on `main`, or by hand | Open the version pull request, or publish every package, tag and release |
| [`extension.yml`](https://github.com/mmmnt/feature/blob/main/.github/workflows/extension.yml) | Called by `release.yml`; an `ext-v*` tag | Package and publish the VS Code extension |
| [`dependabot-auto-merge.yml`](https://github.com/mmmnt/feature/blob/main/.github/workflows/dependabot-auto-merge.yml) | Dependabot pull requests | Approve them, and queue minor and patch updates to merge |
| [`wiki-sync.yml`](https://github.com/mmmnt/feature/blob/main/.github/workflows/wiki-sync.yml) | Push to `main` that changes a package README or anything under `docs/`, or by hand | Mirror the package READMEs and reference documents onto this wiki |

## Branch protection and the merge queue

`main` takes changes through a pull request and the merge queue:

- **Required checks:** the eight CI jobs: `Typecheck & corpus`, `Workspace tests (Node 22)`, `(Node 24)` and `(Node 26)`, `Spec chain (Node 22)`, `(Node 24)` and `(Node 26)`, and `feat-cdk on Windows`.
- **Reviews:** one approving review.
- **Signed commits** and **linear history** are required.
- **Merge queue:** the ruleset "main merge queue" runs the required checks on the queued result (CI's `merge_group` trigger) and squash-merges. It builds up to 5 entries at a time, and every entry in a group must pass.

## CI (`ci.yml`)

Four jobs, all independent:

| Job | Runs on | Steps |
| --- | --- | --- |
| `Typecheck & corpus` | ubuntu, Node 24 | `pnpm install --frozen-lockfile`, `pnpm build`, `pnpm typecheck`, `pnpm corpus:validate`, and the local gate's own test (`scripts/ci-local.test.sh`) |
| `Workspace tests` | ubuntu, Node 22, 24 and 26 | Install, build, Chromium on Node 24 for the Playwright adapter's real-browser tests, then `turbo run test` |
| `feat-cdk on Windows` | windows, Node 24 | Build `@mmmnt/feat-cdk` and its workspace dependencies, then its tests |
| `Spec chain` | ubuntu, Node 22, 24 and 26 | Install, build, then `feat verify`, `feat audit`, `feat lint` and `feat run --coverage` over Feature's own specs. On Node 24 the JUnit report and `lcov.info` are uploaded as `feat-reports` |

The matrices do not fail fast: every Node version reports. On Node 26 the Kafka client's native binary is built by `scripts/node26-kafka-native.sh` and cached.

The spec chain is Feature checking itself: its components are specified in `.feat` files beside their code, and `feat` generates and runs their suites. The repository's [`feat.config.json`](https://github.com/mmmnt/feature/blob/main/feat.config.json) is the spec tier; specs that need real product containers run through [`feat.integration.config.json`](https://github.com/mmmnt/feature/blob/main/feat.integration.config.json).

## The local gate

[`scripts/ci-local.sh`](https://github.com/mmmnt/feature/blob/main/scripts/ci-local.sh) runs the ubuntu jobs of `ci.yml` (`Typecheck & corpus`, `Workspace tests`, `Spec chain`) before a push ([ADR-0031](https://github.com/mmmnt/feature/blob/main/docs/adr/ADR-0031-local-gate.md)). It reads the jobs from `ci.yml` itself, checks a fresh `git archive` of the commit, never the working tree, and runs it in a container from a digest-pinned `node:<major>-bookworm` image ([`scripts/ci-local.images.json`](https://github.com/mmmnt/feature/blob/main/scripts/ci-local.images.json)) at the Node version in `.tool-versions`. It needs Docker and an installed workspace.

```bash
scripts/ci-local.sh               # the full gate on HEAD; a pass leaves a pass record
scripts/ci-local.sh --changed     # while working: what changed since origin/main and its dependents; no record
scripts/ci-local.sh --since <ref> # the same, against another base
scripts/ci-local.sh --rebased     # after a rebase: what differs from ORIG_HEAD, which must have a record
scripts/ci-local.sh --node 26     # another matrix Node; --all runs every one
scripts/ci-local.sh --job spec    # a subset; --ref <commit> checks another commit
scripts/ci-local.sh --list        # what would run
```

- **Pass record.** A full-gate pass writes `feat-ci-local/passed/<commit>-<runner>` in the clone's git directory; `<runner>` hashes the gate's own scripts and image pins, so changing the gate makes every record stale. `--record-path` prints the path. `--changed` and `--since` leave no record.
- **Pre-push.** [`.githooks/pre-push`](https://github.com/mmmnt/feature/blob/main/.githooks/pre-push) runs nothing: it refuses a push unless every pushed commit has a pass record. Enable it, and the `commit-msg` hook, once per clone with `git config core.hooksPath .githooks`.
- **Limits.** One gate runs at a time per machine ([`scripts/gate-lock.sh`](https://github.com/mmmnt/feature/blob/main/scripts/gate-lock.sh)). A run stops after 30 minutes (`CI_LOCAL_MAX_SECONDS`) and refuses to start with under 20 GB free in the Docker VM (`CI_LOCAL_DISK_MIN_GB`). Vitest workers default to 3 (`CI_LOCAL_MAX_WORKERS`) and workspace tests run two packages at once (`CI_LOCAL_TURBO_CONCURRENCY`). Caches are Docker volumes named `feat-ci-cache-*`, and containers a run's tests start are removed afterwards ([`scripts/docker-sweep.sh`](https://github.com/mmmnt/feature/blob/main/scripts/docker-sweep.sh)).
- **Left to CI:** the Windows job, and the Node versions other than the one run.

## Release (`release.yml`)

Runs when CI completes successfully on `main`, or by hand. A failed CI run never releases, and one release runs at a time.

1. Generates a token for the mmmnt GitHub App (`APP_ID`, `APP_PRIVATE_KEY`). Pushes made with `GITHUB_TOKEN` start no other workflows, so a version pull request opened with it would get no CI runs.
2. Installs and builds on Node 24.
3. Writes a changeset from the head commit's conventional title, unless the commit adds one: `feat` gives a minor bump; `fix`, `perf` and `refactor` a patch; `!` or a `BREAKING CHANGE` footer a major; other types none. The changeset names `@mmmnt/feature`; the fixed group bumps every package with it.
4. `changesets/action` opens or updates the **`chore: version packages`** pull request. Its version script, `pnpm changeset:version`, also regenerates the committed suites of both tiers, because their header names the emitter's version.
5. When that pull request is merged, the run has no pending changesets: `scripts/publish-changed.mjs` publishes every package whose version npm does not have yet, through OIDC trusted publishing with provenance. No npm token is stored.
6. The workflow then creates one `vX.Y.Z` tag and GitHub Release for the version, with that version's section of `packages/feature/CHANGELOG.md` as its notes. A version whose tag exists is not released again.
7. `extension.yml` publishes the VS Code extension at the same version.

Every `@mmmnt` package is one fixed version group ([`.changeset/config.json`](https://github.com/mmmnt/feature/blob/main/.changeset/config.json)), so a release publishes them all at one version. Nobody pushes release tags by hand. A Discord job reports whether the run published, updated the version pull request, or failed.

### The extension (`extension.yml`)

Builds `editors/vscode`, stamps it with the released version, packages a `.vsix` (uploaded as `feat-vscode-vsix`), and publishes `mmmnt.feat-vscode` to Open VSX and the VS Code Marketplace. Each registry is skipped when its token is not configured or already has the version. An `ext-v*` tag publishes the extension alone, at the version in `editors/vscode/package.json`.

## Dependabot (`dependabot-auto-merge.yml`)

Dependabot opens weekly pull requests, on Mondays, for three ecosystems ([`.github/dependabot.yml`](https://github.com/mmmnt/feature/blob/main/.github/dependabot.yml)): the pnpm workspace, the VS Code extension's own npm lockfile, and GitHub Actions. Minor and patch updates are grouped. For each pull request:

1. `github-actions[bot]` approves it, which satisfies the one-review rule. The approval is dismissed when Dependabot pushes, and the job approves again.
2. For a minor or patch update, the job generates an mmmnt App token and runs `gh pr merge --auto --squash`, which hands the pull request to the merge queue. The App is used because a merge made with `GITHUB_TOKEN` would not start the push run of CI on `main`, which `release.yml` follows.
3. A major update is approved but left for a person to merge.

Dependabot runs see only Dependabot secrets, so `APP_ID` and `APP_PRIVATE_KEY` must be set there as well as in the Actions secrets. The job fails with a message when they are missing.

## Wiki sync (`wiki-sync.yml`)

Runs on a push to `main` that changes a README under `packages/`, `adapters/`, `editors/` or `actions/`, anything under `docs/`, the script or the workflow, and by hand. Only in `mmmnt/feature`, not in forks.

1. Clones `https://github.com/mmmnt/feature.wiki.git` with `GITHUB_TOKEN` (`contents: write`).
2. Runs `node scripts/wiki-sync.mjs --wiki-dir wiki`. Each `@mmmnt/<pkg>` README becomes `@mmmnt-<pkg>`; `editors/vscode` becomes `VS-Code-Extension` and `actions/pr-report` `PR-Report-Action`. `docs/adr/README.md`, `docs/grammar-reference.md` and `docs/evidence-bundle.md` become `ADR-Index`, `Grammar-Reference` and `Evidence-Bundle`. Each page starts with a line naming its source file.
3. Commits as `github-actions[bot]` and pushes, only when a page changed.

To preview a sync locally:

```bash
git clone https://github.com/mmmnt/feature.wiki.git ../feature.wiki
node scripts/wiki-sync.mjs --wiki-dir ../feature.wiki --dry-run
```

Do not edit a generated page on the wiki: the next sync overwrites it. Home, the sidebar and the other pages are written on the wiki.

## Further reading

- [[Contributing]]: setup, commits, releases and pull requests
- [[Testing Mechanics|Testing-Mechanics]]: what `feat verify`, `feat run` and `feat report` do in a pipeline
- [[Package Reference|Package-Reference]]: the packages CI builds
