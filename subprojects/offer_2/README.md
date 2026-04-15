# Offer 2: Data Enrichment

## What This Is

Add missing or updated fields to a contact or company dataset using approved third-party enrichment APIs. Common use cases: discover email addresses, verify email deliverability, add company firmographics, fill in missing job titles.

## Who Buys This

- Sales teams building a target account list from company names and LinkedIn URLs — they need email addresses (Hunter.io)
- Marketing teams with a large subscriber list — they want to segment by company size, industry, or geography (Clearbit)
- RevOps teams with a contact list where 30%+ of emails are missing or unverified

## Enrichment Services Offered

| Service | What It Adds | API | Typical Match Rate |
|---------|-------------|-----|-------------------|
| Email discovery | Email addresses from name + domain | Hunter.io | 40–70% |
| Email verification | Valid / Invalid / Catch-all status | ZeroBounce | 95%+ coverage |
| Company firmographics | Industry, company size, HQ location, tech stack | Clearbit | 60–80% |
| Contact enrichment | Title, LinkedIn URL, phone | Apollo.io | 50–75% |
| Address validation | Standardized business address | Google Places | 70%+ |

Match rates vary by data quality. We report actual match rates in the quality report after the run — never promise a specific match rate upfront.

## What We Don't Do

- Scrape data from websites (legal risk — we use approved APIs only)
- Guarantee a specific match rate before seeing the data
- Enrich using any API not listed in the client's DPA

## Pricing

| Records | Price |
|---------|-------|
| < 1,000 | $0.15/record |
| 1,001–5,000 | $0.12/record |
| 5,001–20,000 | $0.10/record |

API costs passed through at cost + 20% handling.

## Timeline

5–7 business days (enrichment is slower than cleaning due to API rate limits and per-record processing).

## Upsell

Cleaning + Enrichment bundle is always better than standalone enrichment. Running enrichment on dirty data wastes API credits. "We should clean first, then enrich — it'll save you ~20% on API costs and improve match rate."
