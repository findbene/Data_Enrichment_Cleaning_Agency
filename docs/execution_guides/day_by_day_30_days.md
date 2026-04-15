# Day-by-Day: First 30 Days — Data Enrichment & Cleaning Agency

## Goal

By Day 30: first paid project delivered. First payment received. At least 3 qualified prospects in active conversation.

---

## Week 1: Build and Test (Days 1–7)

### Day 1 — Stack Setup
- Install Python 3.11, pandas, rapidfuzz, pydantic, requests, openpyxl, python-dotenv
- Set up virtual environment
- Sign up for API free tiers: Hunter.io (25 searches/month), ZeroBounce (100/month), Apollo.io (50 exports)
- Create `.env` file with API keys — add `.env` to `.gitignore`
- Create project folder structure: `/projects/`, `/tests/`, `/tooling/`

### Day 2 — Pipeline v1
- Write the standard pipeline template (load → audit → clean → output)
- Functions: load_data, audit_data, normalize_emails, normalize_phones, deduplicate_exact, deduplicate_fuzzy, validate_schema, save_output
- Write transform log generator

### Day 3 — Synthetic Test Data
- Generate synthetic test data in `tests/synthetic_data/`:
  - `clean_sample.csv` — 200 clean records
  - `dirty_sample.csv` — 200 records with nulls, duplicates, malformed emails, encoding issues
  - `pii_sample.csv` — 50 records with DOB and SSN to test PII detection
- Write pytest tests for all pipeline functions
- Run `pytest tests/ -v` — all tests must pass before touching real data

### Day 4 — Portfolio Asset
- Apply the pipeline to `dirty_sample.csv`
- Generate the full deliverable set: clean output, transform log, quality report
- This is your proof of work — show it on discovery calls

### Day 5 — Legal Templates
- Draft DPA template (see templates directory)
- Draft scope agreement template
- These need to be signed before every project

### Day 6–7 — Outreach Prep
- Build ICP target list: 50 RevOps Managers, Sales Ops Leads, VP Sales at B2B SaaS (10–200 employees)
- Sources: LinkedIn, Crunchbase, AngelList
- Begin outreach: 10 connection requests with personalized notes (use outreach_sequences.md)

---

## Week 2: First Conversations (Days 8–14)

### Days 8–10
- Continue outreach: 10 messages per day
- Follow up on accepted connections with Message 2
- Post LinkedIn content post #1: data quality insight

### Day 11 — First Discovery Call (likely)
- Run per `discovery_call_script.md`
- Send DPA and scope agreement within 2 hours

### Days 12–14
- Follow up on any proposals outstanding
- Post LinkedIn content post #2
- Continue outreach

---

## Week 3: First Project (Days 15–21)

### Day 15 — Project Kickoff (if first client signs)
- DPA signed, scope signed, payment received
- File received and logged in `/projects/{client_id}/raw/`
- Encoding detected, initial audit run

### Day 16 — Audit Delivery
- Audit report delivered to client within 24 hours
- Client acknowledges

### Days 17–19 — Cleaning and Enrichment
- Pipeline runs on real data
- All operations logged in transform log
- Review file generated
- QA checklist completed

### Day 20 — Delivery
- Clean output, transform log, quality report, review file delivered
- Client notified, review file instructions included

### Day 21
- If no first client yet: expand outreach to cold email (use outreach_sequences.md)
- Post LinkedIn content post #3

---

## Week 4: Delivery or Close (Days 22–30)

### Days 22–24 — Review Resolution
- Client responds to review file (if applicable)
- Final output delivered incorporating client decisions

### Days 25–27 — Payment and Reflection
- Final payment received (if 50/50 split)
- Run improve_loop for this project
- Log project: data quality issues found, time breakdown, pipeline performance

### Days 28–30 — Month-End Review
- Revenue closed: $______
- Pipeline: $______
- Active conversations: X
- What's the conversion rate from outreach to discovery call? From discovery to proposal?
- Set Month 2 target: 2 concurrent projects, $3,000 in revenue

---

## Day 30 Checkpoint

If no project closed by Day 30:
- Root cause: outreach volume? ICP wrong? Discovery calls not converting?
- If outreach is generating calls but calls aren't converting: price too high? Not clear on value?
- If outreach is generating 0 calls: message isn't resonating. Change the hook (see Week 3 LinkedIn post as proof of concept — if it got engagement, use that topic as your outreach hook).
