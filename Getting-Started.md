# Getting Started

This page takes the starter project `feat init` writes from a draft spec to a passing suite and a CI pipeline. Every command shown was run with the 0.17.0 CLI, and the output is what it printed; long output is trimmed and absolute paths are shortened.

## Requirements

- Node.js 22 or newer
- Vitest 3.2 or newer in the project. `vitest` is a peer dependency of `@mmmnt/feature` (`>=3.2.0`), and `feat run` uses the project's own install. It never fetches one: without it, the run stops with `VITEST_NOT_INSTALLED` (exit 2).
- An ES module project (`"type": "module"` in `package.json`) when the handler is a `.ts` or `.js` file that uses `export`. The handler adapter loads it with `import()`, so it must be something the running Node can import. Node 22.18 and later strip TypeScript types by default.

## Install

```bash
npm install --save-dev @mmmnt/feature
npx feat init
# created feat.config.json
# created specs/greet.feat
# created specs/greet.contract.json
#
# installing with npm: @mmmnt/feat-runtime, @mmmnt/feat-adapter-handler, @mmmnt/feat-adapter-fs, @mmmnt/feat-schema-json, vitest
# ...
# Next steps:
#   1. feat parse specs/greet.feat      # validate the spec
#   2. Change `status draft` to `status agreed` once the spec says what you mean
#   3. feat generate                    # compile specs into test files
#   4. Implement src/greet.ts, then: feat run
#
# The handler contract: export an async function that returns { status, body }.
```

`feat init` creates a `package.json` if there is none, and installs what is missing of the five starter dependencies with the package manager it detects (pnpm, yarn or npm, from the lockfile). `--no-install` prints the install command instead. It writes nothing if any of the three files exists:

```bash
npx feat init
# ERROR [ALREADY_INITIALIZED] feat.config.json already exists.
# (exit 2)
```

The examples below write `npx feat`; with a global install (`npm install -g @mmmnt/feature`), write `feat`.

## What `feat init` wrote

`feat.config.json` routes the command `Greet` to the export `greet` of `src/greet.ts` through the handler adapter, and declares one service, `filesystem`, which captures files written under `src`:

```json
{
  "featVersion": "1.0",
  "environment": "spec",
  "schemas": { "adapter": "@mmmnt/feat-schema-json" },
  "response": {
    "adapter": "@mmmnt/feat-adapter-handler",
    "commands": {
      "Greet": { "module": "src/greet.ts", "export": "greet" }
    }
  },
  "services": {
    "filesystem": {
      "adapter": "@mmmnt/feat-adapter-fs",
      "consistency": "acid",
      "options": { "scope": "src" }
    }
  },
  "specs": {
    "dir": "specs",
    "pattern": "**/*.feat",
    "contractPattern": "**/*.contract.json",
    "outputPattern": "{name}.test.ts"
  },
  "report": { "format": ["console", "junit"], "junitOutput": "reports/feat-junit.xml" }
}
```

`specs/greet.feat` is the spec:

```feat
feat 1.0

spec SPEC-EX-001 "Greet"
context Example
aggregate Greeting
type command
status draft

construct:
  handler at src/greet.ts
  touches src/**

enforce:
  return a greeting containing the given name
  rejects EMPTY_NAME when the name is blank

contract:
  input GreetInput
  response GreetResponse
  error GreetError

scenario "greets by name":
  when: Greet { name: "Ada" }
  predict success:
    response OK GreetResponse { message: matching "Ada" }
    filesystem has []

scenario "rejects a blank name":
  when: Greet { name: "" }
  predict rejection EMPTY_NAME:
    response ERR GreetError { code: "EMPTY_NAME" }
    filesystem has []
```

- `construct:` and `enforce:` are instructions for the builder. `handler at`, `touches` and `rejects … when` are typed; any other line is kept as a directive.
- `contract:` names the schemas by role. They are in `specs/greet.contract.json`: `GreetInput` (a required string `name`, no other property), `GreetResponse` (a required string `message`) and `GreetError` (required `code` and `message`).
- Each scenario has a trigger (`when:`) and a prediction. `filesystem has []` says the handler writes no file; leaving the line out would be a parse error, because every observed service appears in every prediction.

[[Core Concepts|Core-Concepts]] explains each part.

## Parse

```bash
npx feat parse specs/greet.feat
# {
#   "featVersion": "1.0",
#   "identity": {
#     "id": "SPEC-EX-001",
#     "name": "Greet",
#     "context": "Example",
#     "aggregate": "Greeting",
#     "type": "command",
#     "status": "draft"
#   },
#   ...
```

`feat parse` validates one spec against the config's declared names and prints its IR, the BuiltSpec. A syntax error or an unknown name (a service, command, actor or schema) prints a code, the file and line, and a hint, and exits 1.

## From draft to agreed

A spec starts as `status draft`. Edit it until it says what you mean, then change the header line to `status agreed`. A builder builds only an agreed spec, and `feat audit` and `feat lint` flag drafts. The lifecycle continues with `built` and `verified`.

## Generate

```bash
npx feat generate
# generated specs/greet.test.ts  (from specs/greet.feat)
# 1 test file(s) generated.
```

`specs/greet.test.ts` is a standard Vitest file. It starts with a header that carries no timestamp:

```ts
// AUTO-GENERATED by feat emit — do not edit manually
// Source: specs/greet.feat (SPEC-EX-001)
// Language: feat 1.0 · Emitter: @mmmnt/feat-emit-ts@0.17.0
// Inputs-hash: sha256:775896150d840ef5ab9799e45e20df3c8e0700a69274bda0691092fe6ed53423
```

Commit it. Never edit it: change the spec and generate again. [[Sample Files|Sample-Files#the-generated-suite]] shows the rest of the file.

## Implement the handler

The handler adapter calls the routed export as `(payload, actor, ctx) => Promise<{ status, body }>`:

| Argument | Value |
| --- | --- |
| `payload` | The trigger's payload, as written in the spec |
| `actor` | The `response.actors` entry for the trigger's actor, `null` for `as anonymous`, the `default` actor when there is no `as` |
| `ctx` | `{ clock, namespace }`: the scenario clock (`now()`, `iso()`, `frozen`) and the spec file's namespace |

The return value is the response. `status` is compared exactly with the spec's `response` line, so a number (`201`) or a name (`"OK"`); `body` is validated against the predicted schema, then its value block is checked. Write `src/greet.ts`:

```ts
export async function greet(payload: { name: string }) {
  if (payload.name.trim() === "") {
    return { status: "ERR", body: { code: "EMPTY_NAME", message: "A name is required." } };
  }
  return { status: "OK", body: { message: `Hello, ${payload.name}` } };
}
```

and set `"type": "module"` in `package.json` (`npm pkg set type=module`).

## Run

```bash
npx feat run
#  RUN  v5.1.2 <dir>
#
#  ✓ specs/greet.test.ts (2 tests) 117ms
#
#  Test Files  1 passed (1)
#       Tests  2 passed (2)
#
# JUNIT report written to <dir>/reports/feat-junit.xml
# junit: reports/feat-junit.xml

npx feat report
# ✓ specs/greet.test.ts — 2 test(s), 0 failure(s), 0 error(s)
#
# 2 test(s): 2 passed, 0 failed, 0 errored.
```

A handler that ignores the name fails the first case, and the failure points into the spec:

```
Error: Prediction violated:
  SPEC-EX-001 › "greets by name" › response › message: expected string matching /Ada/, got "Hello, stranger"
```

So would a handler that wrote a file under `src`: the spec predicts `filesystem has []`, and an unpredicted record is a failure. Before `src/greet.ts` exists, the suite stops in its `beforeAll` with `Configuration error (exit 2): [ROUTE_UNLOADABLE] Route 'Greet' (module 'src/greet.ts', export 'greet') cannot be imported`.

`feat run --spec SPEC-EX-001` runs one spec. A generated file also runs under plain `npx vitest run specs/greet.test.ts`; [[Testing Mechanics|Testing-Mechanics#plain-vitest]] has the differences.

## Verify

```bash
npx feat verify
# verify: 1 generated file(s) match their specs.
```

`feat verify` regenerates every suite in memory and compares it, byte for byte, with the committed file. Edit the spec without generating again, and it fails:

```bash
npx feat verify
# ERROR [VERIFY_FAILED] Committed tests do not match current specs:
#   specs/greet.test.ts (differs)
#   Run "feat generate" and commit the updated files.
# (exit 1)
```

## Audit and lint

```bash
npx feat audit
# ✓ specs/greet.feat (SPEC-EX-001, status agreed)
#
# audit: 1 spec(s), 0 with errors, 0 warning(s).

npx feat lint
# ✓ specs/greet.feat
#
# lint: 1 spec(s), 0 error(s), 0 warning(s).
```

`feat audit` is the buildability gate: a code-producing spec names its `handler at`, every spec declares `touches`, and every predicted rejection has its `rejects` line and the reverse. `feat fmt --check` exits 1 when a file would change. `feat watch --run` regenerates on a spec or contract change and reruns the affected suites.

## CI

```bash
npx feat verify          # the committed tests are what the specs compile to
npx feat audit           # every spec is buildable
npx feat run --coverage  # the predictions hold against the real system
npx feat report --junit  # the JUnit path for your CI's test report
```

On pull requests, `npx feat audit --changed origin/main` fails a change outside the specs' `touches` globs; it needs the full git history. Exit codes: `0` success, `1` a validation failure, `2` a configuration error. [[Testing Mechanics|Testing-Mechanics#6-a-ci-pipeline-for-a-project]] adds the integration tier, sharding and the evidence bundle.

## Next steps

- [[Grammar Reference|Grammar-Reference]]: every construct of the language
- [[Sample Files|Sample-Files]]: the corpus exemplars, one per language feature
- [[@mmmnt/feature|@mmmnt-feature]]: every command, option and configuration key
- [[Package Reference|Package-Reference]]: the adapters for HTTP, browsers, databases, brokers and other products
- [[VS Code Extension|VS-Code-Extension]]: highlighting and live, spec-anchored test feedback
