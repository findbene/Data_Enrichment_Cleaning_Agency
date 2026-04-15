# Data Enrichment & Cleaning Agency

**Tier: B — Launch After First Revenue**
**Revenue Target: $5K from first two projects**

---

## What This Business Does

We take raw, messy, or incomplete data and turn it into clean, enriched, analysis-ready datasets. Clients send us spreadsheets, CSVs, CRM exports, or database dumps. We return structured, verified, deduplicated, and enriched data with full documentation of what was done and why.

This is a data services firm, not a software product. The primary tools are Python, pandas, and enrichment APIs (Hunter.io, Clearbit, ZeroBounce). The primary output is a clean CSV or database-ready dataset, a transformation log, and a data quality report.

---

## Target Clients

- Sales teams with messy CRM data (duplicates, missing fields, outdated contacts)
- Marketing teams with un-enriched prospect lists (company name only, no email or phone)
- Operations teams with legacy data exports from deprecated systems
- Founders importing data into a new tool (HubSpot, Salesforce) who need it clean first
- B2B companies running outbound campaigns who need verified, enriched contact data

**Minimum viable client:** Has structured or semi-structured data (CSV, Excel, database export), a clear description of what "clean" means for them, and budget ($500–$5,000 per project).

---

## Main Offers

| Offer | Price | Deliverable |
|-------|-------|-------------|
| Data Audit Report | $300–$500 | Data quality analysis: issues found, recommended fixes, effort estimate |
| Data Cleaning Project | $500–$3,000 | Clean, deduplicated, validated dataset + transformation log |
| Data Enrichment Project | $1,000–$5,000 | Enriched dataset + verification report (email, company data, firmographics) |
| Data Pipeline Build | $2,500–$8,000 | Repeatable Python pipeline for ongoing cleaning and enrichment |

---

## Non-Negotiables

1. **Data Processing Agreement (DPA) required** for any PII or GDPR-relevant data
2. **No data stored beyond project duration** — destroyed within 30 days of delivery unless client requests otherwise in writing
3. **All enrichment from reputable sources only** — Hunter.io, Clearbit, ZeroBounce, Apollo.io
4. **Transformation log required** — every change documented so client understands what was done
5. **No commingling of client data** — each client's data in isolated storage

---

## Repo Map

```
Data_Enrichment_Cleaning_Agency/
├── README.md                    ← You are here
├── CLAUDE.md                    ← Operating instructions
├── PRD.md, BRD.md, TRD.md, DRD.md, ARD.md
├── MEMORY.md, DECISIONS.md, PROGRESS.md, SESSION_HANDOFF.md
├── .claude/                     ← Control plane
└── docs/
    ├── business_model/          ← ICP, pricing, positioning
    ├── operations/              ← Playbooks, SOPs
    ├── sales/                   ← Outreach, discovery, proposals
    ├── delivery/                ← Cleaning workflow, QA, reporting
    ├── finance/                 ← Pricing model
    ├── self_improving_loop/     ← Quality improvement system
    ├── templates/               ← Project templates, DPA
    └── execution_guides/        ← Step-by-step founder guides
```
