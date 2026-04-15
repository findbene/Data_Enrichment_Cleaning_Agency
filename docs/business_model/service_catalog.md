# Service Catalog — Data Enrichment & Cleaning Agency

## Service 1: Data Cleaning

**What it is:**
Standardize, normalize, deduplicate, and validate a contact or company dataset. Remove invalid records, fix formatting, flag possible duplicates for review.

**What's included:**
- Data audit (before-state report)
- Whitespace and case normalization
- Email format validation
- Phone number normalization (E.164 format)
- Deduplication (exact match + fuzzy match with threshold-based review file)
- Transform log
- Quality report (before/after metrics)
- Review file for flagged records (client decides)

**What's not included:**
- Email deliverability verification (requires ZeroBounce — add-on)
- Contact enrichment (title, company data — separate service)

**Pricing:**
- Fixed fee for small projects (< 2K records): $500–$1,000
- Per-record for larger projects: $0.05–$0.10/record (decreases with volume)
- Audit-only pass (for unknown-quality large files): $200–$500 flat

**Timeline:** 3–5 business days

---

## Service 2: Data Enrichment

**What it is:**
Add missing or update existing fields using third-party enrichment APIs. Common enrichments: email discovery (Hunter.io), email verification (ZeroBounce), company firmographics (Clearbit), contact data (Apollo.io).

**What's included:**
- Field mapping (what you have vs. what we can add)
- Enrichment via approved APIs (as specified in DPA)
- API call log
- Enrichment match rate report (what % of records got enrichment data)
- Transform log and quality report

**What's not included:**
- Data cleaning (sold separately, but recommended to clean before enriching)
- Enrichment APIs not listed in the DPA

**Pricing:**
- $0.10–$0.25/record depending on enrichment depth and API costs
- API costs are passed through at cost + 20% handling

**Timeline:** 5–7 business days

---

## Service 3: Full Data Refresh (Clean + Enrich)

**What it is:**
Combined cleaning and enrichment. The recommended option for clients with a list that needs both quality improvement and data gaps filled.

**Process:**
1. Audit
2. Clean (standardize, deduplicate, validate)
3. Enrich clean records (no wasted API credits on duplicates or invalids)
4. Final output + all supporting logs

**Pricing:**
- $0.15–$0.35/record (bundled rate, slightly below buying cleaning and enrichment separately)

**Timeline:** 5–7 business days

---

## Add-Ons

| Service | Price |
|---------|-------|
| Rush delivery (< 3 business days) | +50% of base |
| CRM-specific formatting (HubSpot, Salesforce, etc.) | $100–$300 flat |
| Suppression list management (merge, dedup against suppression) | $100 flat per list |
| Monthly data refresh retainer | Custom — quote based on volume and frequency |
| Large file audit pass (before committing to a project) | $200–$500 |
