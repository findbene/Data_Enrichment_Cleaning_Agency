# Pricing Model — Data Enrichment & Cleaning Agency

## Core Pricing

### Data Cleaning (no enrichment)

| Record Count | Price |
|-------------|-------|
| < 500 | $500 minimum flat fee |
| 500–2,000 | $500–$800 flat fee |
| 2,001–10,000 | $0.08–$0.10/record |
| 10,001–50,000 | $0.06–$0.08/record |
| 50,001+ | Quote — custom |

Price decreases with volume because setup cost amortizes across more records.

### Email Enrichment / Verification (ZeroBounce + Hunter.io)

| Record Count | Price |
|-------------|-------|
| < 1,000 | $0.15/record |
| 1,001–5,000 | $0.12/record |
| 5,001–20,000 | $0.10/record |
| 20,001+ | Quote |

API costs passed through at cost + 20% handling (e.g., ZeroBounce at $0.01/verification → client pays $0.012/verification in the enrichment fee).

### Company Firmographic Enrichment (Clearbit / Apollo)

| Record Count | Price |
|-------------|-------|
| < 500 | $0.30/record |
| 500–2,000 | $0.25/record |
| 2,001+ | $0.20/record |

### Full Refresh (Clean + Enrich)

Bundled rate: cleaning price + enrichment price × 0.85 (15% bundle discount).

### Audit Pass (Large Unknown-Quality Files)

Flat fee: $200–$500. Recommended before committing to a cleaning project on a large file with unknown quality. If client proceeds with cleaning, the audit fee is credited against the project total.

---

## Rush Premium

Standard timeline: 3–7 business days depending on project type.
Rush (< 3 business days): +50% of base price.
Next-day delivery on projects < 5K records: +100%. Only offered when capacity allows.

---

## Pricing Factors

**Increases price:**
- Mixed formats in a single file (some rows CSV, some not — requires preprocessing)
- Encoding issues (Latin-1, Windows-1252 — adds cleaning overhead)
- No consistent key field (no email column, no phone — limits deduplication)
- Multiple files that need to be merged before cleaning
- Very low initial data quality (> 50% null rate on key fields)

**Decreases price:**
- Clean, well-structured file with clear headers
- Repeat client (5% discount on 3rd project and beyond)
- Monthly retainer (10% discount on per-record rate)

---

## Monthly Retainer Option

For clients with recurring data refresh needs (quarterly outbound list refresh, monthly CRM hygiene):

- Commit to a minimum monthly volume (e.g., 5,000 records/month)
- 10% discount on per-record rate
- Priority processing (no queue)
- No per-project setup overhead — pipeline already built for their data format

Target: convert first-project clients to retainer if they have recurring data needs. Ask directly: "Is this a one-time project or something you'd need quarterly?"

---

## Revenue Targets

| Milestone | Target |
|-----------|--------|
| First project closed | Week 2–3 |
| Month 1 revenue | $1,000–$2,000 |
| Month 3 revenue | $3,000–$5,000 |
| Month 6 revenue | $5,000–$8,000 (with 1–2 retainer clients) |
