---
name: rust-style-guide
description: Apply this Rust style guide when writing, reviewing, refactoring, or configuring Rust code for this project. Covers Rust 2024/MSRV, library vs application conventions, public API design, errors, panics, ownership and cloning, async/Tokio/concurrency, tracing, rustfmt/Clippy, testing with nextest, and unsafe/macro policy. Also use when setting up new Rust projects, investigating Rust performance, verifying library releases, or reviewing Rust code changes.
---

# Rust Style Guide

Use this skill to apply the project's Rust style conventions while writing, reviewing, refactoring, or configuring Rust code.

## Supporting Files

- [guidelines.md](guidelines.md) - index of Rust style policy pages. Load this for ordinary Rust work, then load only the guideline pages relevant to the task.
- [workflows/new-rust-project.md](workflows/new-rust-project.md) - workflow for creating or configuring a new Rust crate, workspace, CLI, library, service, or application.
- [workflows/reusable-library-release.md](workflows/reusable-library-release.md) - workflow for verifying reusable library releases, feature combinations, dependency checks, and out-of-box builds.
- [workflows/performance-investigation.md](workflows/performance-investigation.md) - workflow for measuring, profiling, and changing performance-sensitive Rust code.
- [workflows/code-review-refactor.md](workflows/code-review-refactor.md) - workflow for reviewing, refactoring, or changing existing Rust code.

## Routing Examples

| Task | Load |
| --- | --- |
| Create a new Rust project | [workflows/new-rust-project.md](workflows/new-rust-project.md), [guidelines.md](guidelines.md) |
| Verify a reusable library release | [workflows/reusable-library-release.md](workflows/reusable-library-release.md), [guidelines.md](guidelines.md) |
| Investigate performance | [workflows/performance-investigation.md](workflows/performance-investigation.md), [guidelines.md](guidelines.md) |
| Review or refactor code | [workflows/code-review-refactor.md](workflows/code-review-refactor.md), [guidelines.md](guidelines.md) |
| Define a public library error type | [library/application errors](guidelines/library-errors-vs-application-errors.md), [error taxonomy](guidelines/error-taxonomy-and-layer-boundaries.md), [public API evolution](guidelines/public-api-evolution.md) |
| Handle top-level application errors | [library/application errors](guidelines/library-errors-vs-application-errors.md), [error propagation](guidelines/error-propagation-context-and-messages.md), [panics](guidelines/panics-unwrap-expect-and-assertions.md) |
| Choose enum, generic, or trait object | [enum/trait selection](guidelines/enums-vs-traits-vs-generics-vs-trait-objects.md), [trait design](guidelines/trait-design.md) |
| Add a domain ID or validated value | [newtypes](guidelines/newtype-pattern-and-semantic-wrappers.md), [constructors](guidelines/constructors-and-builders.md), [validation](guidelines/validation-and-invariants.md) |
| Write async service code | [async runtime](guidelines/async-runtime-and-when-to-use-async.md), [task lifecycle](guidelines/async-api-design-and-task-lifecycle.md), [shutdown](guidelines/cancellation-shutdown-and-blocking-work.md), [logging](guidelines/logging-and-observability.md) |
| Add instrumentation | [logging and observability](guidelines/logging-and-observability.md) |
| Configure formatting, lints, or tests | [rustfmt](guidelines/rustfmt-and-formatting.md), [Clippy](guidelines/rustc-and-clippy-lints.md), [CI](guidelines/property-tests-snapshots-benchmarks-and-ci.md) |
| Review unsafe code or macros | [unsafe code and macros](guidelines/unsafe-code-and-macros.md), [public API evolution](guidelines/public-api-evolution.md) |

## Core Behavior

- Load only the pages the task needs; guideline pages are the policy, workflow pages are the procedures.
- Prefer concrete Rust guidance over language tutorials.
- Keep library/application differences explicit.
- Use the project's OO-leaning Rust default without forcing inheritance-shaped designs.
- Prefer strong, compiler-backed types over primitive-heavy APIs.
- Apply the loaded rules directly. Ask one focused question only when required project context is missing.
