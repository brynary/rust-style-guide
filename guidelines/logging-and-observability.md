# Logging and Observability

## Rule

Use `tracing` with operation spans, structured fields, fixed messages, sparse high-signal events, and project-defined data classification.

## Why

Structured traces remain searchable and aggregatable, while fixed messages identify event kinds and fields carry per-operation data.

## Do

- Let applications configure subscribers; libraries emit only spans and events.
- Add spans around requests, jobs, commands, tasks, external calls, and workflow steps.
- Prefer `#[tracing::instrument(skip_all, fields(...))]` and opt fields in.
- Put IDs, states, attempts, counts, and durations in snake_case fields.
- Keep INFO for lifecycle and important outcomes, DEBUG for investigation, WARN for degradation, and ERROR for failed operations.
- Classify fields with project policy; do not infer sensitivity from free-form shape or external origin alone.
- Preserve existing error messages and source chains unless project policy classifies them as sensitive.
- Record errors with `%err` for intentional `Display` diagnostics, `?err` for an intended structured or redacted `Debug` representation, or a `&dyn Error` field.
- Use counts, hashes, redacted displays, or booleans instead of values classified as sensitive.
- Review tracing telemetry and durable product, audit, or diagnostic events separately.

## Avoid

- Do not interpolate variable data into message strings.
- Do not emit duplicate or high-cardinality INFO events.
- Do not initialize subscribers in reusable libraries.
- Do not use tracing as user-facing output or durable business events.
- Do not use bare `#[instrument]` on arguments that may contain secrets.
- Do not remove or redact diagnostic fields without an applicable data policy.
- Do not treat error text as a response body or raw output only because it is free-form or provider-generated.
- Do not log credentials, tokens, bodies, raw command output, or unredacted URLs.

## Library vs Application

Libraries emit structured telemetry without choosing global formatting or filtering. Applications own destinations, propagation, and subscriber configuration.

## Example

```rust
#[tracing::instrument(skip_all, fields(account_id = %account_id))]
pub async fn sync_account(
    account_id: AccountId,
    client: &BillingClient,
) -> Result<(), SyncError> {
    let invoices = client.list_invoices(account_id).await.map_err(|err| {
        tracing::error!(error = ?err, "account sync failed");
        SyncError::ListInvoices(err)
    })?;

    tracing::info!(invoice_count = invoices.len(), "account sync complete");
    Ok(())
}
```

## Exceptions

- Send CLI output through the command output path; justify direct printing with a local lint expectation.
- Retain external error text when its contract treats that text as diagnostic and assigns sensitive-data removal upstream.
- Temporarily add DEBUG detail during investigation, then retain only durable signal.
- Use metrics or durable events for alerts, billing, audit, or product behavior.
