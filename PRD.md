# Product Requirements Document
# Data Enrichment & Cleaning Agency

---

## Service 1: Data Audit — $300–$500

**What It Is:** A quality analysis of the client's dataset before committing to a cleaning project. Produces a report identifying issues and estimating the effort to fix them.

**Input:** Raw dataset (CSV, Excel, database export — up to 50,000 records)

**Output:**
- Data quality report: null rate by field, duplicate rate, format inconsistency rate, invalid value count
- Issue categorization: standardization, deduplication, validation, enrichment opportunity
- Effort estimate: recommended cleaning approach + estimated cost for full project

**Timeline:** 2 business days

**Conversion:** Data Audit converts to full cleaning project at > 80%. Price credited toward full project.

---

## Service 2: Data Cleaning Project — $500–$3,000

**What It Is:** End-to-end data cleaning: deduplication, standardization, validation, anomaly removal.

**Pricing by record count:**
- < 1,000 records: $500–$800
- 1,000–10,000 records: $800–$1,500
- 10,000–50,000 records: $1,500–$3,000

**Deliverables:**
1. Clean dataset (CSV, same schema as input)
2. Transformation log (timestamped, every operation documented)
3. Data quality report (before/after statistics)

**Cleaning operations performed (as applicable):**
- Deduplication (exact + fuzzy matching)
- Date format standardization
- Phone number normalization (E.164 format)
- Email validation and correction
- Address standardization
- Case normalization
- Null handling (flag vs. remove vs. impute depending on rules agreed with client)
- Outlier detection and flagging

---

## Service 3: Data Enrichment Project — $1,000–$5,000

**What It Is:** Adding missing data to an existing dataset using enrichment APIs.

**Common enrichment types:**
- Email address discovery (Hunter.io: ~40–60% hit rate)
- Email verification (ZeroBounce: valid/invalid/risky status)
- Company firmographics (Clearbit: revenue range, headcount, industry, tech stack)
- Contact enrichment (Apollo.io: title, phone, LinkedIn URL)

**Deliverables:**
1. Enriched dataset with new columns
2. Enrichment summary: hit rate per source, verification statistics
3. Transformation log

**Pricing by record and enrichment type:**
- Email discovery: $0.15–$0.25/record
- Email verification: $0.05–$0.10/record
- Firmographic enrichment: $0.20–$0.40/record
- Full enrichment (all types): $0.50–$0.80/record

---

## Service 4: Data Pipeline Build — $2,500–$8,000

**What It Is:** A repeatable Python pipeline that automates the cleaning and enrichment process for ongoing use.

**For:** Clients who receive regular data exports and need to run the same cleaning process weekly or monthly.

**Deliverables:**
1. Python pipeline scripts (documented, with test suite)
2. Configuration file (rules file the client can adjust without Python knowledge)
3. Deployment guide (how to run locally or on a schedule)
4. Sample outputs and transformation log examples

**Maintenance:** Available as a retainer ($500–$1,000/month) for ongoing support and updates.

---

## Non-Negotiable Quality Standards

1. Backup of raw data before any transformation — always
2. Transformation log for every operation — every project
3. DPA required for any PII (names, emails, phones) — before any processing
4. Verification before delivery: spot-check 20 records from clean output vs. raw
5. No permanent deletion without client written approval — flag records instead of deleting
