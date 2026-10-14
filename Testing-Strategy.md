# Testing Strategy

## Purpose

Automated tests verify that the pipeline and observer behave correctly when processing both valid and invalid data.

The project uses pytest for testing.

## Schema Tests

Verify that:

- Matching columns produce PASS.
- Missing columns are detected.
- Unexpected columns are detected.
- Renamed columns are reported correctly.

## Freshness Tests

Verify that:

- Recent data passes.
- Stale data fails.
- Missing timestamps are handled safely.
- Invalid timestamps are handled correctly.
- Timezone-aware timestamps are compared consistently.

## Row-Count Tests

Verify that:

- Counts within the configured tolerance pass.
- Counts outside the tolerance fail.
- Both unexpectedly high and low counts are detected.
- Invalid baselines are handled safely.

## Pipeline Tests

Verify that:

- Valid CSV files are processed.
- The expected number of records is stored.
- Missing source files are handled.
- Invalid input does not produce a false success status.
- Database errors are handled appropriately.

## Database Tests

Verify that:

- Pipeline run records are saved.
- Health-check results are saved.
- Results are associated with the correct run.
- Historical records remain available.

## Dashboard Tests

Verify the dashboard's data-loading and metric-calculation logic independently of the user interface wherever possible.

## Running Tests

From the project root:

```bash
pytest -v
```

## Testing Principles

- Test normal and failure scenarios.
- Keep tests independent of production data.
- Use temporary databases or isolated test fixtures.
- Avoid relying on real waiting periods for freshness tests.
- Ensure failures are reproducible.
- Run tests before merging changes into the main branch.