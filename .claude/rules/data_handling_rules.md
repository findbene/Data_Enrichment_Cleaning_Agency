# Data Handling Rules — Data Enrichment & Cleaning Agency

## Storage

- Client data in isolated directory: `./projects/{client_id}/`
- Never committed to git (`.gitignore` includes `projects/`)
- No cloud storage for client data without explicit written approval in the DPA
- Backup raw file before any operation: `{filename}_raw_{timestamp}.csv`
- Deleted from local system within 30 days of delivery
- No personal devices — client data stays on the designated work machine

## Transfer

- Client sends data via secure channel (SFTP, encrypted email, or secure file-sharing link)
- We receive, never request access to client systems unless explicitly scoped
- Output delivered via the same channel the client prefers — confirm at project kickoff
- Never send data files as plain email attachments unless client has signed off and data is non-PII

## API Usage with Client Data

Every enrichment API call sends client data to a third-party service. Before using any enrichment API:

1. Confirm the enrichment service is listed in the signed DPA
2. Confirm the DPA covers the specific data fields being sent (email addresses? company domains?)
3. Log every API call made: service, timestamp, field sent, result received
4. If a service is not in the DPA: do not use it. Add it to the DPA amendment first.

**Approved enrichment services (require DPA listing):**
- Hunter.io — email discovery
- ZeroBounce — email verification
- Clearbit — company firmographics
- Apollo.io — contact enrichment
- Google Places API — address validation

**Never approved without explicit written client consent:**
- Sending full contact records to any LLM API
- Storing client data in a shared database
- Using client data to train or fine-tune any model

## PII Handling

If the client file contains: date of birth, personal home address, government ID numbers, financial account numbers, or health information:

1. Stop processing immediately
2. Notify the client: "We've identified PII in the file that falls outside our standard scope. Processing this data requires an amended DPA and additional handling protocols. Let's discuss before we proceed."
3. Do not process until scope is explicitly updated and signed

## Data Deletion

At 30 days post-delivery:
1. Delete all client files from `/projects/{client_id}/` (raw, working, output, logs)
2. Delete any cached API responses containing client data
3. Send client a deletion confirmation email
4. Log deletion in the delivery tracker
