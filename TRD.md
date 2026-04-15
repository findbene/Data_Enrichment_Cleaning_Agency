# Technical Requirements Document
# Data Enrichment & Cleaning Agency

---

## Core Stack

**Python 3.11+** — all data processing
**pandas** — tabular data operations (loading, transforming, outputting)
**rapidfuzz** — fuzzy string matching for deduplication
**pydantic** — data validation schemas
**requests** — enrichment API calls
**openpyxl** — Excel file handling
**python-dotenv** — API key management

---

## Enrichment APIs

| Tool | Use | Free Tier | Paid |
|------|-----|-----------|------|
| Hunter.io | Email discovery | 25 searches/month | $49/month (1,000) |
| ZeroBounce | Email verification | 100/month | $19.95/2,000 |
| Clearbit | Company firmographics | Enrichment API (paid) | $99/month (250) |
| Apollo.io | Contact enrichment | 50 exports/month | $49/month |
| Google Places API | Address validation | $200 credit/month | Pay-as-you-go |

---

## Standard Pipeline Template

```python
# Standard data cleaning pipeline structure
import pandas as pd
from pathlib import Path
import logging
from datetime import datetime

def run_pipeline(input_path: str, output_path: str, config: dict) -> dict:
    """
    Main pipeline entry point.
    Returns: summary statistics dict
    """
    # 1. Load
    df_raw = load_data(input_path)
    df = df_raw.copy()  # ALWAYS work on a copy
    
    # 2. Audit
    audit_stats = audit_data(df)
    log_audit(audit_stats)
    
    # 3. Clean
    df, transform_log = apply_cleaning_rules(df, config)
    
    # 4. Enrich (optional)
    if config.get('enrich'):
        df, enrich_log = apply_enrichment(df, config['enrich'])
    
    # 5. Output
    save_output(df, output_path)
    save_transform_log(transform_log, output_path)
    generate_quality_report(df_raw, df, output_path)
    
    return summary_stats(df_raw, df)
```

---

## Deduplication Logic

```python
from rapidfuzz import fuzz, process

def find_duplicates(df: pd.DataFrame, key_field: str, threshold: int = 85) -> pd.DataFrame:
    """
    Find likely duplicate records using fuzzy matching on key_field.
    threshold=85: high confidence duplicate
    threshold=70: possible duplicate (flag for human review)
    """
    ...
```

---

## Data Security Standards

1. Client data in isolated directory: `./projects/{client_id}/`
2. Never committed to git (`.gitignore` includes `projects/`)
3. API keys in `.env` file (never hardcoded)
4. Backup raw file before any operation: `{filename}_raw_{timestamp}.csv`
5. Deleted from local system within 30 days of delivery
6. No cloud storage for client data without explicit written approval

---

## Testing Standards

- Unit tests for all cleaning functions using synthetic (fake) data
- Never use real client data in tests
- Test files in `tests/` directory
- Run `pytest` before any new pipeline is run on real data
