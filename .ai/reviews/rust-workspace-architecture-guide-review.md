# Rust Workspace Architecture Guide Review

## Verdict

The policy belongs in the Rust style guide, but not verbatim and not as a universal workspace template.

It fills a real gap between the existing Cargo workspace guidance and the module/visibility guidance: the guide says when to use a workspace and how to expose code inside a crate, but it does not say when an application boundary deserves another crate or how application crates should depend on one another.

Add a short conditional guideline for greenfield multi-crate applications. Route it conditionally from the new-project workflow. Do not add a separate workflow unless adding or splitting components becomes a recurring multi-step task.

## Keep

- Start with one crate and internal modules; extract crates only for meaningful boundaries.
- Keep application binaries as composition roots.
- Keep core business logic independent of infrastructure SDKs and process setup.
- Prefer acyclic dependencies and intentional cross-component interfaces.
- Keep foundation crates narrow and prohibit `common`, `shared`, or `utils` dumping grounds.
- Prefix crate names so they remain understandable outside their directory path.

## Revise

1. Make the four areas a useful taxonomy, not a requirement that every crate must fit. Tooling, test support, proc-macro, protocol, migration, and build crates may need other roles.
2. Lead with a single-crate component in the example tree. Showing `api`/`core`/facade for every component first encourages the crate proliferation the text later warns against.
3. Define dependency arrows unambiguously. State which crate may depend on which, rather than relying on upward arrows.
4. Distinguish an inbound component API from outbound ports such as repositories. Put a port trait with the code that owns the abstraction, and let its adapter depend only on the crate needed to implement that contract.
5. Do not require a dedicated API crate merely because another component calls the component. Extract one when consumers need the contract without implementation dependencies, when it breaks an otherwise bad dependency edge, or when the boundary is independently useful.
6. Keep direct component dependencies legal when they are acyclic and use the component's intended public surface. Prohibit reaching into implementation crates or private internals, not all direct dependencies.
7. Clarify facade ownership. A component facade may assemble private component pieces, but application crates still choose external adapters and own process-wide wiring.
8. Remove `common-types` from the opening example. Shared domain types should normally live with the component that owns their meaning; genuinely cross-cutting primitives need a narrow responsibility.
9. Reconsider `telemetry` as foundation. Existing policy says libraries emit telemetry while applications own subscriber setup, destinations, and filtering.
10. Resolve the adapter organization mismatch: the opening tree uses technology-only crates such as `postgres`, while the naming section recommends component-prefixed crates such as `accounts-postgres`. Prefer component-prefixed adapters unless one infrastructure crate intentionally serves several components.

## Suggested Integration

- Add a decision for application workspace boundaries and dependency direction.
- Add `guidelines/application-workspace-architecture.md` under **Tooling and Project Shape**, with an `Activation` section and at most 100 lines.
- Add it exactly once to `guidelines.md`.
- Load it conditionally from `workflows/new-rust-project.md` for greenfield multi-crate applications.
- Keep Cargo mechanics in the existing Cargo page and crate-internal visibility/facades in the existing modules page.

The resulting rule should be approximately: use modules within a cohesive component; introduce crates only for meaningful dependency, contract, compilation, or ownership boundaries; keep dependencies acyclic and applications responsible for composition.
