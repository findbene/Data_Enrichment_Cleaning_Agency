# Startup Checklist — Data Enrichment & Cleaning Agency

## Daily Startup (5 minutes)

```
[ ] Read working_memory.md — what projects are active?
[ ] Check email/portal — any client messages? Any files received?
[ ] Check active project timelines — anything due in < 2 business days?
[ ] Check API usage — any enrichment APIs approaching monthly limits?
[ ] Confirm today's 3 priorities
```

## New Project Startup

When a new project is confirmed:

```
[ ] DPA signed and filed in /projects/{client_id}/legal/
[ ] Scope agreement signed — confirms: file format, record count estimate, fields to clean/enrich, delivery format, timeline, price
[ ] Project folder initialized:
    /projects/{client_id}/
        /raw/         ← client files, never modified
        /working/     ← in-progress files
        /output/      ← final delivery files
        /logs/        ← transform logs, quality reports
        /legal/       ← DPA, scope agreement
[ ] Run init_project.py to scaffold the folder
[ ] Confirm data receipt: client file received in /raw/, SHA-256 hash logged
[ ] Data audit queued (run before any transformation)
```

## Pre-Pipeline Checklist

Before running any pipeline on real client data:

```
[ ] Synthetic tests passing: pytest tests/ -v
[ ] All API keys loaded from .env (not hardcoded)
[ ] DPA confirms which enrichment APIs are approved for this client
[ ] Raw file backed up with timestamp: {filename}_raw_{timestamp}.csv
[ ] Audit report generated and shared with client
[ ] Client acknowledged audit (reply received or 24 hours elapsed)
[ ] Rate limiting configured for any enrichment APIs in use
[ ] Transform log file initialized: /projects/{client_id}/logs/transform_log_{date}.md
```

## Pre-Delivery Checklist

Before delivering output to client:

```
[ ] Clean output file present: {client_id}_clean_{date}.csv
[ ] Transform log complete — every operation documented
[ ] Quality report complete — before/after metrics
[ ] Review file generated (if applicable) — possible duplicates, validation errors
[ ] Output field names match client's CRM format (confirmed at kickoff)
[ ] Files compressed if > 10MB
[ ] Delivered via secure channel (confirmed at kickoff)
[ ] 30-day deletion date set in calendar
```
