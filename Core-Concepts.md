# Core Concepts

The model behind Feature: what a `.feat` spec is, what the toolchain checks, and what it guarantees.
The [Grammar Reference](Grammar-Reference) is the normative definition of the language; this page
explains why it is shaped the way it is. [Getting Started](Getting-Started) runs a first spec end to
end.

---

## 1. A spec is one unit of behavior

A `.feat` file specifies one command, query, policy, projection or saga (the header `type` also
accepts `infrastructure`, `integration` and `scaffold`). It has a header, two agent-zone blocks, a
contract and at least one scenario:

```feat
feat 1.0

spec SPEC-USR-001 "CreateUser"
context Users
aggregate User
type command
status agreed

construct:
  handler at handlers/create-user.ts
  touches handlers/**

enforce:
  validate input against CreateUserInput
  rejects DUPLICATE_EMAIL when a user with this email already exists

contract:
  input CreateUserInput
  response UserResponse
  record UserRow
  error ErrorResponse

scenario "rejects duplicate email":
  given:
    execute CreateUser { email: "alice@example.com", name: "Alice" }
  when: CreateUser { email: "alice@example.com", name: "Bob" }
  predict rejection DUPLICATE_EMAIL:
    response 409 ErrorResponse { code: "DUPLICATE_EMAIL" }
    database has []
```

The full exemplar, with its contract, config and expected IR, is
[`corpus/create-user/`](https://github.com/mmmnt/feature/blob/main/corpus/create-user/create-user.feat).

### Two zones

One file serves two readers. The builder (a person or an AI agent) needs instructions; the compiler
needs declarations it can check.

| | Agent zone | Compiler zone |
| --- | --- | --- |
| Sections | `construct:`, `enforce:` | `contract:`, `scenario`, `predict` |
| Grammar | Freeform. A line that matches a keyword (`handler at`, `touches`, `rejects … when`, …) becomes a typed IR node; any other line is kept verbatim as a directive | Strict and typed. Every bare word is a keyword or a name from a closed space |
| Can it fail to parse? | No | Yes, with a coded error, a line and a hint |

Instructions can say anything. Predictions can say only what a machine can check, and the
compiler zone is the assertion set: nothing interprets prose at test time.

## 2. Prediction inversion: unpredicted is a failure

A prediction declares the complete observable footprint of a scenario, and the generated test fails
in both directions:

- **Missing**: the spec predicted it and it did not happen.
- **Unpredicted**: it happened and the spec did not predict it.

If an implementation also writes an audit event the spec did not predict, the case fails:

```
SPEC-AUT-001 › "successful flow creation" › eventStore[1]: UNPREDICTED record FlowAuditLogged
```

Either the write is intended, and the spec gains a line, or it is a stray side effect caught before
it shipped. The language closes the gaps that would let an effect go unstated:

1. **Every observed service appears in every prediction.** A prediction with no `has` for a service
   is `INCOMPLETE_PREDICTION`; `has []` is the explicit "nothing happens here". A spec observes every
   configured service unless it declares a subset with `observes <service>, …` (ADR-0033).
2. **A rejection has zero effects everywhere**, on every configured service, observed or not.
3. **A query cannot write.** A non-empty `has` in a `type query` spec is the parse error
   `QUERY_SIDE_EFFECT`.

Two prediction forms observe a service. `has [ … ]` is the diff: exactly the records captured during
the scenario. `contains [ … ]` is the state: a subset check against what the adapter's `read()`
returns, where extra state is not a violation.

## 3. Closed reference spaces

Every name in the compiler zone resolves to a declaration, or the spec does not parse:

| Space | Declared in | Error |
| --- | --- | --- |
| Service keys (`database has …`) | `services` in `feat.config.json` | `UNKNOWN_SERVICE_KEY` |
| Command names (`when: CreateUser`) | `response.commands` | `UNKNOWN_COMMAND` |
| Actor names (`when (as admin):`) | `response.actors` (`anonymous` is reserved) | `UNKNOWN_ACTOR` |
| Schema names (`with UserRow`) | the spec's `contract:` block | `UNDECLARED_SCHEMA` |
| Variables (`${name}`) | the spec's `variables:` block | `UNKNOWN_VARIABLE` |

The error lists the valid names. A typo or a renamed schema fails at `feat parse`, not in a test run.
The full error table is on [@mmmnt/feat-core](@mmmnt-feat-core).

## 4. Contracts

`contract:` names the spec's interface by role (`input`, `response`, `event`, `record`, `error`,
`stream`). The schemas themselves live in the paired `<name>.contract.json` beside the spec. At
generate time the schema adapter ([@mmmnt/feat-schema-json](@mmmnt-feat-schema-json)) resolves them,
and the emitter inlines them into the generated test. A captured record or response must validate
against its predicted schema before its value block is checked.

Value blocks assert fields: literals, `@when.<path>` and `@deliver.<path>` references, `any uuid`,
`matching "<regex>"`, `absent`, `not …`, lists, a value captured on another service
(`@payments[0].id`), and `equals fixture "<path>"` for a whole golden document. A nested `{ … }`
block is exact: a key it does not declare is a violation (ADR-0039). The matchers are listed on
[@mmmnt/feat-runtime](@mmmnt-feat-runtime).

## 5. The agent contract

The spec is a contract between its author and its builder.

- **Lifecycle.** `status` is `draft`, `agreed`, `built` or `verified`. A builder builds only an
  `agreed` spec. `feat audit` and `feat lint` flag drafts.
- **Buildability.** `feat audit` checks B1 (a code-producing spec names its `handler at`), B2 (every
  predicted rejection has its `rejects <ID> when …` line, and every `rejects` line is predicted) and
  B3 (every spec declares `touches`).
- **Change boundaries.** `touches <glob>` declares the files a build may change.
  `feat audit --changed <base>` fails a change outside them (`OUTSIDE_TOUCHES`).
- **Ambiguity.** A builder that finds an instruction ambiguous stops and asks. It does not guess, and
  it does not edit the spec to match what it built.

## 6. Scenarios and the capture window

A scenario has an optional `given:`, one trigger and a `predict` block. Commands and queries are
triggered by `when:`; projections, policies and sagas by one or more `deliver <Event> { … } to
<service>` (or `to response`, ADR-0036). A trigger of the wrong kind is `TRIGGER_MISMATCH`.

Every case runs the same sequence: reset every service, deliver the scenario clock and random seed,
run the `given:` seeds and executes in written order, arm faults, open the capture window, fire the
trigger, wait for eventual services, close the window, then diff. Preconditions run before the
window, so they are input, not output; a delivered event is excluded from capture.

`given:` can also freeze time (`clock at "<ISO instant>"`), seed randomness (`random seed <n>`) and
inject faults (`fault <service> <Operation> <Fault> [once | times <n> | until reset]`, ADR-0023). A
fault is a precondition: the scenario predicts the system's reaction with the ordinary forms, and an
armed fault that was never consumed is a violation where the adapter can observe consumption.

Each service declares a consistency model in the config: `acid`, `strong` or `eventual`. An eventual
service needs a `convergenceTimeout`; the harness waits up to the largest one among the services the
prediction names, and ends early when the adapter can prove it has caught up. The default ordering of
`has` is ordered for `acid` and `strong`, unordered (a multiset) for `eventual`; `has ordered` and
`has unordered` override it.

## 7. Anchors

Scenario names are unique within a spec (`DUPLICATE_SCENARIO_NAME`) because they are failure
coordinates. Every violation starts with spec id, scenario and, for an outline, the row, then the
surface and the field:

```
SPEC-EX-001 › "greets by name" › response › message: expected string matching /Ada/, got "Hello, stranger"
```

A red test points into the spec, not into generated code.

## 8. Adapters

Feature observes the system under test only through adapters. An adapter is a module, an npm package
or a local path named in `feat.config.json`, that exports `createAdapter(config)`. Three roles:

- **Response adapter** (`response.adapter`): invokes the system. `handler` calls an exported function
  in-process, `http` sends routed requests, `playwright` runs a browser journey, `stdio-jsonrpc`
  talks to a spec host in any language, and `@mmmnt/feat-cdk` works against a CDK cloud assembly.
- **Service adapters** (`services.<key>.adapter`): capture what the system did on one surface: `fs`,
  `memory`, `model`, `dynamodb`, `kafka`, `kms`, `kurrent`, `neo4j`, `redis`, `stripe`,
  `stdio-jsonrpc`.
- **Schema adapter** (`schemas.adapter`): resolves contract schemas at generate time only.

The interface is described in [Architecture](Architecture#5-the-adapter-interface). Each adapter's
page lists what it captures and which faults it offers.

## 9. Tiers and bindings

One set of specs runs at more than one tier (ADR-0024). The base `feat.config.json` is usually the
spec tier: in-process handlers and in-memory services. An overlay config names it with `extends` and
rebinds what differs, typically real products with `eventual` consistency:

```json
{
  "extends": "./feat.config.json",
  "environment": "integration",
  "services": {
    "store": {
      "adapter": "@mmmnt/feat-adapter-kurrent",
      "consistency": "eventual",
      "convergenceTimeout": 5000,
      "options": { "connectionStringEnv": "FEAT_KURRENT_URL" }
    }
  }
}
```

The overlay replaces `environment`, `response`, `specs`, `report` and each `services.<key>` it names
whole, with no deep merge. It may not add a service key, or add or remove a command or actor name
(`TIER_SPACE_MISMATCH`), so a spec means the same thing at every tier. A binding is what a tier
attaches to a service key: an adapter, its consistency, its timeouts and its options. Bindings never
enter generated code; the evidence bundle records them per run.

Select a tier with `feat run --config feat.integration.config.json`. `specs.exclude` removes specs a
tier cannot run.

## 10. The BuiltSpec IR

The parser turns a spec into a BuiltSpec: a JSON document with no source locations, defined
language-neutrally by
[`schemas/builtspec.schema.json`](https://github.com/mmmnt/feature/blob/main/schemas/builtspec.schema.json)
and typed in [@mmmnt/feat-types](@mmmnt-feat-types). Everything downstream (derive, emit, lint,
audit, evidence) reads the IR, never the source text. `feat parse <file>` prints it, and
[Pipeline](Pipeline) follows it through each stage.

The [`corpus/`](https://github.com/mmmnt/feature/blob/main/corpus/README.md) pairs each exemplar
`.feat` with its expected `.ir.json` ([Sample Files](Sample-Files#the-corpus) lists them), and the
parser is tested against every pair. A language change
lands in four layers at once: the grammar reference, a corpus exemplar, the parser and IR, and the
whole corpus re-validated.

## 11. Generated suites are committed artifacts

`feat generate` compiles each spec into a Vitest file beside it (`greet.feat` → `greet.test.ts` by
`specs.outputPattern`). The same spec, contract and closed spaces give the same bytes at every tier.
The file is self-contained: schemas, golden fixtures and fixture seeds are inlined, and its cases are
data handed to the runtime harness.

Generated files are committed. `feat verify` regenerates in memory and byte-compares, so CI fails
when specs and tests drift; reviewers see exactly what will be asserted. Never edit one: change the
spec and regenerate. How they run is on [Testing Mechanics](Testing-Mechanics).
