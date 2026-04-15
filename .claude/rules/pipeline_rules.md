# Pipeline Rules — Data Enrichment & Cleaning Agency

## Standard Pipeline Order

Every pipeline runs in this exact order. Do not reorder steps.

```
1. LOAD      — read file, preserve raw copy
2. AUDIT     — assess data quality before touching anything
3. CLEAN     — normalize, standardize, remove invalids
4. DEDUPLICATE — remove or flag duplicate records
5. ENRICH    — call external APIs (only if in scope)
6. VALIDATE  — run pydantic schema validation on output
7. OUTPUT    — write cleaned file + transform log + quality report
```

## Step 1: LOAD

```python
df_raw = load_data(input_path)   # Read original
df = df_raw.copy()               # ALWAYS work on a copy
```

Supported input formats: CSV, XLSX, JSON
If input format is unrecognized: stop and ask client to convert.

## Step 2: AUDIT

Run before any transformation. Log and share with client before proceeding on large projects.

Audit captures:
- Total row count
- Column names and data types
- Null rate per column
- Estimated duplicate rate (exact match on email or phone)
- Sample of malformed values per column (email without @, phone with letters, etc.)

If null rate on a key field (email, company) exceeds 40%: flag to client before proceeding. Output may be severely limited.

## Step 3: CLEAN

Apply in order:
1. Whitespace stripping (all string columns)
2. Case normalization (email → lowercase; name → title case)
3. Phone number normalization (E.164 format where possible)
4. Email format validation (regex check — not deliverability check)
5. Remove records where all key fields are null (name AND email AND company all null)
6. Flag (don't delete) records where email is malformed — client decides

Log every operation: `{operation}: {rows_affected} rows affected`

## Step 4: DEDUPLICATE

Use rapidfuzz for fuzzy matching on key fields.

```python
# Exact deduplication first (fast)
df = df.drop_duplicates(subset=['email'])

# Fuzzy deduplication second (for name + company combos)
# threshold=85: mark as duplicate
# threshold=70: mark as "review" — human decides
```

Never silently delete records that are only possibly duplicates. Flag them in a separate `_review` output sheet. Client decides what to keep.

## Step 5: ENRICH (when in scope)

- Only call APIs explicitly listed in the DPA
- Implement rate limiting to stay within free tier or paid plan limits
- Cache API responses locally during the project — don't re-call for the same input
- Log every API call: service, input, result, cost (if metered)
- Handle API errors gracefully — mark record as `enrichment_failed`, continue pipeline

## Step 6: VALIDATE

Use pydantic to validate the output schema:

```python
class ContactRecord(BaseModel):
    email: EmailStr | None
    first_name: str | None
    last_name: str | None
    company: str | None
    title: str | None
    phone: str | None
    linkedin_url: HttpUrl | None
```

Records that fail validation: written to `_validation_errors.csv` with the error. Do not include in the clean output without client sign-off.

## Step 7: OUTPUT

Deliver:
1. `{client_id}_clean_{date}.csv` — the cleaned and enriched file
2. `{client_id}_transform_log_{date}.md` — every operation applied, rows affected
3. `{client_id}_quality_report_{date}.md` — before/after comparison: row count, null rates, duplicate count, email validity rate
4. `{client_id}_review_{date}.csv` — records flagged for human review (possible duplicates, validation errors) — if any

## Pipeline Testing Rule

Before running on real client data:
```bash
pytest tests/ -v
# All tests must pass. No exceptions.
```

Synthetic test data in `tests/synthetic_data/` covers: clean data, data with nulls, data with duplicates, data with malformed emails, data with encoding issues.
