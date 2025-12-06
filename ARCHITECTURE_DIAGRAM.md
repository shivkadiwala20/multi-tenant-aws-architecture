# Architecture Diagram - Robust Data Processor

## High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                         CLIENT REQUESTS                          │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             │ HTTP POST
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│                     AWS API GATEWAY                              │
│                  POST /ingest endpoint                           │
│                  - Regional endpoint                             │
│                  - No authentication (public)                    │
│                  - Auto-scaling                                  │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             │ Invoke Lambda
                             │ (Non-blocking)
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│              INGESTION LAMBDA FUNCTION                           │
│  - Receives JSON/TXT payloads                                    │
│  - Normalizes data to internal format                            │
│  - Validates tenant_id, log_id, text                             │
│  - Returns 202 Accepted immediately                              │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             │ Send Message
                             │ (Async, Non-blocking)
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│                    AWS SQS QUEUE                                 │
│  - Standard Queue (unlimited throughput)                         │
│  - Visibility Timeout: 300s                                      │
│  - Dead Letter Queue for failed messages                         │
│  - Long polling enabled                                          │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             │ Trigger via Event Source Mapping
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│               WORKER LAMBDA FUNCTION                             │
│  - Processes messages from SQS                                   │
│  - Simulates heavy processing (0.05s per char)                  │
│  - Applies transformations (e.g., redaction)                     │
│  - Stores in DynamoDB with tenant isolation                      │
│  - Batch processing (up to 10 messages)                          │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             │ Store Processed Data
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│                    AMAZON DYNAMODB                               │
│  Table: robust-data-processor-logs-production                    │
│                                                                   │
│  Partition Key: tenant_id  (Strict isolation)                   │
│  Sort Key: log_id                                                │
│                                                                   │
│  Structure:                                                       │
│  ┌─────────────────────────────────────────────┐                │
│  │ tenant_id: "acme"                           │                │
│  │   ├─ log_id: "123"                          │                │
│  │   ├─ log_id: "124"                          │                │
│  │   └─ log_id: "125"                          │                │
│  └─────────────────────────────────────────────┘                │
│  ┌─────────────────────────────────────────────┐                │
│  │ tenant_id: "beta_inc"                       │                │
│  │   ├─ log_id: "001"                          │                │
│  │   ├─ log_id: "002"                          │                │
│  │   └─ log_id: "003"                          │                │
│  └─────────────────────────────────────────────┘                │
└─────────────────────────────────────────────────────────────────┘
```

## Data Flow: JSON Input Path

```
1. Client sends JSON:
   POST /ingest
   Content-Type: application/json
   {
     "tenant_id": "acme",
     "log_id": "123",
     "text": "User 555-0199 accessed..."
   }

2. API Gateway → Ingestion Lambda
   - Validates JSON structure
   - Checks required fields (tenant_id, log_id, text)

3. Ingestion Lambda → SQS
   - Normalizes to internal format:
     {
       "tenant_id": "acme",
       "log_id": "123",
       "text": "User 555-0199 accessed...",
       "source": "json_upload",
       "timestamp": "2023-10-27T10:00:00Z"
     }
   - Publishes to SQS queue
   - Returns 202 Accepted

4. SQS → Worker Lambda
   - Triggers via Event Source Mapping
   - Worker receives batch of messages

5. Worker Lambda Processing:
   - Checks if already processed (idempotency)
   - Simulates processing: sleep(0.05 * text_length)
   - Applies transformations (redaction, etc.)
   - Stores in DynamoDB

6. DynamoDB Storage:
   Partition Key: "acme"
   Sort Key: "123"
   Item: {
     "tenant_id": "acme",
     "log_id": "123",
     "source": "json_upload",
     "original_text": "User 555-0199 accessed...",
     "modified_data": "User [REDACTED] accessed...",
     "processed_at": "2023-10-27T10:00:01Z",
     "text_length": 28
   }
```

## Data Flow: TXT Input Path

```
1. Client sends TXT:
   POST /ingest
   Content-Type: text/plain
   X-Tenant-ID: acme
   Body: "User 555-0199 accessed..."

2. API Gateway → Ingestion Lambda
   - Extracts tenant_id from X-Tenant-ID header
   - Generates log_id from timestamp if not provided
   - Uses raw body as text

3. Ingestion Lambda → SQS
   - Normalizes to internal format:
     {
       "tenant_id": "acme",
       "log_id": "log_1698408000000",
       "text": "User 555-0199 accessed...",
       "source": "text_upload",
       "timestamp": "2023-10-27T10:00:00Z"
     }
   - Publishes to SQS queue
   - Returns 202 Accepted

4. Rest of flow is identical to JSON path
```

## Multi-Tenant Isolation

### DynamoDB Structure

```
Table: robust-data-processor-logs-production
Billing Mode: PAY_PER_REQUEST (On-Demand)

Key Schema:
├─ Partition Key (HASH): tenant_id
└─ Sort Key (RANGE): log_id

Example Data:
┌─────────────┬──────────┬─────────────────────────────────────────┐
│ tenant_id   │ log_id   │ Other Attributes                        │
├─────────────┼──────────┼─────────────────────────────────────────┤
│ acme        │ 123      │ source, original_text, modified_data... │
│ acme        │ 124      │ source, original_text, modified_data... │
│ acme        │ 125      │ source, original_text, modified_data... │
├─────────────┼──────────┼─────────────────────────────────────────┤
│ beta_inc    │ 001      │ source, original_text, modified_data... │
│ beta_inc    │ 002      │ source, original_text, modified_data... │
└─────────────┴──────────┴─────────────────────────────────────────┘

Query Isolation:
- Query by tenant_id only returns that tenant's logs
- No cross-tenant data leakage possible
- Partition key ensures physical separation
```

## Crash Recovery & Resilience

```
┌─────────────────────────────────────────────────────────────┐
│                    CRASH SCENARIOS                           │
└─────────────────────────────────────────────────────────────┘

Scenario 1: Worker Lambda Crashes Mid-Processing
├─ SQS Visibility Timeout (300s) expires
├─ Message becomes visible again
├─ Worker Lambda retries processing
├─ Idempotency check prevents duplicate storage
└─ After 3 failures → Dead Letter Queue

Scenario 2: Ingestion Lambda Fails
├─ API Gateway returns 500 error
├─ Client can retry request
└─ No message published to SQS (safe failure)

Scenario 3: DynamoDB Throttling
├─ PAY_PER_REQUEST mode prevents throttling
├─ Auto-scaling handles traffic spikes
└─ Retry logic in Worker Lambda

Scenario 4: SQS Queue Full
├─ Standard queue supports unlimited throughput
├─ Messages retained for 4 days
└─ Dead Letter Queue for failed messages (14 days)
```

## Scalability Characteristics

```
┌─────────────────────────────────────────────────────────────┐
│                    SCALABILITY                              │
└─────────────────────────────────────────────────────────────┘

API Gateway:
├─ Auto-scales to handle traffic
├─ No server management required
└─ 1M free requests/month

Ingestion Lambda:
├─ Scales automatically per request
├─ Concurrent executions: 1000 (default)
├─ No cold starts for sustained traffic
└─ 1M free invocations/month

SQS Queue:
├─ Standard queue: unlimited throughput
├─ No capacity planning needed
└─ 1M free requests/month

Worker Lambda:
├─ Scales based on SQS queue depth
├─ Concurrent executions: 1000 (default)
├─ Batch processing: 10 messages/batch
└─ 1M free invocations/month

DynamoDB:
├─ PAY_PER_REQUEST: auto-scales
├─ No capacity planning
├─ Sub-millisecond latency
└─ 25GB free storage/month
```

## Cost Optimization (Free Tier)

```
All components eligible for AWS Free Tier:
├─ Lambda: 1M requests/month FREE
├─ API Gateway: 1M requests/month FREE
├─ SQS: 1M requests/month FREE
├─ DynamoDB: 25GB storage FREE
└─ Estimated testing cost: $0

After Free Tier:
├─ Lambda: $0.20 per 1M requests
├─ API Gateway: $3.50 per 1M requests
├─ SQS: $0.40 per 1M requests
├─ DynamoDB: $1.25 per million write units
└─ Total: ~$5 per 1M requests (after free tier)
```

