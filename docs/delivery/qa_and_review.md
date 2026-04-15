# QA and Review — Data Enrichment & Cleaning Agency

## Pre-Delivery QA Checklist

Run before every delivery. No skipping.

### Output File Quality

```
[ ] Clean output file exists and opens without errors
[ ] Row count is reasonable:
    - Not more than raw count (cleaning never adds records)
    - Not less than 70% of raw count without documented reason
[ ] No accidental column duplication
[ ] No index columns included (unnamed: 0)
[ ] Email column contains only valid format emails (no nulls unless record had no email originally)
[ ] Field names match client's confirmed CRM format
[ ] No encoding errors — special characters render correctly (run a spot-check)
[ ] No internal notes, file paths, or temporary columns in the output
```

### Review File

```
[ ] Review file exists if any records were flagged
[ ] Review file contains clear flag reason column (duplicate_confidence, invalid_email, validation_error, etc.)
[ ] Review file includes original row values — client can identify the record
[ ] Review file instructions included: "Please review these records and reply with your decision on each."
```

### Transform Log

```
[ ] Every operation listed with rows affected
[ ] Exact deduplication: count of records removed
[ ] Fuzzy deduplication: count moved to review vs. count removed
[ ] Email validation: count valid, invalid (removed/flagged), catch-all (flagged)
[ ] Any errors during pipeline: logged with reason
[ ] API calls (if enrichment): total calls, match rate, failure count
```

### Quality Report

```
[ ] Before metrics: row count, null rate per key column, duplicate rate, email validity rate
[ ] After metrics: same fields, showing improvement (or explaining where improvement was limited)
[ ] Summary statement: "X records delivered clean. Y records flagged for review. Z records removed (documented in transform log)."
```

---

## Spot-Check Protocol (Before Every Delivery)

Open the clean output file and manually spot-check 20 records:

1. Pick 5 records from the top, 5 from the middle, 5 from the bottom, 5 from the review file
2. For each: does the data look correct? Any garbled characters? Any obviously wrong values?
3. Check 3 emails by hand: are they in valid format? Does the domain look real?
4. Check 3 phone numbers: are they in the correct format for the country?

If the spot-check reveals a systematic error: stop. Do not deliver. Identify the root cause, fix the pipeline, rerun, re-QA.

---

## Review File Resolution Process

When a review file is delivered:

1. Client has 5 business days to respond
2. If no response in 5 days: send one reminder email
3. If no response after 3 more days: close project with review items excluded from final output
4. When client responds: apply their decisions and send final output
5. Log decisions in transform log: "Client decided: [action] on [X] records from review file"
