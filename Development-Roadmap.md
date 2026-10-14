# Development Roadmap

## Phase 1: Project Setup

- [ ] Create the repository.
- [ ] Set up the virtual environment.
- [ ] Install dependencies.
- [ ] Create the folder structure.
- [ ] Add sample CSV data.

## Phase 2: Data Pipeline

- [ ] Read the CSV using pandas.
- [ ] Standardise column names.
- [ ] Process records.
- [ ] Save processed records to SQLite.
- [ ] Return pipeline execution metadata.

## Phase 3: Health Observer

- [ ] Implement schema drift detection.
- [ ] Implement freshness monitoring.
- [ ] Implement row-count anomaly detection.
- [ ] Record pipeline execution status.
- [ ] Handle pipeline failures.

## Phase 4: Monitoring Database

- [ ] Create the pipeline runs table.
- [ ] Create the health checks table.
- [ ] Store individual check results.
- [ ] Preserve historical monitoring data.

## Phase 5: Dashboard

- [ ] Create the Streamlit application.
- [ ] Display the latest pipeline run.
- [ ] Display health-check statuses.
- [ ] Show row-count trends.
- [ ] Show historical failures.

## Phase 6: Testing

- [ ] Add unit tests for health checks.
- [ ] Test pipeline execution.
- [ ] Test database persistence.
- [ ] Test failure scenarios.
- [ ] Verify dashboard data calculations.

## Phase 7: Documentation and Automation

- [ ] Complete the README.
- [ ] Update the architecture documentation.
- [ ] Add screenshots.
- [ ] Configure GitHub Actions.
- [ ] Verify setup instructions on a clean environment.

## Phase 8: Future Enhancements

- [ ] Add scheduled execution.
- [ ] Add failure notifications.
- [ ] Improve anomaly detection using historical baselines.
- [ ] Add additional data sources.
- [ ] Deploy the dashboard.

## Completion Criteria

The project is considered complete when the pipeline can be executed, its output can be monitored automatically, health-check results are stored persistently, and the dashboard displays current and historical monitoring information.

Future enhancements are optional and can be added after the core functionality is working.