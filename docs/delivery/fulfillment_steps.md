# Fulfillment Steps — Data Enrichment & Cleaning Agency

## Standard Project Flow

### Phase 1: Intake (Day 1)

1. **DPA signed** — filed in `/projects/{client_id}/legal/dpa_signed.pdf`
2. **Scope agreement signed** — confirms: service type, fields in scope, estimated record count, delivery format, timeline, price
3. **File received** — saved to `/projects/{client_id}/raw/{filename}_raw_{timestamp}.csv`
   - Log SHA-256 hash of the file on receipt — proof of original state
   - Confirm receipt to client
4. **Project folder scaffolded:**
   ```
   /projects/{client_id}/
       /raw/        ← original file, never touched
       /working/    ← in-progress files
       /output/     ← final delivery files
       /logs/       ← transform logs, quality reports, API logs
       /legal/      ← DPA, scope agreement
   ```
5. **Encoding detection** — detect file encoding before any pandas operation
6. **Initial load and audit** — run audit pass within 4 hours of receipt

---

### Phase 2: Audit (Day 1–2)

Run and deliver the data audit to the client before any transformation.

Audit output includes:
- Total row count
- Column names and inferred data types
- Null rate per column (% of rows with null value)
- Estimated duplicate rate (exact email match)
- Estimated email format validity rate
- Sample of 5 most common malformed values per column
- Encoding detected
- Estimated project complexity

**Deliver audit to client.** Client acknowledges before cleaning begins. If the data quality is dramatically worse than expected, flag it immediately and discuss whether the scope needs to change.

---

### Phase 3: Clean (Days 2–4)

Run in order:

1. **Whitespace strip** — all string columns
2. **Case normalization** — email → lowercase, name → title case, company → title case
3. **Phone normalization** — strip non-numeric, apply E.164 format where country code available
4. **Email format validation** — regex check; flag malformed to review file, don't delete
5. **Empty record removal** — remove only if ALL key fields (name, email, company) are null
6. **Exact deduplication** — deduplicate on email (or phone if no email column); log count removed
7. **Fuzzy deduplication** — rapidfuzz on name+company; threshold 85 = duplicate (remove), threshold 70–84 = flag to review file

Log every operation: operation name, rows affected, rows sent to review file.

---

### Phase 4: Enrich (Days 3–5, when in scope)

Run enrichment after cleaning — never before (avoids wasting API credits on invalids/duplicates).

For each approved API:
- Implement rate limiting (Hunter.io: 2 req/sec; ZeroBounce: 10 req/sec)
- Cache responses locally during project
- Log every call: timestamp, input, result, API cost if metered
- Handle failures gracefully: mark `enrichment_status = failed`, continue pipeline

**Email verification (ZeroBounce):**
- Valid → keep
- Invalid → move to review file
- Catch-all → flag column `email_catchall = True`, keep in output (client decides)
- Unknown → flag `email_verification_status = unknown`

---

### Phase 5: Output (Day 4–7)

Produce and QA the output before delivery:

1. **Clean output file:** `{client_id}_clean_{date}.csv` — cleaned and enriched records
2. **Review file:** `{client_id}_review_{date}.csv` — flagged records needing client decision
3. **Transform log:** `{client_id}_transform_log_{date}.md` — every operation, rows affected
4. **Quality report:** `{client_id}_quality_report_{date}.md` — before/after metrics table
5. **API log:** `{client_id}_api_log_{date}.md` — if enrichment was run

**QA check before delivery:**
- Row count makes sense (cleaned < raw count by no more than 30% without explanation)
- No null email column in clean output (all valid emails present)
- Field names match the client's CRM format (confirmed at kickoff)
- No client PII fields included in output that weren't in scope

**Deliver via client's preferred secure channel.**
Confirm delivery with email: "Your cleaned file is ready. [Delivery summary: X records delivered, Y flagged for review, transform log and quality report included.] Please let us know if you have questions."
