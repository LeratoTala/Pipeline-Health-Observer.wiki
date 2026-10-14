Welcome to the Pipeline-Health-Observer wiki!

## Overview

Pipeline Health Observer is a Python project that monitors the health of a data pipeline. It detects data quality problems and records monitoring results in a database.

The project focuses on three important data quality checks:

- **Schema drift:** Detects unexpected changes to dataset columns.
- **Data freshness:** Detects data that has not been updated within the expected time.
- **Row-count anomalies:** Detects unusually high or low numbers of processed records.

It also records pipeline execution status and displays monitoring results through a Streamlit dashboard.

## Technology Stack

- Python
- pandas
- SQLite
- Streamlit
- pytest
- Git and GitHub

## Project Goals

- Build a simple data processing pipeline.
- Automatically monitor data quality.
- Store health-check results for historical analysis.
- Display pipeline health through a dashboard.
- Practise automated testing and software documentation.

## Wiki Navigation

- [[Project Overview](https://chatgpt.com/c/Project-Overview)](Project-Overview)
- [[System Architecture](https://chatgpt.com/c/System-Architecture)](System-Architecture)
- [[Data Pipeline](https://chatgpt.com/c/Data-Pipeline)](Data-Pipeline)
- [[Health Checks](https://chatgpt.com/c/Health-Checks)](Health-Checks)
- [[Database Design](https://chatgpt.com/c/Database-Design)](Database-Design)
- [[Dashboard](https://chatgpt.com/c/Dashboard)](Dashboard)
- [[Testing Strategy](https://chatgpt.com/c/Testing-Strategy)](Testing-Strategy)
- [[Setup and Installation](https://chatgpt.com/c/Setup-and-Installation)](Setup-and-Installation)
- [[Development Roadmap](https://chatgpt.com/c/Development-Roadmap)](Development-Roadmap)

## Project Status

This project is being developed incrementally. Features documented here represent the intended design and should be updated as implementation progresses.