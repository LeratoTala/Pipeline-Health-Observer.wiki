<html><head></head><body><h1><span>Database Design</span></h1><h2><span>Purpose</span></h2><p><span>SQLite provides persistent storage for the processed dataset and monitoring history.</span></p><h2><span>Database File</span></h2><pre><code><span>pipeline.db</span></code></pre><h2><span>1. Students Table</span></h2><p><span>Stores the processed student records.</span></p>
Column | Purpose
-- | --
student_id | Student identifier
student_name | Student name
email | Email address
updated_at | Record update timestamp

<p><span>The </span><code><span>run_id</span></code><span> in the health checks table should reference the corresponding pipeline run.</span></p><h2><span>Data Relationships</span></h2><p><span>One pipeline run can have multiple health-check results.</span></p><pre><code><span>erDiagram
    PIPELINE_RUNS ||--o{ HEALTH_CHECKS : produces
    PIPELINE_RUNS {
        string run_id PK
        datetime started_at
        datetime finished_at
        string status
        integer rows_processed
    }
    HEALTH_CHECKS {
        integer id PK
        string run_id FK
        string check_name
        string status
        datetime checked_at
    }</span></code></pre><h2><span>Data Retention</span></h2><p><span>Monitoring results should be preserved across executions so the dashboard can display trends and previous failures.</span></p><p><span>Database schema changes should be handled carefully to avoid losing historical monitoring data.</span></p></body></html>