# System Architecture

## Overview

The system consists of a data pipeline, a health observer, a database, and a dashboard.

The pipeline processes source data. The observer evaluates the pipeline's output and execution metadata. Monitoring results are stored in SQLite and displayed through Streamlit.

## Architecture Diagram

```mermaid
flowchart TD
    A[students.csv] --> B[Data Pipeline]
    B --> C[Processed Data]
    C --> D[(SQLite Database)]
    B --> E[Pipeline Run Metadata]
    C --> F[Health Observer]
    E --> F
    F --> G[Schema Check]
    F --> H[Freshness Check]
    F --> I[Row Count Check]
    F --> J[Run Status Check]
    G --> K[(Health Check Results)]
    H --> K
    I --> K
    J --> K
    D --> L[Streamlit Dashboard]
    K --> L
```

## Components

### Data Source

A CSV file containing sample student records. Each record includes a student identifier, name, email address, and update timestamp.

### Data Pipeline

Reads the source file, standardises column names, processes the records, and writes the output to SQLite.

### Health Observer

Coordinates the health checks and evaluates the pipeline's output against configured expectations.

### Health Checks

Evaluate schema consistency, data freshness, row counts, and pipeline execution status.

### SQLite Database

Stores processed records, pipeline execution metadata, and health-check history.

### Streamlit Dashboard

Reads stored monitoring results and presents the latest status, anomalies, and historical trends.

## Design Principles

- Keep data processing separate from monitoring.
- Give each component a clear responsibility.
- Make health checks independently testable.
- Store historical results rather than overwriting them.
- Handle errors explicitly.
- Keep configuration and expected data quality rules easy to update.

## Execution Flow

1. Load the source dataset.
2. Process and store valid output.
3. Collect execution metadata.
4. Run the applicable health checks.
5. Store each check result.
6. Display the results in the dashboard.

Pipeline failures should also be recorded, even when normal processing cannot complete.