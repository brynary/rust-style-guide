# Decision Register

Resolved decisions are the authority for policy pages. Add or amend a resolution here before changing policy.

| ID | Topic | Resolution |
| --- | --- | --- |
| D1 | Overall style bias | Use OO-leaning Rust. Prefer structs with methods and encapsulation by default; use functional style when clearer. |
| D2 | Library vs application split | Libraries are stricter about public API, errors, dependencies, and runtime assumptions; applications and CLIs may be more pragmatic. |
| D3 | Edition and MSRV | Use Rust 2024 with explicit `rust-version`; new Rust 2024 crates default to `rust-version = "1.85"` unless constrained otherwise. |
| D4 | Library errors | Expose typed errors, usually with `thiserror`; hand-write impls only to avoid a dependency or control public API tightly. |
| D5 | Application errors | Use `anyhow` by default for internal applications and CLIs, `miette` for rich presentation, and typed domain errors where callers branch. |
| D6 | Panics and unwrap | Return `Result` for recoverable failures. Panic only for violated invariants, impossible states, or test/setup failures. Ban bare `unwrap` outside tests and use invariant-focused `expect` messages. |
| D7 | Polymorphism | Use enums for closed sets, traits for open extension points, generics for static dispatch, and `dyn Trait` for runtime heterogeneity. |
| D8 | Composition | Prefer direct composition and small traits. Manual forwarding is acceptable at a real boundary; heavy pass-through signals a redesign. |
| D9 | Derives | Derive standard traits when semantics are obvious, hand-write `Display`, and avoid semantics-heavy derives by habit. |
| D10 | Ownership and clones | Borrow inputs that are only read, take ownership of values stored unchanged, and borrow values that are validated or transformed before storage. Plain accessors borrow; owned snapshots have ownership-signaling names. Clone when it simplifies code and optimize only when cost matters. |
| D11 | Flexible parameters | Prefer concrete refs such as `&str`, `&[T]`, and `&Path`; use `AsRef`, `Into`, or generics only when caller flexibility clearly helps. |
| D12 | Newtypes | Use newtypes for IDs, units, validated values, and public API meaning, not when a wrapper adds no safety, validation, or clarity. |
| D13 | Builders | Use `new` and `try_new` for required fields and builders for many optional fields. Use typestate builders only when compile-time enforcement protects an important required step. |
| D14 | Visibility | Keep items private by default, use `pub(crate)` for internal boundaries, and use public fields only for plain data without invariants. |
| D15 | Re-exports and preludes | Use focused public facades, give each local item one intended public path, and add a prelude only for broad ecosystem crates. |
| D16 | Async runtime | Use Tokio for async projects. Libraries may expose Tokio APIs when async is central, but must not install runtimes or hide task lifecycle. |
| D17 | Task lifecycle | Keep spawned-task ownership, handles, cancellation, shutdown, and joining explicit. Libraries normally expose futures or streams; fire-and-forget work must be disposable and documented. |
| D18 | Shared state | Prefer ownership first, `Arc` for shared ownership, locks for real shared mutation, and channels for ownership transfer. |
| D19 | Logging stack | Use `tracing` everywhere. Libraries emit spans and events; applications own subscriber setup and filtering. |
| D20 | Clippy strictness | Use the checked-in curated workspace lint baseline and tailor architecture-specific denies per project; do not deny all pedantic or enable all restriction lints. |
| D21 | Lint overrides | Prefer local `#[expect(..., reason = "...")]` for justified exceptions, keep shared policy in `Cargo.toml`, and disable broadly rejected lints centrally. |
| D22 | Iterators and loops | Use iterator chains for simple transforms and loops for branching, mutation, early exits, or multi-step logic. Refactor to the configured Clippy policy instead of adding line-level bypasses. |
| D23 | Testing posture | Test behavior at the level where it is observable and risky: unit tests for focused logic, integration tests for public behavior and workflows, and no per-file test quota. Skip doctests unless the project opts into maintaining them. |
| D24 | Test tooling | Use Nextest as the default workspace runner. Add snapshots, property tests, and benchmarks only when the code benefits; prefer `proptest` for new property tests. |
| D25 | Unsafe and macros | Deny project-written unsafe by default. Allow unsafe or macros only when explicitly justified by required low-level behavior, substantial repetition, or a clear local pattern. |
| D26 | Formatting | Use the checked-in `rustfmt.toml` with pinned `nightly-2026-04-14`; run `cargo +nightly-2026-04-14 fmt --check --all` in CI. |
| D27 | Dependencies | Start project baselines without optional ecosystem dependencies. Add dependencies only when they remove real complexity, provide mature domain behavior, or materially improve clarity; be conservative in libraries and pragmatic in applications. |
| D28 | Cargo features | Use additive features with minimal defaults in reusable libraries. Add feature flags only for real optional integrations; applications depend directly on what they use. |
| D29 | Dependency MSRV | Check dependency and API changes against the declared MSRV, including all feature-gated library code. Choose compatible versions or deliberately update `rust-version`. |
| D30 | Acronym casing | Use Rust-style casing such as `HttpClient`, `UrlParser`, `JsonBody`, and `ApiToken`; reserve all-caps for constants and conventional uppercase initialisms. |
| D31 | Imports | Use explicit module-level imports grouped by rustfmt. Warn on globs and allow them mainly in tests, test support, or intentional preludes. |
| D32 | Getters and fields | Keep fields private by default, use public fields for plain data, and add only needed Rust-style accessors. Accessors borrow unless returning a small `Copy` value. |
| D33 | Documentation coverage | Document non-obvious public behavior, caveats, and concepts. Do not require `missing_docs`. |
| D34 | Rustdoc errors | Prefer fallible examples with `?`; use `expect` only for guaranteed setup invariants and avoid bare `unwrap`. |
| D35 | Trait design | Use small behavior-focused traits. Leave public traits open only for intended external implementations and seal controlled extension points. |
| D36 | Typestate | Use typestate when compile-time transition enforcement materially protects an important ordered workflow. Use runtime enums for dynamic or persisted state, heterogeneous collections, or when type-level states add more ceremony than safety. |
| D37 | Public API evolution | Apply semver discipline to published or independently consumed APIs, not coordinated application internals. Use `#[must_use]` when directly discarding a returned value is almost always a bug; it does not enforce later cleanup after a value is bound. |
| D38 | Clone spelling | Use `.clone()` consistently, including for `Rc` and `Arc`. |
| D39 | Lifetime complexity | Prefer owned results and clones when borrowing complicates APIs; use explicit lifetimes only when borrowing is core to the abstraction. |
| D40 | Collections | Prefer standard collections. Add specialized crates only for required semantics, deterministic ordering, or known performance needs. |
| D41 | Error taxonomy | Use layered, branch-oriented errors, convert infrastructure failures at boundaries, preserve structured data and sources, and render only at external boundaries. |
| D42 | Error context | Add context at operation and layer boundaries, keep inner propagation sparse, preserve sources, and avoid restating lower-level errors. |
| D43 | Validation | Validate at input boundaries, encode invariants in types and constructors, and re-check only stale or externally dependent constraints. |
| D44 | Observability | Use operation spans, structured fields, and meaningful events. Keep INFO sparse, use DEBUG for investigation, and avoid prose-only logs. |
| D45 | Sync vs async posture | Document whether each project is sync or async before broad async changes. Async projects use Tokio while CPU-local domain work stays synchronous. |
| D46 | Cancellation and blocking work | Use cooperative cancellation, owned joins, boundary timeouts, and `spawn_blocking` or dedicated pools for real blocking or CPU-bound work. |
| D47 | Concurrency primitives | Choose by ownership shape: owned values first, channels for transfer, standard locks for short synchronous sections, Tokio locks for async waiting, and dedicated tools for sustained CPU or blocking work. Blocking-API lints are guardrails, not a blanket ban on `std::sync`. |
| D48 | Control flow | Use clarity-first branching with `?`, `let else`, `if let`, `while let`, and `match`; use combinators only for simple local transforms and follow configured Clippy policy. |
| D49 | Option and Result | Use simple combinators for local transforms and explicit branching for side effects, context, recovery, or behavior. Follow configured Clippy policy. |
| D50 | Constructor inputs | Constructors and setters that store values unchanged take owned values or `impl Into<T>`; validation or normalization constructors borrow and allocate the derived value. Functions that only read borrow. Use `try_new` for fallible construction and reserve `parse` for `FromStr`-backed text parsing. |
| D51 | Tracing errors | Use the error representation selected by the project's diagnostic contract: `%err` for intentional `Display` text, `?err` for intended structured or redacted `Debug`, or a `&dyn Error` field. Prefer `#[tracing::instrument(skip_all, fields(...))]` so arguments are explicitly opted in. |
| D52 | Application workspace architecture | Start cohesive application capabilities as single crates with modules. Extract API, adapter, facade, or foundation crates only for meaningful dependency, contract, compilation, or ownership boundaries, keep crate dependencies acyclic, and let application crates own composition. |
