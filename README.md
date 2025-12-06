# Robust Data Processor - Backend Engineering Task

A scalable, multi-tenant, event-driven pipeline on AWS that normalizes chaotic data inputs into a clean, resilient stream.

## Architecture Overview

```
┌─────────────────┐
│  Client (JSON)  │
└────────┬────────┘
         │
         │ POST /ingest
         │ Content-Type: application/json
         ▼
┌─────────────────────────────────────┐
│      API Gateway                    │
│      POST /ingest                   │
└────────┬────────────────────────────┘
         │
         │ Publish Message
         ▼
┌─────────────────────────────────────┐
│         AWS SQS Queue               │
│     (Message Broker)                │
└────────┬────────────────────────────┘
         │
         │ Trigger via Event Source
         ▼
┌─────────────────────────────────────┐
│      Worker Lambda Function         │
│  - Normalize Data                   │
│  - Simulate Heavy Processing        │
│  - Store in DynamoDB                │
└────────┬────────────────────────────┘
         │
         │ Store with Tenant Isolation
         ▼
┌─────────────────────────────────────┐
│         DynamoDB                    │
│  tenants/{tenant_id}/               │
│    processed_logs/{log_id}          │
└─────────────────────────────────────┘
```

## Data Flow

### Scenario 1: JSON Input

```
POST /ingest
Content-Type: application/json
{
  "tenant_id": "acme",
  "log_id": "123",
  "text": "User 555-0199 accessed..."
}
```

### Scenario 2: TXT Input

```
POST /ingest
Content-Type: text/plain
X-Tenant-ID: acme

User 555-0199 accessed...
```

Both scenarios:

1. API Gateway receives request → Returns 202 Accepted immediately
2. Data normalized to single internal flat format (JSON/TXT → same structure)
3. Message published to SQS queue
4. Worker Lambda processes message asynchronously
5. Processed data stored in DynamoDB with tenant isolation

**Note**: See `NORMALIZATION_EXPLANATION.md` for detailed explanation of how both formats are normalized to a single flat structure.

## Multi-Tenant Structure

DynamoDB uses composite partition key for strict tenant isolation:

- **Partition Key**: `tenant_id` (e.g., "acme", "beta_inc")
- **Sort Key**: `log_id` (unique within tenant)

Table Structure: `robust-data-processor-logs`

## Components

### 1. Ingestion Lambda (`ingestion_handler.js`)

- Receives requests from API Gateway
- Validates JSON/TXT formats
- **Normalizes both JSON and TXT to single internal flat format** (see `NORMALIZATION_EXPLANATION.md`)
- Publishes to SQS (non-blocking)
- Returns 202 Accepted immediately

**Key Feature**: Both JSON and TXT inputs converge to the same flat structure, ensuring format consistency downstream.

**Technology**: Node.js 20.x with AWS SDK

### 2. Worker Lambda (`worker_handler.js`)

- Triggered by SQS messages
- Simulates heavy processing (0.05s per character)
- Stores processed data in DynamoDB
- Handles retries and error recovery

### 3. Infrastructure

- **API Gateway**: REST API with /ingest endpoint
- **SQS Queue**: Standard queue for message broker
- **Lambda Functions**: Serverless compute
- **DynamoDB**: NoSQL database with multi-tenant isolation
- **IAM Roles**: Proper permissions for each service

## Deployment Guide

See [AWS_DEPLOYMENT_GUIDE.md](./AWS_DEPLOYMENT_GUIDE.md) for detailed step-by-step instructions.

## Local Testing

### Prerequisites

- Node.js 20.x+
- AWS CLI configured
- npm installed

### Test JSON Ingestion

```bash
curl -X POST https://YOUR_API_URL/ingest \
  -H "Content-Type: application/json" \
  -d '{
    "tenant_id": "acme",
    "log_id": "test-001",
    "text": "User 555-0199 accessed the system at 10:00 AM"
  }'
```

### Test TXT Ingestion

```bash
curl -X POST https://YOUR_API_URL/ingest \
  -H "Content-Type: text/plain" \
  -H "X-Tenant-ID: acme" \
  -d "User 555-0199 accessed the system at 10:00 AM"
```

## Crash Recovery

The system handles worker crashes through:

- **SQS Visibility Timeout**: Messages become visible again if not processed
- **Dead Letter Queue (DLQ)**: Failed messages after max retries
- **Idempotent Processing**: Worker checks if log_id already processed
- **Error Logging**: CloudWatch logs for debugging

## Monitoring

- **CloudWatch Logs**: Lambda execution logs
- **CloudWatch Metrics**: API Gateway metrics, Lambda invocations
- **SQS Metrics**: Queue depth, message age
- **DynamoDB Metrics**: Read/Write capacity, throttles

## Cost Optimization (Free Tier Eligible)

- Lambda: 1M free requests/month
- API Gateway: 1M free API calls/month
- SQS: 1M free requests/month
- DynamoDB: 25GB free storage, 25 RCU/WCU

## Project Structure

```
.
├── lambda/
│   ├── ingestion/
│   │   ├── ingestion_handler.py
│   │   └── requirements.txt
│   └── worker/
│       ├── worker_handler.py
│       └── requirements.txt
├── infrastructure/
│   ├── terraform/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── outputs.tf
│   └── cloudformation/
│       └── infrastructure.yaml
├── AWS_DEPLOYMENT_GUIDE.md
└── README.md
```
