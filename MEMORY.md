# Memory — Data Enrichment & Cleaning Agency

## Key Business Model Decisions

- Data Audit ($300–$500) is the entry point. Converts to full project at > 80%.
- DPA required before touching any PII — non-negotiable
- Per-record pricing scales better than hourly for large datasets
- Transformation log is the primary trust builder — clients want to know what was done to their data

## Technical Patterns

- rapidfuzz for deduplication — use cosine similarity, threshold > 85% for likely duplicates, > 95% for certain
- ZeroBounce for email validation before any outbound use
- Always backup raw data before any transformation
- pandas apply() is slow on large datasets — vectorize operations where possible

## Open Questions

- Should we offer a managed data pipeline (recurring monthly) vs. project-by-project?
- What's the right threshold for flagging records for human review vs. auto-fixing?
- Can we partner with HubSpot or Salesforce consultants for referrals?
