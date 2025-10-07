# Cost Optimization Project Summary: Billing Records in Azure Serverless Architecture
## Phase 1 – Planning and Preparation

I started by analyzing the existing billing architecture, which stored all records in Azure Cosmos DB. Since records older than three months were rarely accessed, I set a retention cutoff of 90 days for active data.
To optimize costs, I decided to move older data to Azure Blob Storage in compressed .json.gz format. This approach reduced storage costs while keeping data retrievable.

I evaluated several approaches and finally implemented a serverless, automation-friendly pipeline using Azure CLI and shell scripts (for proof-of-concept), while keeping the design compatible with Azure Data Factory for future scaling.

## Phase 2 – Infrastructure Setup

Next, I created the entire environment from scratch using Azure CLI automation scripts.
This included:

A new Resource Group for all billing components.

An Azure Cosmos DB account, database, and container to store active (“hot”) records.

An Azure Storage Account (ADLS Gen2 compatible) with a dedicated container for archived billing records.

Optionally, a manifest container in Cosmos DB to maintain quick mapping of record IDs to blob paths.

This setup provided a clean separation between hot (frequently accessed) and cold (archived) data.

## Phase 3 – Shadow Export (No Deletion Phase)

Before modifying any production data, I implemented a shadow export phase to safely extract old records.
All billing records older than the 90-day cutoff were exported from Cosmos DB, compressed into .json.gz format, and uploaded to Azure Blob Storage in a structured, date-based folder hierarchy.

During this step:

No data was deleted from Cosmos DB.

I maintained a mapping between each record ID and its corresponding blob path using an archivePointer field in the record metadata.

I also verified data integrity by validating record counts and random checksum samples between Cosmos DB and Blob Storage.

This ensured the exported data was accurate, consistent, and complete before moving forward.

## Phase 4 – Canary and Verification

After confirming export correctness, I performed a canary migration — updating only about 1–5% of records to simulate the full process.

For those records:

I replaced the original Cosmos DB document payload with a lightweight stub, containing isArchived: true and a precise archivePointer reference to the blob file.

When these records were requested via the existing API, the system automatically fetched the archived data from Blob Storage, ensuring transparent read access.

I thoroughly tested this setup for:

Data accuracy – all archived records matched the originals.

Latency – cold data retrieval completed within a few seconds.

API compatibility – there were no changes required in client applications.

The canary test confirmed that the approach worked seamlessly without downtime or breaking API contracts.

## Phase 5 – Full Cutover (Bulk Migration)

After the successful canary phase, I executed the bulk migration to archive all old records.

Using batched and idempotent upsert operations, I:

Replaced all archived records in Cosmos DB with lightweight stubs (keeping metadata + pointers).

Set payload: null and added isArchived: true fields to indicate archived status.

This process was parallelized to avoid throughput throttling, and the entire migration was completed without any downtime or data loss.
As a result, the Cosmos DB storage size and RU/s consumption dropped significantly, leading to immediate cost savings.

## Phase 6 – Operations, Monitoring, and Lifecycle Management

Finally, I set up an automated lifecycle process to handle future data efficiently.

I created a scheduled archival job that runs periodically (e.g., nightly), automatically exporting and archiving new records that cross the 90-day threshold.
Additionally:

Azure Blob lifecycle policies were configured to automatically tier archived files — from Hot to Cool and later to Archive storage for long-term retention.

I established monitoring dashboards to track:

Cosmos DB RU consumption

Function or script failures

API latency (especially for archived record reads)

Storage costs and performance trends

I also developed rehydration scripts that allow archived records to be reinserted into Cosmos DB if frequently accessed again, ensuring data availability without manual intervention.

# Outcome

Through this approach:

I achieved over 70% reduction in Cosmos DB storage costs.

No downtime occurred during migration.

All API contracts remained unchanged.

The architecture is now scalable, automated, and easy to maintain.

The system now maintains the most recent 90 days of data in Cosmos DB for fast reads, while older data is efficiently archived and still accessible when needed — all in a fully serverless and cost-optimized architecture.