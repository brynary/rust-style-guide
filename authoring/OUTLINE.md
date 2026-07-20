# Rust Style Guide Skill Outline

This skill contains 39 focused policy pages plus task workflows. It gives agents project defaults, exceptions, and small examples rather than teaching Rust.

Use [DECISIONS.md](DECISIONS.md) for policy authority, [DRAFTING.md](DRAFTING.md) for page rules, and [TEMPLATE.md](TEMPLATE.md) for page structure.

## Guideline Map

### Foundations

1. **House Style and Rust Philosophy** - OO-leaning code shape and composition (D1, D8).
2. **Library vs Application Conventions** - context classification and policy routing (D2).
3. **Rust Edition and MSRV** - edition, compiler floor, and stable/nightly posture (D3, D29).

### Tooling and Project Shape

4. **rustfmt and Formatting** - formatter configuration and pin (D26).
5. **rustc and Clippy Lints** - lint baseline and justified exceptions (D20, D21).
6. **Cargo, Workspaces, Features, and Dependencies** - workspace shape, dependencies, features, and serialized contracts (D27-D29).
7. **Application Workspace Architecture** - crate boundaries, dependency direction, component roles, adapters, and composition roots (D52).
8. **Modules, Visibility, and Re-exports** - module boundaries and canonical public paths (D14, D15).
9. **Naming, Imports, and Prelude Policy** - casing, imports, and prelude threshold (D15, D30, D31).
10. **Documentation and Rustdoc Examples** - non-obvious public documentation and examples (D33, D34).

### Type and API Design

11. **Struct Design and Encapsulation** - private fields, receivers, and plain-data exceptions (D1, D14, D32).
12. **Constructors and Builders** - construction, defaults, builders, and builder typestate (D13, D50).
13. **Newtype Pattern and Semantic Wrappers** - IDs, units, validated values, and semantic wrappers (D12, D43).
14. **Enums vs Traits vs Generics vs Trait Objects** - extension and dispatch model selection (D7).
15. **Trait Design** - trait contracts, object safety, associated types, and sealing (D35).
16. **Deriving and Common Trait Implementations** - semantic derive and manual-impl policy (D9).
17. **Conversions, Getters, and Method Naming** - conversion traits, numeric behavior, and method names (D32, D50).
18. **Typestate and State Machines** - compile-time versus runtime workflow states (D36).
19. **Public API Evolution** - external compatibility, semver, `#[non_exhaustive]`, and `#[must_use]` (D37).

### Ownership and Data Flow

20. **Ownership, Borrowing, and Clone Policy** - inputs, storage, returns, clones, flexible bounds, and `Cow` (D10, D11, D38).
21. **Lifetimes** - explicit-lifetime threshold and borrowed views (D39).
22. **Smart Pointers and Interior Mutability** - single-thread indirection, sharing, mutation, and initialization (D18).
23. **Collections and Data Structures** - standard collections, deterministic output, and specialization (D40).

### Errors, Safety, and Diagnostics

24. **Error Taxonomy and Layer Boundaries** - branch-oriented layers and structured errors (D41).
25. **Library Errors vs Application Errors** - error type and reporting stack selection (D4, D5).
26. **Error Propagation, Context, and Messages** - propagation, context, source chains, and rendering (D42).
27. **Panics, unwrap, expect, and Assertions** - recoverable errors versus invariants (D6).
28. **Validation and Invariants** - boundary validation and trusted internal types (D43).
29. **Logging and Observability** - structured traces, fields, levels, redaction, and error capture (D19, D44, D51).

### Async and Concurrency

30. **Async Runtime and When to Use Async** - project posture and Tokio ownership (D16, D45).
31. **Async API Design and Task Lifecycle** - async signatures, bounds, spawning, and task owners (D17).
32. **Cancellation, Shutdown, and Blocking Work** - cancellation, timeouts, teardown, and work isolation (D46).
33. **Concurrency Primitives** - channels, locks, atomics, and ownership shape (D18, D47).

### Everyday Implementation

34. **Control Flow** - branching, exits, exhaustiveness, and local mutation (D48).
35. **Option and Result Idioms** - local combinators and behavior-bearing branches (D49).
36. **Iterators, Closures, and Loops** - iteration ownership, collection, and loop threshold (D22).

### Testing and Release

37. **Testing and Doctests** - behavior-focused placement and doctest posture (D23).
38. **Property Tests, Snapshots, Benchmarks, and CI** - runner and specialized-tool selection (D24).
39. **Unsafe Code and Macros** - unsafe exception and macro thresholds (D25).

## Topics Folded In

- Strings, slices, and flexible parameters belong to ownership and conversions.
- Mutation style belongs to control flow and struct design.
- FFI belongs to unsafe policy; numeric overflow belongs to conversions; Serde belongs to Cargo and public API design.
- Add dedicated embedded, proc-macro, or service-configuration pages only when the target codebase requires them.
