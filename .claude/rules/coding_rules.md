# Coding Rules — Data Enrichment & Cleaning Agency

## Stack

- Python 3.11+
- pandas — all tabular operations
- rapidfuzz — fuzzy matching for deduplication
- pydantic — output schema validation
- requests — API calls
- openpyxl — Excel handling
- python-dotenv — API key management

## Function Standards

Every pipeline function:
- Takes typed parameters (use type hints)
- Returns a named result (dict, DataFrame, or typed object — not bare tuples)
- Logs what it did: rows affected, errors encountered
- Does not raise unhandled exceptions — catch at the call site, log, continue

```python
# Correct pattern
def normalize_emails(df: pd.DataFrame) -> tuple[pd.DataFrame, int]:
    """
    Lowercase all email values.
    Returns: (modified DataFrame, count of rows modified)
    """
    mask = df['email'].notna()
    original_count = mask.sum()
    df.loc[mask, 'email'] = df.loc[mask, 'email'].str.lower().str.strip()
    return df, int(original_count)
```

## No Silent Failures

If an operation fails on a row, that row is logged and moved to the review file. The pipeline continues. Never stop the entire pipeline because one row has bad data.

```python
# Correct: skip bad rows, log them
for idx, row in df.iterrows():
    try:
        result = enrich_contact(row)
        df.at[idx, 'enriched_company'] = result['company']
    except EnrichmentError as e:
        failed_rows.append({'index': idx, 'error': str(e)})
        df.at[idx, 'enrichment_status'] = 'failed'
```

## API Rate Limiting

All external API calls use rate limiting. Never hammer APIs — they will block the IP and disrupt active projects.

```python
import time

def call_hunter_with_backoff(email: str, max_retries: int = 3) -> dict | None:
    for attempt in range(max_retries):
        try:
            response = hunter_client.email_verifier(email)
            time.sleep(0.5)  # 2 requests per second max
            return response
        except RateLimitError:
            wait = 2 ** attempt
            time.sleep(wait)
    return None
```

## Secret Management

```python
# Correct
from dotenv import load_dotenv
import os

load_dotenv()
HUNTER_API_KEY = os.getenv("HUNTER_API_KEY")

# Wrong — never do this
HUNTER_API_KEY = "abc123secretkey"
```

## File Path Safety

All file paths constructed from client IDs must be validated to prevent path traversal:

```python
import re

def validate_client_id(client_id: str) -> bool:
    """Only alphanumeric and underscores."""
    return bool(re.match(r'^[a-zA-Z0-9_]+$', client_id))

def get_project_path(client_id: str) -> Path:
    if not validate_client_id(client_id):
        raise ValueError(f"Invalid client_id: {client_id}")
    return Path("projects") / client_id
```

## Testing

- Unit tests for all cleaning functions in `tests/`
- Use synthetic data only — never real client data in tests
- Test for: clean input, null input, malformed input, encoding issues (UTF-8 vs Latin-1), empty DataFrame
- Run `pytest` before any pipeline runs on real data
