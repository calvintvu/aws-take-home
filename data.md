# Data Isolation

ITAR data is stored and processed only in GovCloud. Commercial data is stored in commercial, and may flow into GovCloud for processing.

## Stored Data

- ITAR data lives only in GovCloud. Commercial data stays in commercial.
- All data is encrypted with a separate KMS key per environment. GovCloud keys cannot be used outside GovCloud.
- S3 buckets block public access. ITAR buckets only accept requests through our VPC endpoints.
- Backups and snapshots stay in the same partition as the data.

## Processed Data

- Only services running in GovCloud process ITAR data.
- GovCloud services may pull and process commercial data.
- Logs, metrics, and error reports from GovCloud stay in GovCloud, since they can contain ITAR data.
- GovCloud dev and staging may use synthetic test data. Only production holds real ITAR data.

## Accessed Data

- Users: GovCloud backends require the `itar_authorized` claim on every ITAR request.
- Developers: only the authorized US-persons group can access GovCloud accounts.
- All access is recorded in CloudTrail audit logs, kept in GovCloud's security account.
