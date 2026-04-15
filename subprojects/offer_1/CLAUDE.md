# CLAUDE.md — Offer 1: Data Cleaning

## Agent Context

When working on a data cleaning project, this context applies.

## Pipeline Sequence

```
load_data → detect_encoding → audit_data → normalize_whitespace → 
normalize_case → normalize_phones → validate_emails → 
remove_empty_records → deduplicate_exact → deduplicate_fuzzy → 
validate_schema → generate_outputs
```

Never skip or reorder steps.

## Column Name Standardization

Before any processing, map client's column names to our standard schema:

| Standard Name | Common Aliases |
|--------------|---------------|
| email | Email, EMAIL, email_address, Email Address |
| first_name | First Name, firstname, given_name, fname |
| last_name | Last Name, lastname, surname, lname |
| company | Company, company_name, organization, org |
| title | Title, job_title, position, role |
| phone | Phone, phone_number, mobile, cell |
| linkedin_url | LinkedIn, linkedin, linkedin_profile |

If a column name doesn't match any alias: log it and ask client what it represents before including in output.

## Deduplication Thresholds

- Exact email match → remove (log count)
- Fuzzy score ≥ 85% on name+company → remove (log count)
- Fuzzy score 70–84% → move to review file with score

Never adjust thresholds without logging the change and reason.

## Review File Rules

- Include original values for all key fields (client needs to identify the record)
- Include the duplicate candidate (what it was matched against)
- Include the confidence score
- Include the reason for flagging (duplicate, validation error, null key fields)

## Output Naming

```
{client_id}_clean_{YYYY-MM-DD}.csv
{client_id}_review_{YYYY-MM-DD}.csv
{client_id}_transform_log_{YYYY-MM-DD}.md
{client_id}_quality_report_{YYYY-MM-DD}.md
```
