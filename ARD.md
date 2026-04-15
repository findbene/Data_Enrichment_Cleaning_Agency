# Agency Architecture Document
# Data Enrichment & Cleaning Agency

---

## Engagement Architecture

```
ACQUIRE
  ↓
LinkedIn outreach to Sales Ops / Marketing Ops / RevOps
  ↓
QUALIFY
  ↓
[Discovery Call] → What data? How many records? What's the goal? PII?
Request sample (50 rows) for scope estimate
  ↓
AUDIT
  ↓
[Data Audit — $300–$500] → Quality report + effort estimate
  ↓
PROJECT
  ↓
DPA signed (if PII) → Project scoped and priced → 50% deposit
Backup raw → Run pipeline → Spot-check → Deliver
  ↓
CLOSE
  ↓
Client confirms delivery → Final invoice → Data destruction in 30 days
Pipeline build offer (if recurring need)
```

---

## Data Architecture (Security)

```
Client data
    ↓
Secure transfer (SFTP or encrypted drive — never email)
    ↓
projects/{client_id}/
    ├── raw/         (original files — never modified)
    ├── working/     (intermediate pipeline outputs)
    ├── output/      (clean deliverables)
    └── logs/        (transformation logs, audit logs)
    ↓
Delivered to client via secure method
    ↓
Destroyed 30 days after delivery confirmation
```

---

## Pipeline Architecture

```
Input file
    ↓
[Load] → pandas DataFrame
    ↓
[Audit] → null counts, dupe rate, type analysis
    ↓
[Clean] → standardize → deduplicate → validate → flag
    ↓
[Enrich] → API calls → append new columns
    ↓
[Output] → clean CSV + transformation log + quality report
    ↓
[QA] → spot-check 20 records manually
    ↓
Delivery
```

---

## Capacity Architecture

- 1 small project (< 5,000 records): 1–2 days
- 1 medium project (5,000–25,000 records): 3–5 days
- 1 large project (25,000–100,000 records): 1–2 weeks
- Maximum concurrent projects: 2–3 depending on size
- At > 3 concurrent projects: hire a Python contractor for pipeline execution
