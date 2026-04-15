# Decisions Log — Data Enrichment & Cleaning Agency

## Decision 1: Data Audit as Entry Point

**Decided:** Always offer Data Audit ($300–$500) before quoting a full cleaning project.

**Reasoning:** Cannot price data cleaning accurately without seeing the data. The audit is both a revenue line and a scoping tool. It eliminates the risk of underpricing a complex cleaning job.

## Decision 2: DPA Required for PII

**Decided:** Any dataset containing personal data (names, emails, phones) requires a signed Data Processing Agreement before processing begins.

**Reasoning:** GDPR and CCPA require a legal basis for processing personal data. A DPA establishes the terms of that processing and protects both parties.

## Decision 3: Transformation Log is Mandatory

**Decided:** Every cleaning project produces a timestamped transformation log documenting every operation.

**Reasoning:** Clients need auditability. "What happened to my data?" must be answerable with a specific log entry. The transformation log is the accountability layer.

## Decision 4: No Original File Modification

**Decided:** Never modify the raw input file. Always work on a copy.

**Reasoning:** If the pipeline produces unexpected results, the original must be available for recovery. The backup is cheap insurance.

## Decision 5: Per-Record Pricing for Large Projects

**Decided:** For datasets > 5,000 records, price per record ($0.10–$0.50 depending on complexity) rather than hourly.

**Reasoning:** Per-record pricing scales naturally with scope. Hourly creates uncertainty for clients. Per-record is transparent and easy to estimate.
