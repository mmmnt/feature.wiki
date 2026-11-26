# Feature

**Specify a feature once. Get the test suite that holds the code to it.**

Feature is the `.feat` execution specification language and its toolchain. A `.feat` file is the spec for one command, query, policy, projection or saga. It instructs the builder, a person or an AI agent; it predicts every observable effect of each scenario; and it compiles, deterministically, into a complete Vitest suite. An effect the system produces that the spec did not predict is a failure. The same spec compiles to the same test file, byte for byte, every time, so CI can check that the committed tests are the ones the specs say.

The current version is **0.18.0**. Every `@mmmnt` package is released at that version. Feature needs Node.js 22 or newer.

## From design to running code

Feature is the last of three tools. Each answers one question, and each hands the next something it can check.

| Tool | The question it answers |
| --- | --- |
| **[Moment](https://moment.mmmnt.ai)** | Is the design complete and consistent over time? |
| **[Facet](https://facet.mmmnt.dev)** | Does the design behave the way it says it does? Facet replays every scenario Moment derives and asserts each step, before any code exists. |
| **Feature** | Does the code do what the design decided? A `.feat` spec per command compiles into the test suite the code must pass. |

**See it on TicketWave.** [TicketWave](https://github.com/mmmnt/mmmnt/blob/main/examples/ticketwave/spec/ticketwave.moment) is an example ticketing platform: seven contexts and eight flows, modelled in Moment and [rehearsed in Facet](https://facet.mmmnt.dev). [The site walks its `RequestHold` command](https://feature.mmmnt.ai/#ticketwave) from the proven model to a `.feat` spec and the suite it compiles into. Moment's [Sample Files](https://github.com/mmmnt/mmmnt/wiki/Sample-Files#ticketwave) page shows what Moment makes of the model.

## Start here

| Page | What it covers |
| --- | --- |
| [[Why Feature\|Why-Feature]] | The translation-layer problem, what Feature adds, and how Moment, Facet and Feature fit together |
| [[Getting Started\|Getting-Started]] | Install, `feat init`, parse, generate, the handler, run, verify, and a CI pipeline, with real output |
| [[Sample Files\|Sample-Files]] | The starter project `feat init` writes, and what each corpus exemplar shows |

## The language and the toolchain

| Page | What it covers |
| --- | --- |
| [[Grammar Reference\|Grammar-Reference]] | The `.feat` v1 language, construct by construct; the source of truth for the language |
| [[Pipeline]] | How a spec becomes a passing suite: parse, resolve, derive, emit, run |
| [[Architecture]] | The packages and their dependency law, the runtime harness, the adapter interface, the Feat Host Protocol |
| [[Core Concepts\|Core-Concepts]] | Specs, prediction inversion, closed reference spaces, contracts, tiers and adapters |
| [[Testing Mechanics\|Testing-Mechanics]] | How generated suites run, what a failure looks like, reports and evidence |
| [[Package Reference\|Package-Reference]] | Every package, its role and its version |
| [[ADR Index\|ADR-Index]] | The architecture decision records, mirrored from [`docs/adr/README.md`](https://github.com/mmmnt/feature/blob/main/docs/adr/README.md) |
| [[Evidence Bundle\|Evidence-Bundle]] | The `feat-evidence/2` bundle `feat report --evidence` writes |

## Packages

These pages are generated from each package's `README.md` on every push to `main` that changes one. Edit the README, not the page.

| Package | What it does |
| --- | --- |
| [[@mmmnt/feature\|@mmmnt-feature]] | The `feat` command |
| [[@mmmnt/feat-core\|@mmmnt-feat-core]] | Recursive-descent parser, AST to BuiltSpec IR, closed-reference validation |
| [[@mmmnt/feat-types\|@mmmnt-feat-types]] | TypeScript types for the IR, config and reports |
| [[@mmmnt/feat-derive\|@mmmnt-feat-derive]] | BuiltSpec IR and config to a test topology |
| [[@mmmnt/feat-emit-ts\|@mmmnt-feat-emit-ts]] | Test topology to a complete, deterministic Vitest file |
| [[@mmmnt/feat-runtime\|@mmmnt-feat-runtime]] | What generated tests import: config and adapter loading, the harness, the prediction matcher |
| [[@mmmnt/feat-runner\|@mmmnt-feat-runner]] | Runs the project's Vitest as a subprocess |
| [[@mmmnt/feat-analyze\|@mmmnt-feat-analyze]] | Lint, audit and formatting for specs |
| [[@mmmnt/feat-grammar\|@mmmnt-feat-grammar]] | The TextMate grammar for `.feat` |
| [[@mmmnt/feat-adapter-kit\|@mmmnt-feat-adapter-kit]] | Conformance suites for adapter authors |
| [[@mmmnt/feat-cdk\|@mmmnt-feat-cdk]] | A response adapter that derives a deployment from a CDK cloud assembly |
| Adapters | Sixteen response, service, schema and library packages, listed on [[Package Reference\|Package-Reference#adapters]] and in the sidebar |
| [[VS Code Extension\|VS-Code-Extension]] | Syntax highlighting and live, spec-anchored test feedback for `.feat` files |
| [[PR Report Action\|PR-Report-Action]] | A GitHub Action that turns a run's evidence bundles and attestations into one pull request comment and check |

## Working on Feature

| Page | What it covers |
| --- | --- |
| [[Contributing]] | Setup, specs as the unit of work, the local gate, commits and releases, pull requests |
| [[CI/CD\|CI-CD]] | The CI jobs, the local gate, the release, Dependabot and wiki-sync workflows, and the merge queue |

## Elsewhere

- [feature.mmmnt.ai](https://feature.mmmnt.ai): the Feature site
- [github.com/mmmnt/feature](https://github.com/mmmnt/feature): the repository and its [README](https://github.com/mmmnt/feature#readme)
- [Discord](https://discord.gg/YcRqsQUQuu): questions and discussion

Feature is licensed under the [BSD 3-Clause License](https://github.com/mmmnt/feature/blob/main/LICENSE) (BSD-3-Clause). Every published package ships the same license.
