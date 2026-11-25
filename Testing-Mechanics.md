# Testing Mechanics

How generated suites are produced, checked and run, what a run leaves behind, and how Feature's own
repository tests itself. The command reference is on [@mmmnt/feature](@mmmnt-feature);
[Getting Started](Getting-Started) runs each command on the starter project, and [CI/CD](CI-CD)
describes Feature's own workflows and local gate.

---

## 1. Where things live

The `specs` block of `feat.config.json` defines discovery:

```json
"specs": {
  "dir": "specs",
  "pattern": "**/*.feat",
  "contractPattern": "**/*.contract.json",
  "outputPattern": "{name}.test.ts",
  "exclude": []
}
```

| Artifact | Where | Commit it? |
| --- | --- | --- |
| Specs and contracts | under `specs.dir`; `greet.feat` pairs with `greet.contract.json` beside it | yes |
| Generated tests | beside each spec, named by `outputPattern` (`greet.feat` → `greet.test.ts`) | yes, `feat verify` compares against them |
| JUnit report | `report.junitOutput` | no |
| Evidence bundles, variables sidecar | `.feature/` | no |
| Runner scratch | `node_modules/.cache/feat/` | no |

Discovery skips `node_modules`, `dist`, `.turbo`, `.git`, `coverage`, `reports` and `fixtures`
directories wherever they appear, plus anything matched by `specs.exclude` (globs relative to
`specs.dir`).

## 2. Generate, then verify

```sh
feat generate   # parse, derive, resolve schemas and fixtures, check seeds, emit; writes nothing unless every spec succeeds
feat verify     # regenerate in memory and byte-compare with the committed files
```

A missing or differing file is `VERIFY_FAILED` (exit 1). Because generation depends only on the spec,
its contract, `featVersion` and the names in the closed spaces, the same committed files serve every
tier; changing an adapter, a timeout or an option never makes `verify` fail. Never edit a generated
file: change the spec and regenerate.

## 3. Running the suites

### `feat run`

```sh
feat run                                     # every generated suite, base config
feat run --spec SPEC-USR-001                 # one spec
feat run --coverage                          # pass --coverage to Vitest
feat run --config feat.integration.config.json   # another tier
feat run --shard 2/4                         # a deterministic slice, for isolated parallel jobs
```

In order, `feat run`:

1. Loads the config (overlay merged) and resolves the environment from `environment`,
   `FEAT_ENVIRONMENT` or `ENVIRONMENT`. None is `NO_ENVIRONMENT`, exit 2. `feat init` writes
   `"environment": "spec"`.
2. Generates in memory to learn each spec's output file and the faults it arms. It does not rewrite or
   compare files on disk; it runs what is committed, so run `feat verify` first.
3. Filters by `--spec` and `--shard`, checks that no two files derive one namespace, and stops with
   `NOT_GENERATED` if a generated file is missing.
4. Computes `testTimeout` and `hookTimeout` from the active config (`timingEnvelope`: invoke allowance
   per step plus the largest eventual `convergenceTimeout`).
5. Runs the project's own Vitest through [@mmmnt/feat-runner](@mmmnt-feat-runner), with `FEAT_CONFIG`
   set to the active config. Files that arm an exclusive fault (`BrokerLoss`) run last, alone, with
   `FEAT_SERIAL=1`.

The runner resolves `vitest` from the project root and its parents and runs its `bin` directly. It
never fetches one: without a local install the run stops with `VITEST_NOT_INSTALLED` (exit 2). Add
`vitest` as a dev dependency; it is a peer of `@mmmnt/feature`, range `>=3.2.0`. The runner's Vitest
config extends the project's own `vitest.config.*`, so aliases and coverage settings apply, and it
forces `include` to exactly the generated files with `passWithNoTests: false`, so a unit-test config
cannot hide them and an empty pass fails.

### Plain Vitest

A generated file is a standard Vitest suite, so `npx vitest run specs/greet.test.ts`, an IDE's test
integration and watch mode all work. Run from the project root. Two differences from `feat run`: the
file uses Vitest's default timeouts, because timeouts are not baked into generated code, and it reads
the base config unless `FEAT_CONFIG` names another tier. A file that arms an exclusive fault is refused
(`FAULT_REQUIRES_SERIAL`) unless `FEAT_SERIAL=1`.

`feat watch --run` regenerates on a spec or contract change and reruns the affected suites;
`--json` emits the NDJSON events the [VS Code Extension](VS-Code-Extension) consumes.

### Exit codes

| Code | Meaning |
| --- | --- |
| `0` | every test passed |
| `1` | a validation failure: a failed prediction, a parse or seed error, drift, an empty pass |
| `2` | a configuration error: a refused config, an adapter that cannot be loaded, no environment, no vitest, or a harness refusal such as `CLOCK_UNSUPPORTED`, `MODE_UNSUPPORTED`, `FAULT_UNSUPPORTED`, `SEED_UNSUPPORTED`, `RANDOM_UNSUPPORTED`, `DELIVER_UNSUPPORTED`, `ROUTE_UNLOADABLE` or a `NAMESPACE_*` code |

A harness refusal happens in a suite's `beforeAll` or before a case has any effect, so Vitest would
report it as skipped tests; the runner's reporter spots the `Configuration error (exit 2):` prefix
and `feat run` exits 2.

## 4. What a failure looks like

A failed case throws one `PredictionViolation` listing every violation, each anchored to spec
coordinates:

```
Prediction violated:
  SPEC-EX-001 › "greets by name" › response › message: expected string matching /Ada/, got "Hello, stranger"
  SPEC-EX-001 › "greets by name" › filesystem[1]: UNPREDICTED record FILE_WRITTEN
```

The anchor is spec id, scenario name, outline row where there is one, then the surface (`response`,
`<service>[i]`) and the field. In JUnit each test case is named `SPEC-ID: Spec name > scenario name`.

## 5. Reports and evidence

- **JUnit.** With `"junit"` in `report.format` and `report.junitOutput` set, `feat run` writes JUnit
  XML there (one file, the serial pass merged in; `--shard` suffixes it per shard).
  `feat report` summarizes it per suite and exits 1 on any failure; `feat report --junit` prints its
  path for CI import. No JUnit file is `NO_REPORT`, exit 2.
- **Coverage.** `feat run --coverage` uses the project's Vitest coverage provider and thresholds.
- **Evidence.** `feat report --evidence` writes a `feat-evidence/2` bundle to
  `.feature/evidence/<environment>/<commit>[-<config-slug>][-dirty].json` (`--out` overrides the
  path). It records every spec with its digest and status, the `verify` result, the last run's counts
  and per-scenario results, the toolchain versions, the config digests (base and overlay) and each
  service's binding: adapter, version, consistency, timeouts, observation mode and whether fault
  consumption is observable. It is a record, never a gate. The `local` environment writes nothing
  unless `--force`. The format is on [Evidence Bundle](Evidence-Bundle).

## 6. A CI pipeline for a project

```sh
export ENVIRONMENT=ci
feat verify            # the committed tests are what the specs compile to
feat audit             # every spec is buildable (B1 to B3)
feat run --coverage    # the predictions hold
feat report --junit    # the JUnit path for the CI's test report
feat report --evidence # optional: archive the bundle as a build artifact
```

Add `feat audit --changed <target branch>` on pull requests to hold changes to their specs' `touches`
(it needs full git history, `fetch-depth: 0`), and `feat run --config <overlay>` for the integration
tier. Each shard of `--shard i/n` needs its own instruments: shards that share a store are not
isolated.

---

## 7. Feature's own repository

Feature is specified in `.feat` files beside its code, and its own suites are generated and run by
`feat`. The repository's [`feat.config.json`](https://github.com/mmmnt/feature/blob/main/feat.config.json)
(environment `toolchain`) is the spec tier; the transport and broker-loss specs that need real
product containers are excluded from it and run through
[`feat.integration.config.json`](https://github.com/mmmnt/feature/blob/main/feat.integration.config.json).

```sh
pnpm install
pnpm build            # turbo
pnpm typecheck
pnpm test             # package tests (turbo run test)
pnpm corpus:validate  # corpus IR, contracts and configs against schemas/
node packages/feature/bin/run.js verify && node packages/feature/bin/run.js run
```

`feat verify`, `feat audit`, `feat lint` and `feat run --coverage` over these specs are CI's
`Spec chain` job, on Node 22, 24 and 26. Before a push, [`scripts/ci-local.sh`](https://github.com/mmmnt/feature/blob/main/scripts/ci-local.sh)
runs CI's ubuntu jobs in containers on a fresh archive of the commit, and the `pre-push` hook refuses
a commit without its pass record. [CI/CD](CI-CD) has the jobs, the local gate and the release flow;
[Contributing](Contributing) has the setup.
