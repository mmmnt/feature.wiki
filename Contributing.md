# Contributing

This page follows the repository's [CONTRIBUTING.md](https://github.com/mmmnt/feature/blob/main/CONTRIBUTING.md), which is the source when the two differ.

## License

Feature is licensed under the [BSD 3-Clause License](https://github.com/mmmnt/feature/blob/main/LICENSE). A contribution, by pull request, issue or any other way, is provided under the same license. Every published `@mmmnt` package ships the same `LICENSE`.

## Setup

You need Node.js 22 or newer (CI tests on 22, 24 and 26), pnpm 10.33.0, the version pinned in `packageManager` (`corepack enable` selects it), and Docker for the local gate and the adapters' instrument tests.

```bash
git clone https://github.com/mmmnt/feature.git
cd feature
corepack enable
pnpm install
pnpm build              # every package, through turbo
pnpm typecheck
pnpm test               # each package's own tests
pnpm corpus:validate    # the corpus against schemas/
node packages/feature/bin/run.js verify   # the generated suites match their specs
node packages/feature/bin/run.js run      # and their predictions hold
```

To work on one package, filter by name: `pnpm --filter @mmmnt/feat-core test`.

## Specs are the unit of work

Feature is built spec-driven on itself: its components are specified in `.feat` files beside their code.

- Build only specs whose status is `agreed`, and only inside their `touches` globs.
- When a spec is ambiguous, stop and ask. Never guess, and never annotate the spec to cover a guess.
- [`docs/grammar-reference.md`](https://github.com/mmmnt/feature/blob/main/docs/grammar-reference.md), mirrored as [[Grammar Reference|Grammar-Reference]], is the source of truth for the language.
- A change to the language closes four layers in the same change: the grammar reference, a corpus exemplar in [`corpus/`](https://github.com/mmmnt/feature/tree/main/corpus), the parser and IR, and the whole corpus re-validated.
- A design change comes with an ADR in [`docs/adr/`](https://github.com/mmmnt/feature/tree/main/docs/adr) and an entry in its index, listed on [[ADR Index|ADR-Index]].

## Before you push

```bash
git config core.hooksPath .githooks   # once per clone: pre-push and commit-msg
scripts/ci-local.sh                   # the ubuntu jobs of ci.yml, in containers, on HEAD
git push
```

A passing run leaves a pass record for the commit, and the `pre-push` hook only checks that the record exists. CI also runs the Node versions and the Windows job the local gate leaves out. [[CI/CD|CI-CD#the-local-gate]] has every option.

## Commits

Commit titles follow [Conventional Commits](https://www.conventionalcommits.org/). The `commit-msg` hook checks them with commitlint (`commitlint.config.mjs`).

- **Types:** `feat`, `fix`, `perf`, `refactor`, `test`, `spec`, `docs`, `ci`, `build`, `chore`, `revert`
- **Scopes:** optional and free, usually the package or adapter (`fix(kurrent): …`)
- Titles and bodies may be long, and a subject may start with a spec id or an error code.

For example: `feat(stdio-jsonrpc): fault shape C carries untilReset`.

Commits on `main` must be signed, so set up commit signing (GPG or SSH) before you open a pull request.

## Releases

The title decides the release. After CI passes on `main`, `release.yml` writes a changeset from it: `feat` is a minor bump; `fix`, `perf` and `refactor` a patch; `!` or a `BREAKING CHANGE:` footer a major. To describe a change in your own words instead, run `pnpm changeset` and commit the file; a commit that adds a changeset gets no generated one.

Every `@mmmnt` package is in one fixed version group and is released at the same version. The mmmnt bot opens or updates the `chore: version packages` pull request, and merging it publishes every package to npm with provenance, creates one `vX.Y.Z` tag and GitHub Release, and publishes the VS Code extension at that version. Never push release tags by hand. [[CI/CD|CI-CD#release-releaseyml]] has the steps.

## Pull requests

1. Fork the repository and create a branch from `main`.
2. Make the change with its spec, tests and docs, and run the local gate.
3. Open a pull request. It needs the required checks and one approving review, then goes through the merge queue, which runs the checks again on the merged result and squash-merges it.

## Documentation

- A package's `README.md` is its reference. It is mirrored to this wiki on every push to `main` that changes one, from `packages/`, `adapters/`, `editors/` and `actions/`. The ADR index, the grammar reference and the evidence bundle format are mirrored too. Do not edit a page that starts with "This page is generated from …": the next sync overwrites it. Edit its source.
- The other wiki pages are edited on the wiki. The repository is the source of truth: a wiki page that disagrees with the code or a README is wrong.
- To preview a sync against a local clone of the wiki: `node scripts/wiki-sync.mjs --wiki-dir <path> --dry-run`.

## Reporting issues

Open an issue on [GitHub](https://github.com/mmmnt/feature/issues), or ask on the [Discord server](https://discord.gg/YcRqsQUQuu). Report security issues privately through the repository's [security advisories](https://github.com/mmmnt/feature/security/advisories/new).
