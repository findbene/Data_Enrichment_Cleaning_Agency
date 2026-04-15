# Self-Improving Loop — Data Enrichment & Cleaning Agency

## Why This Matters

The pipeline you build for project 1 will be slower and less accurate than the one you have by project 20. The self-improving loop is the mechanism that makes this happen deliberately rather than accidentally.

Each project reveals new data quality patterns. The loop captures them, turns them into pipeline improvements, and compounds the efficiency over time.

## The Loop

```
PROJECT CLOSES
      ↓
PROJECT LOG — data quality issues found, pipeline performance, time breakdown
      ↓
MONTHLY EVALUATE — patterns across all projects this month
      ↓
HYPOTHESIZE — one specific pipeline or process improvement
      ↓
TEST — apply on synthetic data or next small project
      ↓
MEASURE — did time-per-record decrease? Did quality improve? Did review file get smaller?
      ↓
PIPELINE CHANGELOG — document what changed and result
      ↓
REPEAT
```

## What Improves Over Time

### Pipeline Coverage
New data quality patterns that aren't handled automatically today get added to the pipeline:
- New malformed email patterns (e.g., `name[at]company.com`)
- New phone formats (country-specific)
- New CRM-specific field conventions (different HubSpot export formats)
- New enrichment matching logic

### Deduplication Accuracy
The fuzzy matching threshold (currently: 85% = duplicate, 70–84% = review) gets tuned based on how clients are resolving the review files. If clients almost always confirm 80%+ matches as duplicates, lower the auto-remove threshold to 80%.

### Enrichment API Sequencing
Which API produces the best results for which data types? Track: match rate, accuracy, cost per successful match. Use the cheapest option that meets quality bar.

### Speed
Track time-per-record across projects. Identify bottlenecks: is the enrichment API the slow step? Is it the deduplication on large files? Each bottleneck has a potential optimization.

## Files

```
docs/self_improving_loop/
    overview.md                           ← this file
    project_logs/
        {year}/{client_id}.md             ← one log per project
    pipeline_changelog.md                 ← running changelog of pipeline changes
    dedup_threshold_log.md               ← history of threshold adjustments and rationale
    api_performance_log.md               ← API match rate and cost by service over time
```

## Monthly Review (First Monday)

1. Read all project logs from past 30 days
2. List: what manual steps appeared more than once?
3. List: which data quality issues weren't handled by the pipeline?
4. Form one hypothesis → test → log result
5. Update dedup threshold and API performance logs

## Goal

By project 25: the pipeline handles 95% of typical B2B contact list issues automatically. The review file is small. Manual intervention is the exception. Time-per-record is half what it was on project 1.
