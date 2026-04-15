# CLAUDE.md — Data Enrichment & Cleaning Agency

## Mission

Transform raw, messy, or incomplete datasets into clean, enriched, documented, analysis-ready data. Every project ends with a clean dataset, a transformation log, and a data quality report that the client can understand and trust.

## Tier Classification

**Tier B — Launch After First Revenue.** Data cleaning is a straightforward service to deliver but harder to sell without examples. Build credibility through Tier A work first.

## Service Scope

- Data quality auditing (identify issues before fixing them)
- Deduplication (fuzzy matching, exact matching, rule-based)
- Standardization (date formats, phone formats, address normalization)
- Validation (email verification, phone verification, address validation)
- Enrichment (firmographic data, contact data, email addresses)
- Data type coercion and schema normalization
- Outlier detection and anomaly flagging
- Repeatable pipeline development (Python + pandas)

## What Claude Can Do Without Asking

- Write Python/pandas data cleaning scripts
- Write deduplication logic (fuzzy matching with rapidfuzz, exact matching)
- Write validation functions for email, phone, URL fields
- Write enrichment API integration code (Hunter.io, Clearbit, ZeroBounce)
- Draft data quality reports from provided statistics
- Write transformation logs
- Update MEMORY.md, DECISIONS.md, PROGRESS.md, SESSION_HANDOFF.md

## What Requires Human Approval

- Running any script against real client data
- Calling enrichment APIs with client's contact data
- Deleting or overwriting records (always make a backup first)
- Sharing a data deliverable with the client
- Extending retention of client data beyond project close

## Non-Negotiable Data Rules

1. **DPA required for PII.** Any data that includes names, email addresses, phone numbers, or any GDPR-relevant personal data requires a signed Data Processing Agreement before processing begins.

2. **Backup before transformation.** Never modify the original dataset. All transformations run on a copy.

3. **Transformation log required.** Every operation is documented: what was done, why, how many records affected.

4. **No client data in scripts committed to git.** Scripts use sample/synthetic data for testing. Real data is never committed.

5. **Data destruction after 30 days.** Unless client requests otherwise in writing, all client data is destroyed within 30 days of delivery confirmation.

6. **No commingling.** Client A's data is never in the same environment, folder, or process as Client B's data.

## Technical Standards

- Python 3.11+ with type annotations
- pandas for all tabular operations
- rapidfuzz for fuzzy string matching (deduplication)
- Zod-equivalent validation via pydantic (for API integrations)
- Unit tests for all cleaning functions using synthetic data
- Logging to transformation log, not stdout
