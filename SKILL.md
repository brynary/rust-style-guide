---
name: rust-style-guide
description: Apply this Rust style guide when writing, reviewing, refactoring, or configuring Rust code for this project. Covers Rust 2024/MSRV, workspace architecture, library vs application conventions, public API design, errors, panics, ownership and cloning, async/Tokio/concurrency, tracing, rustfmt/Clippy, testing with nextest, and unsafe/macro policy. Also use when setting up new Rust projects, investigating performance, verifying library releases, or reviewing Rust changes.
---

# Rust Style Guide

Apply the loaded policy pages directly.

## Routing

### Workflows

| Task | Load |
| --- | --- |
| Create or configure a Rust project | [new project workflow](workflows/new-rust-project.md) |
| Verify a reusable library release | [library release workflow](workflows/reusable-library-release.md) |
| Investigate performance | [performance workflow](workflows/performance-investigation.md) |
| Review or refactor Rust code | [review workflow](workflows/code-review-refactor.md) |

### Policy Fast Paths

| Task | Load |
| --- | --- |
| Define a public library error | [library/application errors](guidelines/library-errors-vs-application-errors.md), [error taxonomy](guidelines/error-taxonomy-and-layer-boundaries.md), [public API evolution](guidelines/public-api-evolution.md) |
| Handle top-level application errors | [library/application errors](guidelines/library-errors-vs-application-errors.md), [error propagation](guidelines/error-propagation-context-and-messages.md), [panics](guidelines/panics-unwrap-expect-and-assertions.md) |
| Choose enum, generic, or trait object | [enum/trait selection](guidelines/enums-vs-traits-vs-generics-vs-trait-objects.md), [trait design](guidelines/trait-design.md) |
| Add a domain ID or validated value | [newtypes](guidelines/newtype-pattern-and-semantic-wrappers.md), [constructors](guidelines/constructors-and-builders.md), [validation](guidelines/validation-and-invariants.md) |
| Write async service code | [async runtime](guidelines/async-runtime-and-when-to-use-async.md), [task lifecycle](guidelines/async-api-design-and-task-lifecycle.md), [shutdown](guidelines/cancellation-shutdown-and-blocking-work.md), [logging](guidelines/logging-and-observability.md) |
| Add instrumentation | [logging and observability](guidelines/logging-and-observability.md) |
| Configure formatting, lints, or tests | [rustfmt](guidelines/rustfmt-and-formatting.md), [Clippy](guidelines/rustc-and-clippy-lints.md), [CI](guidelines/property-tests-snapshots-benchmarks-and-ci.md) |
| Review unsafe code or macros | [unsafe code and macros](guidelines/unsafe-code-and-macros.md), [public API evolution](guidelines/public-api-evolution.md) |
| Other Rust policy work | [guideline index](guidelines.md) |

## Core Behavior

- Workflows own multi-step procedures and route to their policy pages.
- Fast paths load only the directly linked owner pages.
- Use the guideline index only when no workflow or fast path matches.
- Select conditional pages using task descriptions in this router, the guideline index, or workflow routing.
- After loading a conditional page, apply it only when its `Activation` section matches.
- Prefer concrete Rust guidance over language tutorials.
- Ask one focused question only when required project context is missing.
