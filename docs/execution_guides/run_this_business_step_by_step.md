# Run This Business Step by Step
# Data Enrichment & Cleaning Agency

---

## Why This Is a Tier B Business

Data cleaning is technically straightforward, but the sales cycle is longer than Tier A businesses. Companies with dirty data have often lived with it for years — they're not urgently searching for a cleaning service. The triggers are specific: CRM migration, new sales tool adoption, outbound campaign prep, investor due diligence.

Launch this once you understand your target clients from another service (the Lead Generation Agency is a natural feeder — outbound campaigns need clean, enriched contact data).

---

## Step 1: Define Your Python Environment and Toolset

Before your first client, build and test your core toolkit:

**Core Python stack:**
- `pandas` — all tabular data operations
- `rapidfuzz` — fuzzy string matching for deduplication
- `pydantic` — data validation and schema enforcement
- `requests` — enrichment API calls (Hunter.io, ZeroBounce, Clearbit)
- `openpyxl` — Excel file handling
- `python-dotenv` — API key management from .env file

**Build your standard pipeline template:**
1. Load raw file (CSV, Excel, or database connection)
2. Initial audit: shape, dtypes, null counts, duplicate counts
3. Apply cleaning rules (standardize, validate, deduplicate)
4. Apply enrichment (external API calls for missing data)
5. Output: cleaned file + transformation log + quality report

Test this pipeline against synthetic data before running it against anything real.

---

## Step 2: Build Two Sample Projects to Demonstrate Your Work

Before selling data cleaning, you need to show what clean looks like vs. dirty.

**Sample Project 1: Contact List Cleaning**
Create a synthetic dirty dataset (100 rows) with:
- Duplicate names with slight variations ("John Smith" vs. "Jon Smith")
- Mixed date formats ("01/15/2023" vs. "Jan 15, 2023" vs. "2023-01-15")
- Inconsistent phone formats (with/without country code, with/without dashes)
- Invalid email addresses (missing @, misspelled domains)
- Mixed case company names

Run your pipeline. Produce: clean CSV + transformation log + data quality report showing before/after statistics.

Publish this as a portfolio piece: "I cleaned a messy contact list using Python and pandas. Here's what I found and how I fixed it." Post with before/after screenshots.

**Sample Project 2: CRM Data Deduplication**
Create a synthetic Salesforce export with duplicate accounts (same company, different spellings, different owners). Use rapidfuzz to identify and merge duplicates with a confidence score threshold.

Produce: deduplicated CSV + duplicate resolution log (which records were merged and why).

---

## Step 3: Sign Up for Enrichment APIs

Your service value multiplies when you can add data, not just clean it.

**Essential enrichment tools:**
- **Hunter.io** — find email addresses for a name + domain
- **ZeroBounce** — verify email validity
- **Clearbit** — company firmographic data (revenue, headcount, industry, tech stack)
- **Apollo.io** — contact enrichment (title, phone, LinkedIn)
- **Google Places API** — address validation and normalization (for location data)

Set up accounts. Build wrappers for each API in Python. Test against synthetic data. Store all API keys in `.env` file — never in code.

---

## Step 4: Build Your Standard Deliverables

Every project produces three things. Build templates for all three:

**1. Transformation Log (CSV format)**

| timestamp | operation | field | records_affected | before_example | after_example |
|-----------|-----------|-------|-----------------|----------------|---------------|
| 2024-01-15 09:23:41 | standardize_phone | phone | 847 | "(555) 123-4567" | "+15551234567" |
| 2024-01-15 09:23:42 | remove_duplicates | all | 143 | "John Smith (×3)" | "John Smith (×1)" |

**2. Data Quality Report (Markdown or PDF)**
- Dataset overview: before and after row count, column count
- Issues found: by type (nulls, duplicates, format inconsistencies, invalid values)
- Changes made: what was fixed vs. what was flagged for client review
- Enrichment results: how many records were enriched, success rate
- Remaining issues: what couldn't be auto-fixed and why

**3. Clean Dataset (CSV)**
- Same schema as input (plus enrichment columns if applicable)
- All transformations applied
- No rows deleted without documentation in transformation log

---

## Step 5: Find Your First Clients

**Who to target:**

- Sales operations managers at companies using Salesforce or HubSpot — their CRM data is always messier than they want to admit
- Founders moving from spreadsheets to a CRM (Notion → HubSpot is a common moment of data chaos)
- Marketing managers who just took over a list of contacts from a departing colleague
- Lead generation agencies that need their outbound lists cleaned before uploading to Instantly

**Where to find them:**

- LinkedIn: Search "Salesforce admin," "HubSpot admin," "RevOps," "sales operations"
- CRM tool communities: HubSpot Community, Salesforce Trailblazer Community
- Indie Hackers: Founders building in public who mention their CRM is a mess

**Cold outreach angle:**

> "Hi [Name] — saw you mentioned your HubSpot import was getting messy. I help sales and marketing teams clean CRM and contact data using Python — deduplication, standardization, email verification. Usually takes a week and the ROI is immediate for any outbound work. Want to see a sample of what the before/after looks like?"

---

## Step 6: Run the Discovery Call

**Questions to ask:**
1. "Tell me about the data — what format is it in, how many records, what fields?"
2. "What's the main problem you're experiencing? Duplicates? Missing data? Wrong formats?"
3. "What do you need the data for after it's clean? CRM import? Outbound campaign? Analysis?"
4. "Does this data include personal information — names, emails, phone numbers?" (Determines DPA requirement)
5. "What's your timeline?"
6. "What's your budget range for this?"

**Before pricing on the call:** Request a sample of the data (first 50 rows, anonymized or dummy data is fine). You cannot price data cleaning without seeing what you're cleaning.

---

## Step 7: The Data Audit First

Always offer a Data Audit ($300–$500) before a full cleaning project.

**Why:**
- You understand the actual scope before committing to a fixed price
- The client gets a useful deliverable even if they don't proceed to cleaning
- The audit converts at > 80% to a full cleaning project

**What the audit includes:**
- Load data, generate basic quality statistics
- Identify: duplicate rate, null rate by field, format inconsistency rate, invalid value count
- Estimate: cleaning effort, enrichment potential
- Deliver: 1–2 page quality report with recommended fixes and effort estimate

Turnaround: 2 business days.

---

## Step 8: Deliver the Project

1. DPA signed (for any PII)
2. Client sends raw data via secure method (SFTP, encrypted Google Drive link, or direct transfer — never email)
3. Confirm receipt and begin
4. Back up raw data before any operation
5. Run cleaning pipeline
6. Generate transformation log and quality report
7. QA: spot-check 20 records from clean output vs. raw
8. Deliver: clean CSV + transformation log + quality report via same secure method
9. Client confirms receipt and reviews
10. Data destruction confirmation sent 30 days later (or immediately if client requests)

---

## Mistakes to Avoid

**Modifying the original file.** Always work on a copy. If something goes wrong in the pipeline, you need the original to recover from.

**Not getting a DPA for PII.** Email addresses, phone numbers, and names are personal data under GDPR. Processing them without a DPA is a legal exposure.

**Overpromising enrichment hit rates.** Hunter.io finds emails for ~40–60% of records. ZeroBounce validates ~70% as deliverable. Set these expectations before the project starts.

**Not documenting every transformation.** The client will ask "why was this record changed?" You need to be able to answer with a timestamp and a reason.

**Commingling client data.** Each client's data lives in its own isolated directory. Never mix files from multiple clients in the same Python script run.
