# Package Reference

Feature is 27 `@mmmnt` packages on npm, a VS Code extension and a GitHub Action. The 27 packages are one fixed version group ([`.changeset/config.json`](https://github.com/mmmnt/feature/blob/main/.changeset/config.json)): a release publishes all of them at one version. The versions below are each `package.json` on `main` now. Each package has its own wiki page, generated from its `README.md`.

All packages are licensed BSD-3-Clause and need Node.js 22 or newer. Adapters are named in `feat.config.json` by package name or local path and loaded at run time; none is a dependency of the CLI.

## Toolchain

| Package | Version | Page | Role |
| --- | --- | --- | --- |
| `@mmmnt/feature` | 0.17.1 | [[@mmmnt/feature\|@mmmnt-feature]] | The `feat` CLI: the commands, schema resolution, evidence and exit codes |
| `@mmmnt/feat-core` | 0.17.1 | [[@mmmnt/feat-core\|@mmmnt-feat-core]] | Recursive-descent parser to the BuiltSpec IR, closed-reference validation |
| `@mmmnt/feat-types` | 0.17.1 | [[@mmmnt/feat-types\|@mmmnt-feat-types]] | TypeScript types for the IR, config, reports and adapter interfaces, mirroring `schemas/`; no dependencies |
| `@mmmnt/feat-derive` | 0.17.1 | [[@mmmnt/feat-derive\|@mmmnt-feat-derive]] | BuiltSpec IR and config to a test topology; pure |
| `@mmmnt/feat-emit-ts` | 0.17.1 | [[@mmmnt/feat-emit-ts\|@mmmnt-feat-emit-ts]] | Test topology to a complete, deterministic Vitest file; pure |
| `@mmmnt/feat-runtime` | 0.17.1 | [[@mmmnt/feat-runtime\|@mmmnt-feat-runtime]] | What generated tests import: config and adapter loading, the harness, the prediction matcher |
| `@mmmnt/feat-runner` | 0.17.1 | [[@mmmnt/feat-runner\|@mmmnt-feat-runner]] | Runs the project's Vitest as a subprocess: spec filtering, the serial pass, exit codes, JUnit |
| `@mmmnt/feat-analyze` | 0.17.1 | [[@mmmnt/feat-analyze\|@mmmnt-feat-analyze]] | Lint, audit (B1 to B3) and formatting for specs; pure |
| `@mmmnt/feat-grammar` | 0.17.1 | [[@mmmnt/feat-grammar\|@mmmnt-feat-grammar]] | The TextMate grammar for `.feat`, for editors, Shiki and other highlighters |
| `@mmmnt/feat-adapter-kit` | 0.17.1 | [[@mmmnt/feat-adapter-kit\|@mmmnt-feat-adapter-kit]] | Conformance suites for adapter authors |
| `@mmmnt/feat-cdk` | 0.17.1 | [[@mmmnt/feat-cdk\|@mmmnt-feat-cdk]] | A response adapter that derives a deployment (resources, SSM contract, dependency closure) from a CDK cloud assembly |

## Adapters

| Package | Version | Page | Role | What it does |
| --- | --- | --- | --- | --- |
| `@mmmnt/feat-adapter-handler` | 0.17.1 | [[handler\|@mmmnt-feat-adapter-handler]] | response | Invokes a module's exported function in process |
| `@mmmnt/feat-adapter-http` | 0.17.1 | [[http\|@mmmnt-feat-adapter-http]] | response | Invokes HTTP routes; actor headers from the actor registry |
| `@mmmnt/feat-adapter-playwright` | 0.17.1 | [[playwright\|@mmmnt-feat-adapter-playwright]] | response | A command is a real browser journey |
| `@mmmnt/feat-adapter-stdio-jsonrpc` | 0.17.1 | [[stdio-jsonrpc\|@mmmnt-feat-adapter-stdio-jsonrpc]] | response, service | The Feat Host Protocol: JSON-RPC 2.0 on a spec host's stdio |
| `@mmmnt/feat-schema-json` | 0.17.1 | [[schema-json\|@mmmnt-feat-schema-json]] | schema | JSON Schema resolution and validation at generate time |
| `@mmmnt/feat-adapter-fs` | 0.17.1 | [[fs\|@mmmnt-feat-adapter-fs]] | service | Files written during the capture window |
| `@mmmnt/feat-adapter-memory` | 0.17.1 | [[memory\|@mmmnt-feat-adapter-memory]] | service | In-memory events for deliver-triggered specs, no infrastructure |
| `@mmmnt/feat-adapter-model` | 0.17.1 | [[model\|@mmmnt-feat-adapter-model]] | service | A recorded judge: seeded answers and captured asks in a JSON Lines file; never calls a model |
| `@mmmnt/feat-adapter-dynamodb` | 0.17.1 | [[dynamodb\|@mmmnt-feat-adapter-dynamodb]] | service | DynamoDB writes captured through DynamoDB Streams |
| `@mmmnt/feat-adapter-kafka` | 0.17.1 | [[kafka\|@mmmnt-feat-adapter-kafka]] | service | Namespaced Kafka topics read at the last stable offset |
| `@mmmnt/feat-adapter-kms` | 0.17.1 | [[kms\|@mmmnt-feat-adapter-kms]] | service | A snapshot diff of KMS key state |
| `@mmmnt/feat-adapter-kurrent` | 0.17.1 | [[kurrent\|@mmmnt-feat-adapter-kurrent]] | service | KurrentDB's `$all` log as the capture window, with a fence-marker settle |
| `@mmmnt/feat-adapter-neo4j` | 0.17.1 | [[neo4j\|@mmmnt-feat-adapter-neo4j]] | service | A snapshot diff of the namespace's graph, node and relationship seeds |
| `@mmmnt/feat-adapter-redis` | 0.17.1 | [[redis\|@mmmnt-feat-adapter-redis]] | service | A snapshot diff of the namespace's keys |
| `@mmmnt/feat-adapter-stripe` | 0.17.1 | [[stripe\|@mmmnt-feat-adapter-stripe]] | service | The Stripe Events API as the capture window |
| `@mmmnt/feat-fault-proxy` | 0.17.1 | [[fault-proxy\|@mmmnt-feat-fault-proxy]] | library | Transport faults (timeout, reset, partition, broker loss) through Toxiproxy, for the product adapters |

## Editor and CI

| Package | Version | Page | What it is |
| --- | --- | --- | --- |
| `feat-vscode` (`editors/vscode`, `mmmnt.feat-vscode`) | 0.1.55 | [[VS Code Extension\|VS-Code-Extension]] | Highlighting from `@mmmnt/feat-grammar` and live, spec-anchored feedback from `feat watch --json`. Published to the VS Code Marketplace and Open VSX, not npm. A toolchain release publishes it at the toolchain's version |
| `@mmmnt/feat-pr-report` (`actions/pr-report`) | 0.1.0 | [[PR Report Action\|PR-Report-Action]] | A GitHub Action: a run's evidence bundles, jobs and attestations as one updating pull request comment and one check run. Private: not published to npm |

[`editor/feat.tmLanguage.json`](https://github.com/mmmnt/feature/blob/main/editor/feat.tmLanguage.json) is a copy of the grammar for other editors.

## Dependency graph

Read from the `dependencies` of each `package.json`.

```
@mmmnt/feat-types      (no dependencies)
 ├── @mmmnt/feat-runtime            (also ajv, ajv-formats)
 │    └── @mmmnt/feat-core
 ├── @mmmnt/feat-derive
 │    └── @mmmnt/feat-emit-ts
 ├── @mmmnt/feat-runner             (peer: vitest)
 ├── @mmmnt/feat-analyze
 ├── @mmmnt/feat-adapter-kit        (peer: vitest)
 ├── @mmmnt/feat-cdk
 └── every adapter but feat-fault-proxy

@mmmnt/feature  -> analyze, core, derive, emit-ts, runner, runtime, types   (also @oclif/core; peer: vitest)
@mmmnt/feat-grammar      (no dependencies)
@mmmnt/feat-fault-proxy  (toxiproxy-node-client only)
```

| Adapter | Other `@mmmnt` dependencies | Other dependencies |
| --- | --- | --- |
| `dynamodb` | stdio-jsonrpc, fault-proxy | the AWS SDK DynamoDB, Streams and credential clients |
| `kafka` | fault-proxy | `@confluentinc/kafka-javascript` |
| `kms` | fault-proxy | `@aws-sdk/client-kms` |
| `kurrent` | stdio-jsonrpc, fault-proxy | `@kurrent/kurrentdb-client` |
| `neo4j` | stdio-jsonrpc, fault-proxy | `neo4j-driver` |
| `redis` | stdio-jsonrpc | `redis` |
| `stdio-jsonrpc`, `schema-json` | | `ajv`, `ajv-formats` |
| `playwright` | | peer: `playwright` |
| `handler`, `http`, `fs`, `memory`, `model`, `stripe` | | |

The store adapters use `stdio-jsonrpc` for seed transforms and `fault-proxy` for transport faults. No adapter imports a pipeline package, and the runtime imports no adapter: it loads each one by specifier at run time.

## Which command uses which package

Read from the imports of each command in `packages/feature/src/commands/`. "The pipeline" is `packages/feature/src/pipeline.ts`: feat-core, feat-derive, feat-emit-ts and feat-runtime, plus the configured schema adapter.

| Command | Packages |
| --- | --- |
| `parse` | feat-core, feat-runtime |
| `generate`, `verify` | the pipeline |
| `run` | the pipeline, feat-runner; each generated file imports feat-runtime, which loads the adapters |
| `watch` | the pipeline, feat-runner |
| `lint`, `audit` | feat-analyze, feat-core, and the pipeline's spec discovery |
| `fmt` | feat-analyze, and the pipeline's spec discovery |
| `diff` | feat-core |
| `report` | the CLI's evidence module |
| `init` | none: it writes three files and installs the starter dependencies |

## Repository layout

```
packages/<name>/     the toolchain: src/, README.md, CHANGELOG.md, package.json, and the package's .feat specs where it has them
adapters/<name>/     one directory per adapter, laid out the same way
editors/vscode/      the VS Code extension (its own npm lockfile)
editor/              feat.tmLanguage.json for other editors
actions/pr-report/   the PR report GitHub Action
corpus/              the language exemplars: .feat, .contract.json, .ir.json, feat.config.json
schemas/             JSON Schemas for the IR, contracts, config, evidence and the Feat Host Protocol
docs/                the grammar reference, the evidence bundle format, adr/
scripts/             the local gate, wiki-sync, publish-changed
```

## Further reading

- [[Architecture]]: how the packages fit together
- [[Pipeline]]: what each package does to a spec, stage by stage
