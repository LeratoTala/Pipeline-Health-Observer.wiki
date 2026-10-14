# Project Overview

## Problem Statement

Data pipelines can fail silently or produce incorrect results without anyone noticing. A pipeline might process fewer records than expected, receive outdated data, or encounter unexpected changes to its schema.

Without monitoring, these problems can remain undetected until they affect downstream applications.

## Proposed Solution

Pipeline Health Observer monitors another small data pipeline and evaluates whether its output meets predefined data quality expectations.

It records health-check results in SQLite and presents the results through a Streamlit dashboard.

## Objectives

1. Process a sample dataset using Python and pandas.
2. Detect unexpected schema changes.
3. Monitor the freshness of incoming data.
4. Identify unusual row-count changes.
5. Record successful and failed pipeline executions.
6. Store monitoring history.
7. Visualise pipeline health.
8. Test the system using automated tests.

## Scope

### Included

- CSV-based source data.
- Data processing with pandas.
- Local SQLite storage.
- Automated data quality checks.
- Pipeline execution monitoring.
- Streamlit dashboard.
- Automated tests using pytest.

### Future Improvements

- Scheduled pipeline execution.
- Notifications for critical failures.
- Historical anomaly detection.
- Support for additional data sources.
- Deployment to a hosted environment.

## Expected Outcome

The completed application should allow a developer to run a data pipeline, detect data quality issues, review monitoring results, and investigate previous failures from a single dashboard.