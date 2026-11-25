# Why Feature

Feature turns a specification into the test suite that holds the code to it. You write one `.feat` file per command, query, policy, projection or saga. `feat` compiles it, deterministically, into a complete Vitest suite, and any effect the system produces that the spec did not predict fails the run.

## The problem

Every spec-to-test approach has a translation layer between what the spec says and what the tests check:

- Gherkin needs step definitions
- contract tools need hand-written provider tests
- a Markdown spec needs a person, or a model, to decide what it means

That layer is where drift lives. The spec says one thing, the tests check another, and nobody notices until production does. A model that turns requirements into tests is the same layer moved into an LLM: different on every run, and impossible to verify.

The layer also checks only what someone thought to assert. A handler that writes the record it should and an audit event nobody asked for passes a test that looks for the record.

## What Feature adds

- **No translation layer.** The prediction is the assertion. There are no step definitions and no glue code, and no model reads the spec at test time.
- **Unpredicted is a failure.** A prediction states the complete observable footprint of a scenario: the response, the events, the records written, the messages sent. A test fails when a predicted effect is missing and when an effect nobody predicted happens. See [[Core Concepts|Core-Concepts#2-prediction-inversion-unpredicted-is-a-failure]].
- **Closed names.** Every service, command, actor, schema and variable a prediction names must be declared, or the spec does not parse. A typo fails at `feat parse`, not in a test run.
- **Same bytes every time.** The same spec, contract and declared names give the same test file, byte for byte. Generated files are committed, and `feat verify` fails the build when they drift from the specs.
- **Instructions the builder can follow.** The `construct:` and `enforce:` blocks say where the handler lives, which files it may touch, what it must enforce and what it must refuse. `feat audit` checks that every predicted rejection has its rule, and `feat audit --changed` holds a change to the files its specs declare.

| Without Feature | With Feature |
| --- | --- |
| Tests are glue code that someone maps to the spec by hand | `feat generate` compiles each spec into its suite; nobody writes a test |
| A test checks what its author thought to assert | Every observed service appears in every prediction, and an unpredicted record fails the case |
| A spec and its tests drift apart quietly | `feat verify` regenerates in memory and fails on any difference from the committed files |
| A failure points at a line of test code | A failure points into the spec: spec id, scenario, surface and field |
| An agent builds from prose and guesses | An agent builds an `agreed` spec, inside its `touches` globs, and stops to ask when an instruction is ambiguous |
| Integration tests repeat the unit tests against real services | One set of specs runs at more than one tier: an overlay config rebinds services to real products, and the generated files do not change |

## What you get from a spec

| Output | Command | What it is for |
| --- | --- | --- |
| Validation and the IR | `feat parse` | Syntax and closed-reference errors with a code, a line and a hint; the BuiltSpec IR as JSON |
| A test suite | `feat generate` | One self-contained Vitest file per spec, committed beside it |
| Drift check | `feat verify` | The committed tests are what the specs compile to |
| A run | `feat run` | The suites against the real system through adapters, with JUnit output |
| Buildability | `feat audit` | Every code-producing spec names its handler, every spec declares `touches`, every rejection is both stated and predicted |
| Language quality | `feat lint`, `feat fmt` | Unused or duplicate declarations, drafts, unstated optional fields; conservative formatting |
| Evidence | `feat report --evidence` | A [[feat-evidence/2 bundle\|Evidence-Bundle]]: every spec, its digest and status, the run's results and every service binding |
| A change summary | `feat diff` | Scenarios and contract entries added, removed or changed against a git ref |

[[Getting Started|Getting-Started]] runs these on the starter project.

## Moment, Facet and Feature

Feature is the last of three tools that take a domain from a design to verified code. Each one answers one question, and each hands the next something it can check.

| | The question it answers | What you write | What you get |
| --- | --- | --- | --- |
| **[Moment](https://moment.mmmnt.ai)** | Is the design complete and consistent over time? | A `.moment` model | Validation, every path through every flow, a board, scenarios, types and documents |
| **[Facet](https://facet.mmmnt.dev)** | Does the design behave the way it says it does? | Nothing. Facet reads what Moment derives | Every scenario replayed and asserted, before any code exists |
| **Feature** | Does the code do what the design decided? | A `.feat` spec for each command, taken from the model | Test suites compiled from the spec, the same ones every time, which gate CI |

**Moment** checks the model: contexts, aggregates, commands, events, and the flows that carry events between contexts under contracts. **Facet** replays every scenario Moment derives and asserts each step, so a broken crossing is found before any code exists.

**Feature** comes once the flows are proven. Each command, query, policy or projection of the model gets a `.feat` spec, with its schemas in the paired `.contract.json`, and the spec compiles into the suite the code must pass. The spec is written from the model by hand; Moment does not generate `.feat` files.

The order matters. A `.feat` spec is cheap to write correctly only once the design has stopped moving, and Facet is where it stops moving.

## Who it is for

- Teams who build with AI agents and want instructions an agent can follow and a result a machine can check
- Reviewers who want to see exactly what will be asserted, in the spec and in the committed suite
- Teams who want one set of specs to run in process and against real infrastructure
- Teams whose products are not written in TypeScript: the [[Feat Host Protocol|Architecture#6-the-feat-host-protocol]] drives a product in any language

## See it on a real model

[TicketWave](https://github.com/mmmnt/mmmnt/blob/main/examples/ticketwave/spec/ticketwave.moment) is an example ticketing platform modelled in Moment and [rehearsed in Facet](https://facet.mmmnt.dev). [The Feature site](https://feature.mmmnt.ai/#ticketwave) takes its `RequestHold` command from the proven model to a `.feat` spec and the suite it compiles into.
