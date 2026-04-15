---
name: Anti-Patterns
description: Patterns that cause problems — avoid regardless of client pressure
type: feedback
---

# Anti-Patterns — Data Enrichment & Cleaning Agency

## Data Handling Anti-Patterns

**Anti-pattern: Modifying the original file.**
There is no recovery if the original is corrupted. Always load into a copy. The raw file is untouchable after receipt.

**Anti-pattern: Using unapproved enrichment APIs.**
The DPA specifies which services can receive client data. Using a service not in the DPA — even if it would produce better results — is a privacy and legal violation. Add it to the DPA first or don't use it.

**Anti-pattern: Silently deleting possible duplicates.**
The pipeline flags possible duplicates (fuzzy match 70–85%) in a review file. The client decides what to keep. Silently deleting a record that turns out to be the client's most important prospect is a disaster.

**Anti-pattern: Skipping the synthetic test phase.**
"It worked on the last project, I'll just run it on the real data." Column names differ between clients. Encodings differ. Running untested pipeline changes on real client data and corrupting 10K records is unrecoverable.

**Anti-pattern: Storing client data in cloud without written approval.**
Dropbox, Google Drive, any shared or personal cloud — not without explicit DPA language approving it. Client data is sensitive. It stays local until delivered, then deleted.

## Pipeline Anti-Patterns

**Anti-pattern: Running enrichment APIs before cleaning.**
Enrichment on dirty data wastes API credits. Clean and deduplicate first, then enrich. This can reduce API calls by 20–40% on typical lists (removing duplicates before paying per-enrichment-record).

**Anti-pattern: Stopping the pipeline on one bad row.**
One row with a malformed email should not stop a 50K-record pipeline. Flag it, log it, continue. The pipeline finishes and delivers the clean records.

**Anti-pattern: Hardcoding API keys.**
If a key ends up in version control, it gets rotated at cost and disruption. Use `.env` and `python-dotenv`. Every time.

**Anti-pattern: Ignoring encoding errors.**
Latin-1 encoded files opened as UTF-8 produce garbage data silently. Always detect encoding before loading:
```python
import chardet
with open(file_path, 'rb') as f:
    encoding = chardet.detect(f.read())['encoding']
df = pd.read_csv(file_path, encoding=encoding)
```

## Business Anti-Patterns

**Anti-pattern: Accepting PII outside scope.**
Date of birth, SSN, medical records, financial account data — if it's in the file and outside the agreed scope, stop and contact the client before proceeding.

**Anti-pattern: Promising a specific output record count.**
Before seeing the data, you don't know how many records will survive cleaning. "You'll get all 10,000 back" is a promise you cannot make. "We'll clean the file and return all valid records" is the right framing.

**Anti-pattern: Delivering without the transform log.**
The transform log is what separates a professional service from a file-manipulation commodity. Every delivery includes it. Clients who receive it once start asking for it explicitly.
