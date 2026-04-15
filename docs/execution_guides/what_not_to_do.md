# What Not To Do — Data Enrichment & Cleaning Agency

## Data Handling

**Do not receive client data without a signed DPA.**
Even a "quick sample to test our pipeline." The DPA is what authorizes you to receive and process that data. Without it, you have no legal basis to hold or process the data. Client says "we'll get to the paperwork" — no data transferred until it's signed.

**Do not modify the original file.**
Ever. Load it, copy it immediately, work on the copy. The original lives in `/raw/` and is never touched. This is your safety net when something goes wrong — and something will go wrong eventually.

**Do not use an enrichment API that's not in the DPA.**
The DPA specifies which third-party services receive the client's data. Sending emails to a service not in the DPA — even if it would produce better results — is a privacy violation and a breach of contract.

**Do not silently delete records.**
Every record removed is logged. If it's a possible duplicate, it goes in the review file. If it was deleted (all key fields null), it's in the transform log with the reason. The client can see every change. "You deleted 200 of our records" is a serious dispute — the transform log is your defense.

**Do not store client data on personal cloud.**
No Dropbox. No Google Drive personal account. No iCloud. Client data stays on the work machine in `/projects/{client_id}/`, delivered via the agreed secure channel, deleted within 30 days.

## Pipeline

**Do not run enrichment before cleaning.**
Enrichment APIs cost money per call. Running them on dirty data (before deduplication) means you're paying to enrich the same contact twice and enriching records that will be removed. Clean first, enrich after.

**Do not skip the synthetic test phase.**
Running an untested pipeline change on real client data because "it worked on the last project" is how you corrupt 10,000 records and have no way to recover them. Run the tests. Always.

**Do not stop the pipeline on one bad row.**
One malformed email should not abort a 50K-record run. Flag the row, log it, move it to the review file, continue. Pipelines must be resilient.

**Do not promise a specific output record count before seeing the data.**
"You'll get all 10,000 records back clean" is a promise you cannot make before running the audit. What you can promise: "We'll return all valid, non-duplicate records and document every change."

## Business

**Do not accept projects under 500 records at any meaningful price.**
The pipeline setup cost (encoding detection, column mapping, initial audit) is roughly the same whether the file has 100 or 5,000 records. The $500 minimum exists because that's the break-even for small projects.

**Do not take on PHI / HIPAA data without specific infrastructure.**
Healthcare data requires HIPAA-compliant storage, processing, and Business Associate Agreements (BAAs) with every vendor. Without that infrastructure, accepting PHI is a legal liability.

**Do not skip the monthly API usage check.**
Running out of Hunter.io credits mid-project is a delivery failure. Check usage weekly. Know your limits.

**Do not price before seeing the file.**
Large files with poor quality take longer and cost more to process. Always audit an unknown file before committing to a price. Offer an audit pass for large or unknown-quality files before quoting the project.
