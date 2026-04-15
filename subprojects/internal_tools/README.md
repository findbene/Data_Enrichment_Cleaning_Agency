# Internal Tools — Data Enrichment & Cleaning Agency

## Purpose

Automation scripts that increase pipeline throughput and consistency. These run locally — no client data sent to external services beyond the approved enrichment APIs.

## Tools

### 1. Project Initializer (`init_project.py`)

Creates the standard project folder structure and initializes logging.

```bash
python init_project.py --client-id ACME_001 --type cleaning
# Creates: /projects/ACME_001/{raw,working,output,logs,legal}/
# Creates: /projects/ACME_001/project_meta.json with: client_id, type, created_date
```

### 2. Encoding Detector (`detect_encoding.py`)

Detects the character encoding of a client file before pandas loads it.

```bash
python detect_encoding.py --file /projects/ACME_001/raw/contacts.csv
# Output: UTF-8 (95% confidence)
```

### 3. Column Mapper (`map_columns.py`)

Maps client column names to our standard schema. Produces a mapping JSON file for review before the pipeline runs.

```bash
python map_columns.py --file /projects/ACME_001/raw/contacts.csv
# Output: /projects/ACME_001/working/column_mapping.json
# Unmapped columns: flagged for manual review
```

### 4. Pipeline Runner (`run_pipeline.py`)

Main entry point. Runs the full pipeline with config.

```bash
python run_pipeline.py \
  --client-id ACME_001 \
  --input /projects/ACME_001/raw/contacts.csv \
  --config /projects/ACME_001/pipeline_config.json \
  --output /projects/ACME_001/output/
```

Config file specifies: which cleaning steps, which enrichment APIs (from DPA), delivery format (HubSpot, Salesforce, CSV).

### 5. API Usage Tracker (`api_usage.py`)

Tracks monthly API call counts across all projects.

```bash
python api_usage.py --service hunter --month 2024-01
# Output: Hunter.io — January 2024: 342 / 1,000 calls used
```

### 6. Deletion Scheduler (`schedule_deletion.py`)

Logs the 30-day deletion date for each project and generates a reminder when it's approaching.

```bash
python schedule_deletion.py --client-id ACME_001 --delivery-date 2024-01-15
# Logs: ACME_001 — delete by 2024-02-14
# If within 5 days: "DELETION DUE: ACME_001"
```

## Security Rules

- No client data written to stdout (logs only to file in `/projects/{client_id}/logs/`)
- Client IDs validated: alphanumeric + underscores only
- API keys loaded from `.env` only
- No external network calls except approved enrichment APIs
- All file paths constructed from validated client IDs (no path traversal)

## Testing

```bash
pytest tests/ -v
# All tools tested with synthetic data in tests/synthetic_data/
# Run before any tool touches real client data
```
