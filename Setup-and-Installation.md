# Setup and Installation

## Prerequisites

Install or verify the following tools:

- Python 3
- pip
- Git

SQLite is available through Python's standard library in normal Python installations.

## 1. Clone the Repository

Replace the placeholder URL with your GitHub repository URL.

```bash
git clone <your-repository-url>
cd pipeline-health-observer
```

## 2. Create a Virtual Environment

```bash
python3 -m venv .venv
source .venv/bin/activate
```

## 3. Install Dependencies

```bash
pip install -r requirements.txt
```

The project uses pandas, Streamlit, and pytest.

## 4. Run the Pipeline

```bash
python src/pipeline.py
```

## 5. Run the Dashboard

```bash
streamlit run dashboard/app.py
```

## 6. Run the Tests

```bash
pytest -v
```

## Troubleshooting

### Virtual environment activation fails

Check that the `.venv` directory exists and was created successfully.

### Dependencies are missing

Activate the virtual environment and reinstall the dependencies.

### Source CSV cannot be found

Run commands from the project root and verify that `data/students.csv` exists.

### Dashboard has no results

Run the pipeline and observer first. Confirm that the SQLite database contains monitoring results.

### Database schema changes

If the database structure changes, update the schema and tests carefully. Avoid deleting historical data unintentionally.

## Important Note

These instructions describe the intended workflow. Update them if the actual implementation or command structure changes.