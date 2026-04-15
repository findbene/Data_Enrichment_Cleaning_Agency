---
name: Approved Patterns
description: Data handling and pipeline patterns confirmed to work — use these by default
type: feedback
---

# Approved Patterns — Data Enrichment & Cleaning Agency

## Pipeline Patterns

**Pattern: Audit-before-transform.**
Always run the audit pass and share results with the client before running any cleaning. This prevents disputes: "You deleted our records." → "Here's the audit showing those records were already null/duplicate before we touched anything."

**Pattern: Soft-delete flagging, not hard deletion.**
Never delete a record from the client's file without logging it or flagging it for client review. Clients sometimes want records back. The review file is the safety valve.

**Pattern: Work on a copy, preserve the raw.**
`df = df_raw.copy()` on line 2 of every pipeline, always. The client's original file in `/raw/` is never touched after receipt.

**Pattern: Synthetic tests before real data.**
Write the pipeline, run it on synthetic data in `tests/synthetic_data/`, confirm the output is correct. This has caught encoding errors, column name mismatches, and edge cases before they affected real projects.

**Pattern: Log every API call.**
Service, timestamp, input sent, result received. When an API call produces a wrong result 3 weeks later, the log shows exactly what was sent and what was returned. Essential for debugging.

## Client Communication Patterns

**Pattern: DPA before any data is received.**
No exceptions. Even "just a sample." The DPA is what protects both parties if something goes wrong.

**Pattern: Confirm CRM format at kickoff.**
"Where is this data going — HubSpot, Salesforce, other?" before starting. The output field names differ by platform. Deliver HubSpot-ready output to a Salesforce client and the import fails.

**Pattern: Estimate-before-pricing on large or unknown files.**
For files > 10K records or with unknown quality, charge a small audit fee first ($200–$500). The audit determines actual scope. This prevents under-pricing on a 50K record disaster-file.

## Business Patterns

**Pattern: Per-record pricing on volume, fixed fee on small projects.**
Fixed fee works for < 2K records where setup cost dominates. Per-record pricing works above that — it scales with actual work and makes quoting simple.

**Pattern: Specialize in one enrichment type or vertical.**
Clients who need RevOps data enrichment repeatedly (SaaS companies building outbound pipelines) are better clients than one-off list cleaners. Specialization enables higher prices and faster execution.
