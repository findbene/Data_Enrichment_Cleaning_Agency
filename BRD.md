# Business Requirements Document
# Data Enrichment & Cleaning Agency

---

## Business Objective

Generate $5,000 from first two cleaning/enrichment projects. Build a portfolio of 3 case studies demonstrating before/after data quality improvement. Establish data pipeline builds as the recurring revenue vehicle.

## Revenue Model

| Service | Price | Margin | Notes |
|---------|-------|--------|-------|
| Data Audit | $300–$500 | ~90% | 2–3 hours of work |
| Cleaning Project | $500–$3,000 | ~85% | Python + APIs |
| Enrichment Project | $1,000–$5,000 | ~70% | API costs are real |
| Pipeline Build | $2,500–$8,000 | ~80% | 15–40 hours |

## API Cost Structure (Per Enrichment Project)

- Hunter.io: $49/month (1,000 email searches); overage at $0.05/search
- ZeroBounce: $19.95/2,000 verifications; $0.008/verification pay-as-you-go
- Clearbit: $99/month (250 company enrichments); overage costs vary
- Apollo.io: $49/month (10,000 credits)

For a 1,000-record enrichment project with full stack: ~$80–$120 in API costs.
Margin at $1,000 project price: ~88%.

## Client Acquisition

- LinkedIn: Sales Ops, Marketing Ops, RevOps at Series A companies
- HubSpot and Salesforce community forums
- Direct referral from Lead Generation Agency clients (they need clean outbound lists)

## Risk Register

| Risk | Mitigation |
|------|------------|
| Enrichment APIs have lower hit rates than expected | State expected hit rates upfront (Hunter.io: 40–60%); price by record not by hit |
| Client disputes data quality after delivery | QA checklist + spot-check 20 records before delivery |
| GDPR violation from processing EU data | DPA required before processing any PII |
| Python script bugs corrupt data | Always backup raw; test on sample before full run |
