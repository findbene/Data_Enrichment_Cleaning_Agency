# Reporting Framework — Data Enrichment & Cleaning Agency

## Deliverable Set (Every Project)

| Document | Purpose | Audience |
|----------|---------|----------|
| Clean output file | The actual cleaned data | Client's CRM / tool |
| Transform log | Audit trail of every change | RevOps/Ops lead |
| Quality report | Before/after metrics | Manager / decision maker |
| Review file (if applicable) | Records needing client decision | RevOps/Ops lead |
| API log (if enrichment) | What APIs were called, results | Technical lead |

---

## Audit Report Template (Delivered Pre-Processing)

```markdown
# Data Audit — {client_id} — {date}

## File Info
- File name: {filename}
- File format: CSV / XLSX
- Encoding detected: UTF-8 / Latin-1 / other
- Total rows: {n}
- Total columns: {list}

## Data Quality Overview

| Column | Null Rate | Unique Values | Sample Issues |
|--------|-----------|--------------|--------------|
| email | X% | X unique | X malformed (no @, no domain) |
| first_name | X% | — | X appear to be company names |
| last_name | X% | — | — |
| company | X% | X unique | X "N/A", "Unknown" values |
| phone | X% | — | X non-numeric characters |

## Duplicate Estimate
- Exact email duplicates: X (X% of total)

## Enrichment Feasibility (if enrichment is in scope)
- Records with email present: X% — eligible for email verification
- Records with company domain: X% — eligible for company enrichment
- Records with LinkedIn URL: X% — can be used for contact enrichment

## Recommendation
[Standard: proceed with cleaning. Or: flag if data quality is too poor to produce useful output.]
```

---

## Quality Report Template (Delivered with Output)

```markdown
# Quality Report — {client_id} — {date}

## Summary

| Metric | Before | After | Change |
|--------|--------|-------|--------|
| Total records | X | X | -X (X removed, X flagged for review) |
| Email validity (format) | X% | X% | +X% |
| Email validity (verified, if enrichment) | X% | X% | +X% |
| Duplicate rate | X% | 0% | -X% |
| Null rate — email | X% | X% | — |
| Null rate — company | X% | X% | — |

## Records Removed
- Exact duplicates removed: X
- Records with all key fields null: X

## Records Flagged for Review
- Fuzzy duplicate matches (70–85% confidence): X
- Validation errors (format): X

## Enrichment Results (if applicable)
- API: {service name}
- Records submitted: X
- Successful matches: X (X%)
- Failed/no match: X
- Catch-all email flagged: X

## Delivery
- Clean output: {filename}_clean_{date}.csv — {X} records
- Review file: {filename}_review_{date}.csv — {X} records
- Transform log: {filename}_transform_log_{date}.md
```

---

## Transform Log Template

```markdown
# Transform Log — {client_id} — {date}

## Operations Applied (in order)

1. **Whitespace strip** — all string columns — {X} rows had trailing/leading whitespace removed
2. **Email lowercase** — {X} rows normalized
3. **Name title case** — {X} rows normalized
4. **Phone normalization** — {X} rows cleaned; {X} failed normalization (moved to review)
5. **Email format validation** — {X} valid; {X} malformed (moved to review)
6. **Empty record removal** — {X} rows removed (all key fields null)
7. **Exact deduplication (email)** — {X} duplicates removed
8. **Fuzzy deduplication** — {X} flagged for review at 70–85% confidence
9. **Enrichment — ZeroBounce** — {X} calls; {X} valid; {X} invalid (moved to review); {X} catch-all (flagged)

## Errors

| Row | Column | Error | Action |
|-----|--------|-------|--------|
| {n} | email | Malformed — missing @ | Moved to review |

## No changes were made to the original file. All operations performed on a copy.
```
