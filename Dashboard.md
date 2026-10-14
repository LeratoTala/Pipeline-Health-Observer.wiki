# Dashboard

## Purpose

The Streamlit dashboard provides a visual overview of pipeline health and data quality.

It reads monitoring results from SQLite and helps developers identify problems without manually inspecting database tables.

## Dashboard Sections

### Latest Pipeline Run

Displays:

- Latest run status.
- Start and completion times.
- Number of rows processed.
- Most recent execution error, if applicable.

### Health Summary

Displays the number of checks that passed, produced warnings, or failed.

### Recent Health Checks

Shows the latest results, including the check name, status, observed value, expected value, and details.

### Row-Count History

Displays processed row counts across multiple runs to help identify sudden increases or decreases.

### Freshness Monitoring

Displays the age of the newest record and whether it meets the configured freshness requirement.

### Failure History

Lists previous failed pipeline runs and failed health checks.

## Running the Dashboard

From the project root:

```bash
streamlit run dashboard/app.py
```

## Design Principles

- Highlight failures clearly.
- Show when monitoring results were last updated.
- Display historical results, not only the latest run.
- Keep metrics simple and understandable.
- Avoid displaying sample values as if they were live data.

## Future Improvements

- Add filters by date and check type.
- Add downloadable monitoring reports.
- Introduce configurable alert thresholds.
- Publish the dashboard in a hosted environment.