# Feature

Feature is the `.feat` execution specification language and its toolchain. A `.feat` file says
what a feature does and predicts every observable effect; `feat` compiles it deterministically into
a complete test suite, and any effect the spec did not predict fails the run.

Start with the [README](https://github.com/mmmnt/feature#readme): install, the quick start, every
`feat` command and the package table. This wiki goes deeper.

## Guides

- [Core Concepts](Core-Concepts): specs, prediction inversion, contracts, tiers and adapters.
- [Architecture](Architecture): the packages, their dependency law and the compile pipeline.
- [Testing Mechanics](Testing-Mechanics): how generated suites run, evidence, the local gate and CI.

## Reference

- [Grammar Reference](Grammar-Reference): the `.feat` v1 language, the source of truth.
- [Evidence Bundle](Evidence-Bundle): what `feat report --evidence` writes.
- [ADR Index](ADR-Index): the design decisions behind the language and toolchain.

## Packages

Every package has a page, generated from its README: the toolchain (`@mmmnt/feature` and
`@mmmnt/feat-*`), the adapters, the [VS Code Extension](VS-Code-Extension) and the
[PR Report Action](PR-Report-Action). See the sidebar.

## About these pages

Pages that start with "This page is generated from …" are mirrored from the repository on every
push to `main`; edit the file they name, not the page. Home, the sidebar and the three guides are
written here.

Every package is BSD-3-Clause and released together at one version. Feature follows
[Moment](https://moment.mmmnt.ai), where domain models and their flows are designed and validated.
