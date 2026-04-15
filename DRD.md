# Deliverable Requirements Document
# Data Enrichment & Cleaning Agency

---

## Deliverable 1: Clean Dataset (CSV)

### Format

- Same column schema as input (plus enrichment columns if applicable)
- All transformations applied per agreed rules
- UTF-8 encoding
- No BOM header
- First row: column headers
- Filename: `{client}_{dataset_name}_clean_{YYYYMMDD}.csv`

### Quality Standards

- Spot-check 20 random records against raw: all transformations applied correctly
- Spot-check 5 records from each category of transformation (deduplication, standardization, validation)
- No records deleted without documentation in transformation log
- Null handling: consistent with rules agreed at project start

---

## Deliverable 2: Transformation Log (CSV)

Every operation is documented. No exceptions.

### Format

| timestamp | operation | field | records_affected | before_example | after_example | notes |
|-----------|-----------|-------|-----------------|----------------|---------------|-------|

### Required Entries

- Every deduplication action (merged records + which was kept)
- Every format standardization (field, count of records changed, before/after example)
- Every validation removal (field, count removed, reason)
- Every null handling decision (field, count, action taken: flagged/removed/imputed)
- Every enrichment operation (source, hit rate, count enriched)
- Any records flagged for human review (and why)

---

## Deliverable 3: Data Quality Report

Before/after statistics in readable format.

### Required Sections

1. **Dataset Overview**
   - Raw: [X] rows, [Y] columns
   - Clean: [X] rows, [Y] columns
   - Net change: [X] rows removed/added

2. **Issues Found (Before)**
   - Duplicate rate: X%
   - Null rate by field (table)
   - Format inconsistency rate by field
   - Invalid value count by field

3. **Changes Made**
   - Deduplication: X records merged, X records removed
   - Standardization: X records updated across Y fields
   - Validation: X records removed (breakdown by reason)
   - Enrichment: X/Y records enriched (X% hit rate)

4. **Remaining Issues**
   - Issues that were flagged but not auto-fixed (require human decision)
   - Issues outside agreed scope

5. **Recommendations**
   - Data quality improvements for future data collection
   - Pipeline automation potential

---

## Deliverable Standards

- Delivered via secure method (SFTP, encrypted Google Drive, or direct transfer — not email)
- Delivered with a brief delivery summary email: what was done, key statistics, any issues encountered
- Backup of raw data retained by us for 30 days post-delivery (then destroyed)
- Client confirmation of receipt required before project is closed
