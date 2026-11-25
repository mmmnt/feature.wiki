# Pipeline

This page follows a spec through each stage, from `.feat` text to a passing suite, with the functions each stage uses. [[Architecture]] has the packages behind the stages, the runtime harness and the adapter interface.

```
.feat + .contract.json + feat.config.json
  -> 1. parse     @mmmnt/feat-core      parse, parseSource         text -> BuiltSpec IR
  -> 2. resolve   @mmmnt/feature        prepareAll                 config, schemas, fixtures, seeds
  -> 3. derive    @mmmnt/feat-derive    derive                     IR + config -> TestTopology
  -> 4. emit      @mmmnt/feat-emit-ts   emit                       TestTopology -> one Vitest file
  -> 5. run       @mmmnt/feat-runner    runTestsAsync              the project's Vitest
                  @mmmnt/feat-runtime   createHarness, runCase     adapters -> the system under test
```

`feat generate` runs stages 1 to 4 and writes the files. `feat verify` runs the same stages in memory and compares. `feat run` runs stages 1 to 4 in memory, only to learn each file's path and the faults it arms, then runs the committed files.

## The IR

The parser turns a spec into a **BuiltSpec**: a JSON document with no source locations. It is defined language-neutrally by [`schemas/builtspec.schema.json`](https://github.com/mmmnt/feature/blob/main/schemas/builtspec.schema.json) and typed in [[@mmmnt/feat-types|@mmmnt-feat-types]]. `feat parse <file>` prints it.

Every later stage reads the IR, never the `.feat` text: derive, emit, lint, audit and the evidence bundle. The [corpus](https://github.com/mmmnt/feature/blob/main/corpus/README.md) pairs each exemplar with its expected `.ir.json`, so the IR is pinned by example as well as by schema.

## Stage 1: parse

`parse({ spec, config })` reads a spec and its config; `parseSource(source, contextFromConfig(config))` parses text against a config already loaded. Both return `{ status: "OK", body: <BuiltSpec> }` or `{ status: "ERR", body: { code, message, line?, hint? } }`.

The parser is hand-written recursive descent. The agent zone (`construct:`, `enforce:`) cannot fail: a line that matches a keyword becomes a typed node, any other is kept verbatim. The compiler zone is strict, and every name in it must resolve to a declaration: service keys, commands and actors from the config, schemas from `contract:`, variables from `variables:`. A miss is a coded error such as `UNKNOWN_SERVICE_KEY` that lists the valid names. Rules that depend on the spec type are parse errors too: `QUERY_SIDE_EFFECT` for a query that predicts a write, `TRIGGER_MISMATCH` for a `when:` on a projection, `INCOMPLETE_PREDICTION` for a prediction that leaves out an observed service.

The config is loaded with the runtime's `loadConfig`, so an overlay config resolves exactly as it does at run time.

## Stage 2: resolve

All I/O happens here, in the CLI's `prepareAll` and, for goldens, `generateAll`:

1. Load the config, with an overlay merged onto its base (`extends`), and validate it.
2. Discover specs: `specs.pattern` under `specs.dir`, skipping `node_modules`, `dist`, `.turbo`, `.git`, `coverage`, `reports` and `fixtures` directories and anything in `specs.exclude`.
3. Load the schema adapter (`schemas.adapter`) and resolve each spec's paired `<name>.contract.json` through it.
4. Parse each spec (stage 1) and derive its topology (stage 3).
5. Check seeds: every fixture named by `seed <service> from "<path>"` is read, and every record whose `schemaName` is set must be declared in `contract:` and valid against it. A violation stops the run, and nothing is written.
6. Read the golden fixtures that `equals fixture "<path>"` names.

## Stage 3: derive

`derive(spec, config)` turns the IR into a `TestTopology`: `{ specId, specName, cases, serviceKeys, observes? }`. It is pure: no filesystem, no clock, no randomness, no environment. It:

- makes one case per scenario, and one per row of a scenario outline, with the placeholders substituted
- gives each case its anchor, `SPEC-ID › "scenario"` plus the row for an outline
- adds the `has []` a query implies on every service, and the zero effects of a rejection on every configured service, observed or not
- carries the spec type, the given, the trigger, the variables and the resolved prediction onto each case

## Stage 4: emit

`emit(inputs)` turns the topology, the resolved schemas and the goldens into the text of one Vitest file. It is pure too. The file imports only `vitest`, two Node built-ins and `@mmmnt/feat-runtime`; schemas, goldens and seed fixtures are inlined, and the cases are data. [[Architecture|Architecture#anatomy-of-a-generated-file]] shows the file.

`timingEnvelope(cases, config)`, from the same package, computes the test and hook timeouts for the active config. Timeouts are never written into the file, because the file is the same at every tier.

## Determinism and the Inputs-hash

The same spec, contract and declared names give the same bytes. The header carries no timestamp:

```ts
// AUTO-GENERATED by feat emit — do not edit manually
// Source: specs/greet.feat (SPEC-EX-001)
// Language: feat 1.0 · Emitter: @mmmnt/feat-emit-ts@0.2.1
// Inputs-hash: sha256:775896150d840ef5ab9799e45e20df3c8e0700a69274bda0691092fe6ed53423
```

The `Inputs-hash` is the SHA-256 of the spec text, the contract text and a slice of the config: `featVersion` and the sorted names of the commands, the actors (without `default`) and the services. Adapters, consistency, timeouts and options are not in the slice, so rebinding a service at another tier changes no generated file. The emitter's version is in the header, not in the hash: upgrading the emitter changes the bytes, and `feat verify` asks for a regenerate.

This is what makes the generated files safe to commit. `feat verify` regenerates every file in memory and compares it byte for byte with the one on disk; a missing or different file is `VERIFY_FAILED`.

## Stage 5: run

`feat run` resolves the environment (`environment` in the config, else `FEAT_ENVIRONMENT`, else `ENVIRONMENT`), checks that no two files derive one namespace, computes the timeouts with `timingEnvelope`, and hands the files to `runTestsAsync` from [[@mmmnt/feat-runner|@mmmnt-feat-runner]]. The runner runs the project's own Vitest with `FEAT_CONFIG` set to the active config; files that arm an exclusive fault run afterwards, alone.

Inside each file, `createHarness` loads the config and creates every adapter once, and `runCase` runs each case: reset the services, set the clock and seed, run the given, arm faults, open the capture window, fire the trigger, wait for eventual services, close the window, and diff the response and every service against the prediction. [[Architecture|Architecture#3-the-runtime-harness]] has the order in full, and [[Testing Mechanics|Testing-Mechanics]] what a run leaves behind.

## Further reading

- [[Architecture]]: the packages, the dependency law and the adapter interface
- [[Core Concepts|Core-Concepts]]: what each part of a spec means
- [[Grammar Reference|Grammar-Reference]]: the language the parser accepts
