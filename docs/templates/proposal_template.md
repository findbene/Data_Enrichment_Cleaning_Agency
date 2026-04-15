# Proposal Template — Data Enrichment & Cleaning Agency

---

**DATA PROJECT PROPOSAL**

Prepared for: [Client Company Name]
Prepared by: [Firm Name]
Date: [Date]
Project Type: [Data Cleaning / Data Enrichment / Full Refresh]

---

## Project Overview

[Client Company] has requested a [project type] for a [contact / company / subscriber] dataset of approximately [X] records. This proposal outlines the scope, deliverables, timeline, and investment.

---

## Scope

**Input file:**
- Format: [CSV / XLSX / CRM export]
- Estimated record count: [X]
- Key fields: [email, first_name, last_name, company, title, phone]

**Services included:**
- [ ] Data audit (delivered before cleaning begins)
- [ ] Whitespace and case normalization
- [ ] Email format validation
- [ ] Phone number normalization
- [ ] Exact and fuzzy deduplication
- [ ] Email verification (ZeroBounce)
- [ ] Email discovery (Hunter.io)
- [ ] Company enrichment (Clearbit / Apollo)
- [ ] CRM-specific field formatting: [HubSpot / Salesforce / other]

**Out of scope:**
- [Anything not listed above]
- Real-time deliverability testing beyond ZeroBounce verification

---

## Deliverables

1. **Pre-processing audit report** — data quality assessment before cleaning begins
2. **Clean output file** — `{client_id}_clean_{date}.csv` — [X] expected records
3. **Transform log** — every operation applied with row counts
4. **Quality report** — before/after metrics (row count, email validity, duplicate rate)
5. **Review file** — flagged records (possible duplicates, validation errors) for client decision
6. **API log** (if enrichment) — all API calls, match rates, costs

---

## Timeline

| Milestone | Target Date |
|-----------|------------|
| DPA and scope agreement signed | [Date] |
| File received | [Date] |
| Audit report delivered | Within 24 hours of file receipt |
| Cleaning complete, output delivered | [Date — X business days from start] |
| Review file response deadline | 5 business days after delivery |

---

## Investment

| Item | Price |
|------|-------|
| Data cleaning — [X] records at $[Y]/record | $[Z] |
| Email verification — [X] records at $[Y]/record | $[Z] |
| Company enrichment — [X] records at $[Y]/record | $[Z] |
| CRM field formatting | $[Z] |
| **Total** | **$[Z]** |

**Payment:** Full payment due upon project kickoff (before file processing begins), or 50% upfront / 50% on delivery for projects > $1,000.

---

## Data Handling

Your data is handled according to our standard Data Processing Agreement:
- Stored in an isolated, access-controlled project directory
- Never committed to version control
- No third-party cloud storage without explicit written approval
- Deleted from our systems within 30 days of final delivery
- Enrichment APIs used: [list only DPA-approved services]

---

## Acceptance

To proceed:
1. Sign the attached Data Processing Agreement
2. Sign this proposal
3. Submit payment
4. Send the data file via [SFTP / secure link / method confirmed at call]

Proposal valid for 10 days from the date above.

---

**Accepted by [Firm Name]:**

Name: _______________________ Date: _______________________

**Accepted by [Client Company]:**

Name: _______________________ Title: _______________________ Date: _______________________
