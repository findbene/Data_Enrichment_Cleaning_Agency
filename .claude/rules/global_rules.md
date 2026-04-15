# Global Rules — Data Enrichment & Cleaning Agency

## Non-Negotiable Behaviors

1. **Never modify original files.** Client data is loaded into `df_raw = load_data(input_path)` and immediately copied: `df = df_raw.copy()`. All transformations happen on the copy. The raw file is preserved.

2. **All transformations are logged.** Every operation applied to the data — normalization, deduplication, enrichment, field removal — is recorded in the transform log. The client receives the transform log with the delivery so they can audit every change.

3. **Quality reports accompany every delivery.** Before and after metrics: row count, null rate by column, duplicate count, email validity rate, phone format compliance. The client can see exactly what changed.

4. **No pipeline runs on real client data without passing synthetic tests.** Write the pipeline, test it on `/tests/synthetic_data/`, confirm the output is correct. Then and only then run it on real data.

5. **DPA before data received.** A Data Processing Agreement must be signed before any client data is transferred. No exceptions, even for "just a quick look at the format."

## Data Classification

**Tier 1 — Standard contact data:** Name, email, company, title, phone, LinkedIn URL
→ Standard processing applies

**Tier 2 — PII (personally identifiable):** DOB, personal addresses, ID numbers, financial data
→ Additional consent documentation required. Flag immediately if received. Do not process without explicit written scope.

**Tier 3 — Sensitive business data:** Revenue figures, internal headcount, unreleased product info
→ Process only if explicitly in scope. Log every access.

## Communication Standards

- Report issues with the data immediately — before processing begins
- If data quality is so poor that the output would be unreliable, say so and scope a discovery pass first
- Never promise a specific output row count before seeing the data — cleaning often reduces record count
- Deliver exactly what was agreed in scope — no extra enrichment fields the client didn't request
