# CLAUDE.md — Offer 2: Data Enrichment

## Agent Context

When working on a data enrichment project, this context applies.

## Pre-Enrichment Requirement

Always confirm that cleaning has been run (or is in scope) before enrichment begins. Running enrichment on dirty data wastes API credits. If the client's file has not been cleaned, flag this and recommend cleaning first.

## API Sequence (Recommended Order)

1. Email verification (ZeroBounce) — before doing any other enrichment, remove confirmed-invalid emails. Don't enrich invalid contacts.
2. Email discovery (Hunter.io) — for records missing email
3. Company enrichment (Clearbit) — add company firmographics
4. Contact enrichment (Apollo.io) — add title, LinkedIn, phone
5. Address validation (Google Places) — add normalized address

Run in this order to avoid enriching records that are going to be invalid anyway.

## Rate Limiting (Required)

| API | Rate Limit | Implementation |
|-----|-----------|----------------|
| Hunter.io | 2 req/sec | `time.sleep(0.5)` between calls |
| ZeroBounce | 10 req/sec | `time.sleep(0.1)` between calls |
| Clearbit | 600 req/min | `time.sleep(0.1)` + monitor headers |
| Apollo.io | Check plan | Confirm at project start |
| Google Places | $200 credit/month | Monitor cost in API console |

## API Call Logging

Every call logged in `{client_id}_api_log_{date}.md`:

```markdown
| Timestamp | Service | Input (field: value) | Status | Result Summary |
|-----------|---------|---------------------|--------|----------------|
| 2024-01-15 09:32:11 | ZeroBounce | email: john@acme.com | 200 | valid |
| 2024-01-15 09:32:12 | ZeroBounce | email: jane@example | 200 | invalid |
```

## DPA Verification Rule

Before calling any API: confirm the service is listed in the client's DPA. If the client's DPA only lists Hunter.io and ZeroBounce, do not call Clearbit even if it would produce better results. Add it to the DPA first.

## Enrichment Result Columns

Add these columns to the output alongside original data (never overwrite original columns):

```
{field}_enriched         ← the enriched value
{field}_enrichment_source ← which API provided this
{field}_enrichment_confidence ← confidence score if available
enrichment_status        ← success / failed / skipped (invalid email)
```

Original columns are preserved. Client always has the before and after side by side.
