# Daily Review — Data Enrichment & Cleaning Agency

## End of Day (10 minutes)

```
[ ] Update PROGRESS.md — project statuses current?
[ ] Any project due in < 2 business days? Is it on track?
    → If not: notify client now (before the deadline, not the day of)
[ ] Any enrichment API errors today? Investigate root cause before next run.
[ ] Check API usage against monthly limits:
    - Hunter.io: X / 1,000 used this month
    - ZeroBounce: X / 2,000 used this month
    - Apollo.io: X / 50 exports used this month
[ ] Any client messages unresponded to for > 8 hours? Respond now.
[ ] Any review files delivered where client response is overdue (> 5 business days)?
    → If yes: follow up with client
[ ] Tomorrow's priorities: write exactly 3
```

## Pipeline Run Log (After Each Run)

After every pipeline execution, log immediately:

```markdown
## Run: {client_id} — {date} — {step: audit / clean / enrich / output}

- Records in: X
- Records out: X
- Records flagged for review: X
- Errors encountered: [list or "none"]
- Time elapsed: X minutes
- API calls made: [service: X calls]
- Notes: [anything unexpected]
```

## Weekly Data Quality Check

Every Friday: review the quality reports from the week's deliveries.

- Is the email validity improvement consistent (> 15% improvement)?
- Is deduplication catching the expected rate (> 5% duplicate rate for most B2B lists)?
- Are validation errors following a pattern that should be automated?

If a pattern appears 3 times in a week: write it into the improve_loop as a hypothesis for next month.

## API Cost Tracking

Track API spend weekly:

| Service | Monthly Limit | Used This Month | Remaining | Est. EOMonth |
|---------|--------------|-----------------|-----------|-------------|
| Hunter.io | 1,000 | X | X | X |
| ZeroBounce | 2,000 | X | X | X |
| Apollo.io | 50 exports | X | X | X |

If any API is projected to run out before month end: notify current project clients of the constraint and plan accordingly or upgrade the plan.
