# Sample Files

Two sets of `.feat` files, with what the 0.17.1 CLI makes of them:

- **The starter project**: the spec, contract and config `feat init` writes. One command, two scenarios.
- **The corpus**: the exemplars in [`corpus/`](https://github.com/mmmnt/feature/tree/main/corpus), each a part of the language shown by example.

## The starter project

The spec and config are on [[Getting Started|Getting-Started#what-feat-init-wrote]].

```bash
npx feat init
npx feat generate
# generated specs/greet.test.ts  (from specs/greet.feat)
# 1 test file(s) generated.
```

### The generated suite

`specs/greet.test.ts` is 140 lines. After the header, the file holds the resolved schemas and the cases as data, then one loop that hands each case to the runtime harness. Its cases, as `feat generate` wrote them:

```ts
const CASES: HarnessCase[] = [
  {
    "anchor": "SPEC-EX-001 › \"greets by name\"",
    "name": "greets by name",
    "specType": "command",
    "prediction": {
      "type": "success",
      "services": { "filesystem": { "records": [] } },
      "response": {
        "status": "OK",
        "schemaName": "GreetResponse",
        "valueBlock": { "message": { "matcher": "regex", "pattern": "Ada" } }
      }
    },
    "when": { "command": "Greet", "payload": { "name": "Ada" } }
  },
  {
    "anchor": "SPEC-EX-001 › \"rejects a blank name\"",
    "name": "rejects a blank name",
    "specType": "command",
    "prediction": {
      "type": "rejection",
      "services": { "filesystem": { "records": [] } },
      "rejectionId": "EMPTY_NAME",
      "response": {
        "status": "ERR",
        "schemaName": "GreetError",
        "valueBlock": { "code": { "matcher": "literal", "value": "EMPTY_NAME" } }
      }
    },
    "when": { "command": "Greet", "payload": { "name": "" } }
  }
];
```

(The file itself puts each key on its own line.) `filesystem has []` became `"records": []`, and `matching "Ada"` a `regex` matcher. The file reads no schema and no fixture at run time, and carries no timeouts: `feat run` computes them from the active config. [[Architecture|Architecture#anatomy-of-a-generated-file]] shows the rest of the file.

### In JUnit

Each case is a `<testcase>` named `SPEC-ID: Spec name > scenario name`, here `SPEC-EX-001: Greet > greets by name`. A failed prediction is its `<failure>` message, anchored in the spec:

```
Prediction violated:
  SPEC-EX-001 › "greets by name" › response › message: expected string matching /Ada/, got "Hello, stranger"
```

## The corpus

Each exemplar directory holds a `.feat`, its `.contract.json`, its expected IR (`.ir.json`) and its `feat.config.json`; some add a `fixtures/` directory. `@mmmnt/feat-core` is tested against every pair of spec and IR, and `pnpm corpus:validate` checks the IR, contracts and configs against [`schemas/`](https://github.com/mmmnt/feature/tree/main/schemas). The [corpus README](https://github.com/mmmnt/feature/blob/main/corpus/README.md) lists what each one exercises in full.

| Exemplar | Spec | What it shows |
| --- | --- | --- |
| [`create-flow`](https://github.com/mmmnt/feature/tree/main/corpus/create-flow) | SPEC-AUT-001 | The full shape: both zones, every construct keyword, freeform directives, an `execute` precondition, success and rejection, value blocks, eventual services |
| [`create-user`](https://github.com/mmmnt/feature/tree/main/corpus/create-user) | SPEC-USR-001 | CRUD with no event sourcing: one acid service and no convergence timeouts; the language carries no infrastructure vocabulary |
| [`tenant-at-limit`](https://github.com/mmmnt/feature/tree/main/corpus/tenant-at-limit) | SPEC-AUT-002 | Seeds: an inline record seeds the tenant and a JSON fixture its five `FlowCreated` events, so the next `CreateFlow` is rejected at the limit |
| [`publish-order`](https://github.com/mmmnt/feature/tree/main/corpus/publish-order) | SPEC-ORD-001 | Ordering: multi-record predictions, ordered by default on an acid outbox and unordered on an eventual broker, each overridden once; `predict error <CODE>` |
| [`emit-test-file`](https://github.com/mmmnt/feature/tree/main/corpus/emit-test-file) | SPEC-FEAT-001 | The pattern Feature's own specs use: the handler response adapter, a filesystem service, string statuses (`OK`/`ERR`), an `infrastructure` spec |
| [`flow-view`](https://github.com/mmmnt/feature/tree/main/corpus/flow-view) | SPEC-AUT-003 | A projection: the `deliver` trigger, `contains` state assertions, `@deliver` references, delivered events excluded from capture |
| [`get-flow`](https://github.com/mmmnt/feature/tree/main/corpus/get-flow) | SPEC-AUT-004 | A query: no service prediction is writable, so side-effect freedom is enforced by the grammar |
| [`suspend-user`](https://github.com/mmmnt/feature/tree/main/corpus/suspend-user) | SPEC-USR-002 | Actors (`when (as <actor>)`, `anonymous`), a frozen clock, a scenario outline with an examples table, a `needs` dependency on another spec |
| [`ship-order`](https://github.com/mmmnt/feature/tree/main/corpus/ship-order) | SPEC-ORD-002 | A saga: an ordered sequence of delivered events, `@deliver[i]` references, no response surface |
| [`capture-charge`](https://github.com/mmmnt/feature/tree/main/corpus/capture-charge) | SPEC-PAY-001 | Dotted record types (`charge.succeeded`), and a cross-surface reference: the local receipt must record the id the payment instrument assigned (`@payments[0].id`) |
| [`waitlist-variables`](https://github.com/mmmnt/feature/tree/main/corpus/waitlist-variables) | SPEC-WL-001 | Spec variables: the `variables:` block, sources such as `now()` resolved once per case, `${ref}` interpolation |
| [`userinfo-profile`](https://github.com/mmmnt/feature/tree/main/corpus/userinfo-profile) | SPEC-IDP-001 | Quoted payload keys, for colon-namespaced identity-provider claims such as `cognito:username` |
| [`rejection-camelcase`](https://github.com/mmmnt/feature/tree/main/corpus/rejection-camelcase) | SPEC-REJ-001 | UpperCamel rejection ids (`NotOperator`) beside an UPPER_SNAKE one, kept verbatim and compared exactly |
| [`seed-fixture`](https://github.com/mmmnt/feature/tree/main/corpus/seed-fixture) | SPEC-SHF-001 | The seed fixture form `seed <service> from "<path>"`, its records checked against the contract at generate time and inlined in file order |
| [`given-fault`](https://github.com/mmmnt/feature/tree/main/corpus/given-fault) | SPEC-ORD-003 | Logical faults as preconditions: `fault <service> <Operation> <Fault>` once, `times n` and `until reset`; an armed fault never consumed fails the case |
| [`given-order`](https://github.com/mmmnt/feature/tree/main/corpus/given-order) | SPEC-WSP-001 | A given's `seed` and `execute` lines run in written order, recorded as `given.order` |
| [`not-matcher`](https://github.com/mmmnt/feature/tree/main/corpus/not-matcher) | SPEC-CYC-001 | The negation matcher `not <matcher>` over a literal, `@when`, a capture reference, `any <type>` and `matching` |
| [`given-ref`](https://github.com/mmmnt/feature/tree/main/corpus/given-ref) | SPEC-INV-001 | The given's response as a matcher (`@given.response.<path>`, `@given[0].response.<path>`) and `random seed 42` |
| [`f32-digest`](https://github.com/mmmnt/feature/tree/main/corpus/f32-digest) | SPEC-EMB-001 | The f32 digest matcher `f32 <dims> sha256 "<hex>"`: a vector predicted by its length and the hash of its bytes |
| [`spec-observes`](https://github.com/mmmnt/feature/tree/main/corpus/spec-observes) | SPEC-PAU-001 | `observes log, cache`: a spec observes two of three configured services, and every prediction names exactly those two |
| [`list-matcher`](https://github.com/mmmnt/feature/tree/main/corpus/list-matcher) | SPEC-ARC-001 | Matchers inside a list: the list stays exact in length and order, and only the matcher's own field is loosened |

To print the IR the parser produces for one exemplar, from a clone of the repository:

```bash
node packages/feature/bin/run.js parse corpus/create-user/create-user.feat -c corpus/create-user/feat.config.json
```

## TicketWave

[TicketWave](https://github.com/mmmnt/mmmnt/blob/main/examples/ticketwave/spec/ticketwave.moment) is the example ticketing platform modelled in Moment. [The Feature site](https://feature.mmmnt.ai/#ticketwave) takes its `RequestHold` command from the proven model to a `.feat` spec and the suite it compiles into. Moment's [Sample Files](https://github.com/mmmnt/mmmnt/wiki/Sample-Files#one-flow-n5-seat-request) page shows the flow `RequestHold` starts.
