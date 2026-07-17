# Getting Started

## Install

```sh
npm install --save-dev @mmmnt/feature @mmmnt/feat-runtime \
  @mmmnt/feat-adapter-handler @mmmnt/feat-adapter-fs @mmmnt/feat-schema-json
```

- `@mmmnt/feature` provides the `feat` CLI.
- `@mmmnt/feat-runtime` is the library your generated tests import.
- Adapters connect specs to your code and infrastructure — install the ones your
  `feat.config.json` names. (`vitest` is the test runner; install it if you don't have it.)

## Initialize

```sh
npx feat init
```

This creates three files:

```
feat.config.json            # how specs connect to your project
specs/greet.feat            # a first spec
specs/greet.contract.json   # its schemas (plain JSON Schema)
```

## The loop

```sh
npx feat parse specs/greet.feat    # 1. validate the spec
npx feat generate                  # 2. compile specs → test files
npx feat run                       # 3. execute them (red until you implement)
```

The scaffolded spec routes the `Greet` command to `src/greet.ts` — a plain async function that
returns `{ status, body }`:

```ts
// src/greet.ts
export async function greet(input: { name: string }) {
  if (!input.name.trim())
    return { status: "ERR", body: { code: "EMPTY_NAME", message: "Name is required." } };
  return { status: "OK", body: { message: `Hello, ${input.name}!` } };
}
```

Implement it, run `npx feat run` again, and the generated suite goes green. That's the whole
workflow: **spec → generate → implement → run**, with `feat verify` keeping the generated tests
locked to the specs in CI.

## Wire it into CI

```sh
npx feat verify           # committed tests match the specs (byte-for-byte)
npx feat run --coverage   # predictions hold; coverage via the runner's provider
npx feat report --junit   # JUnit XML path for your CI's test ingestion
```

## Next

- [Integrating with an existing project](Testing-Mechanics#integrating-with-an-existing-project)
- [Testing Mechanics](Testing-Mechanics) — where everything lives and what runs what
- [Language Guide](Language-Guide) — everything a spec can express
