# Client Delivery Rules — Data Enrichment & Cleaning Agency

1. **DPA before data.** No client data is received without a signed Data Processing Agreement. This applies even if the client says "it's just a sample" or "it's anonymized." The DPA protects both parties.

2. **Audit before processing.** Every project begins with a data audit delivered to the client before transformation begins. Client must acknowledge the audit (reply confirming they've seen it) before the cleaning pipeline runs. This prevents "we expected more records" disputes.

3. **No silent deletions.** Records removed during cleaning are either (a) logged in the transform log with reason, or (b) placed in a `_review` file for client decision. We never silently delete data the client sent us.

4. **Transform log is mandatory.** Every delivery includes a human-readable transform log. The client can read exactly what we did to their data. This is non-negotiable.

5. **Quality report is mandatory.** Before/after metrics with every delivery. The client sees the improvement: row count before and after, duplicate rate, email validity rate, null reduction.

6. **Never modify originals.** The raw file the client sent is preserved and never altered. We work on copies.

7. **Timeline commitments:**
   - Standard cleaning project (< 10K records): 3–5 business days
   - Enrichment project (< 10K records): 5–7 business days
   - Large projects (10K–100K records): quote timeline at scoping
   - If we will miss the timeline: notify client 2 business days before deadline

8. **Delivery format matches client's CRM.** Confirm at project kickoff: what CRM or tool is the output going into? HubSpot, Salesforce, and other CRMs have specific field naming conventions. The output should be import-ready.

9. **Review files need a response within 5 business days.** When we deliver a `_review` file (possible duplicates, validation errors), the client has 5 business days to respond with their decisions. After 5 days with no response, we close the project with the review items excluded from the final output.

10. **Deletion confirmation sent at 30 days.** Client receives an email confirming all their data has been deleted from our systems 30 days after final delivery.
