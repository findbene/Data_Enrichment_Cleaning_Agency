# Self-Improving Loop — Data Enrichment & Cleaning Agency

## Purpose

Each project reveals patterns in dirty data. The improve loop captures these patterns so future pipelines handle them automatically — reducing manual intervention and increasing throughput per hour.

## The Loop

```
PROJECT CLOSES
     ↓
PROJECT LOG — document data quality issues found, pipeline performance, client satisfaction
     ↓
MONTHLY EVALUATE — patterns across projects this month
     ↓
HYPOTHESIZE — one improvement to the pipeline or operations
     ↓
TEST — apply on synthetic data or next small project
     ↓
MEASURE — did quality improve? Did time-per-record decrease?
     ↓
CHANGELOG — document what changed and whether it worked
```

## Project Log Template

```markdown
## Project: {client_id} — {date}

**Project type:** Cleaning only / Enrichment / Both
**Record count:** {input} → {output after cleaning}
**Duplicate rate found:** X%
**Email validity rate before:** X% → after: X%
**Enrichment API used:** Hunter.io / ZeroBounce / etc.
**Pipeline run time:** X minutes
**Manual intervention needed:** Y/N — if yes, what?

**Data quality issues encountered (new ones):**
- [issue we hadn't seen before and had to handle manually]

**Time breakdown:**
- Pipeline setup: X min
- Pipeline run: X min
- QA review: X min
- Delivery prep: X min
- Total: X min

**What to automate next time:**
- [specific manual step that could be handled in code]

**Client satisfaction:** 1–5
**Any delivery issues:** Y/N — if yes, what?
```

## Monthly Evaluate

First Monday of the month:
1. Read all project logs from the past 30 days
2. List: what manual steps appeared more than once?
3. List: what data quality issues weren't handled by the pipeline?
4. List: which enrichment APIs provided the highest value?

## Hypothesis Examples

"Clients from HubSpot exports consistently have 'Company Name' in column 'organization' not 'company' — add HubSpot export auto-detection to the column mapper."

"ZeroBounce is flagging 8% of emails as 'catch-all' which we're passing through — add a 'catch-all' flag column so clients know these are unverified."

"Deduplication on email alone misses records where the same person has two email formats (first.last@ and flast@) at the same company — add name+company fuzzy match as a secondary dedup pass."

## Changelog

File: `/docs/self_improving_loop/pipeline_changelog.md`

```markdown
## Change: {date} — {what changed}

**Hypothesis:** [what problem we expected to solve]
**Implementation:** [what code changed]
**Tested on:** [synthetic data set or small project]
**Result:** [did it work? time saved? error rate reduced?]
**Status:** Merged / Reverted / Iterating
```
