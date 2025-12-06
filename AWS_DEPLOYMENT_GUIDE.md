# AWS Deployment Guide - Step by Step

This guide will walk you through deploying the Robust Data Processor on AWS using the AWS Console (GUI) and optionally Terraform.

## Prerequisites

1. **AWS Account** - Sign up at https://aws.amazon.com/free-tier/
2. **AWS CLI** - Install from https://aws.amazon.com/cli/
3. **Node.js 20.x+** - For local testing and packaging
4. **Terraform** (Optional) - For Infrastructure as Code

## Step 1: Configure AWS CLI

```bash
aws configure
```

Enter your:
- AWS Access Key ID
- AWS Secret Access Key
- Default region (e.g., `us-east-1`)
- Default output format: `json`

## Step 2: Create Deployment Packages

### Create Lambda Deployment Packages

```bash
# Navigate to project root
cd "D:\Shiv Task"

# Package Ingestion Lambda
cd lambda/ingestion
pip install -r requirements.txt -t .
zip -r ../../ingestion.zip . -x "*.pyc" "__pycache__/*"
cd ../..

# Package Worker Lambda
cd lambda/worker
pip install -r requirements.txt -t .
zip -r ../../worker.zip . -x "*.pyc" "__pycache__/*"
cd ../..
```

**For Windows PowerShell:**
```powershell
# Package Ingestion Lambda
cd lambda\ingestion
pip install -r requirements.txt -t .
Compress-Archive -Path * -DestinationPath ..\..\ingestion.zip -Force
cd ..\..

# Package Worker Lambda
cd lambda\worker
pip install -r requirements.txt -t .
Compress-Archive -Path * -DestinationPath ..\..\worker.zip -Force
cd ..\..
```

## Step 3: Deploy Infrastructure via CloudFormation

### Option A: Using AWS Console (Recommended for First Time)

1. **Open CloudFormation Console**
   - Go to https://console.aws.amazon.com/cloudformation/
   - Click "Create stack" → "With new resources (standard)"

2. **Create Stack**
   - Choose "Upload a template file"
   - Upload `infrastructure/cloudformation/infrastructure.yaml`
   - Click "Next"

3. **Configure Stack**
   - Stack name: `robust-data-processor-production`
   - Parameters:
     - ProjectName: `robust-data-processor`
     - Environment: `production`
   - Click "Next"

4. **Configure Stack Options**
   - Leave defaults
   - Click "Next"

5. **Review and Create**
   - Review settings
   - Check "I acknowledge that AWS CloudFormation might create IAM resources"
   - Click "Create stack"

6. **Wait for Stack Creation** (5-10 minutes)
   - Monitor in CloudFormation console
   - Status will change to "CREATE_COMPLETE"

### Option B: Using AWS CLI

```bash
aws cloudformation create-stack \
  --stack-name robust-data-processor-production \
  --template-body file://infrastructure/cloudformation/infrastructure.yaml \
  --parameters ParameterKey=ProjectName,ParameterValue=robust-data-processor \
               ParameterKey=Environment,ParameterValue=production \
  --capabilities CAPABILITY_NAMED_IAM
```

## Step 4: Get Resource Information

After CloudFormation completes, get the outputs:

```bash
aws cloudformation describe-stacks \
  --stack-name robust-data-processor-production \
  --query 'Stacks[0].Outputs'
```

Or in AWS Console:
- Go to CloudFormation → Your Stack → "Outputs" tab
- Note down:
  - `ApiEndpoint` - Your API URL
  - `SQSQueueUrl` - For monitoring
  - `DynamoDBTableName` - For database access

## Step 5: Update Lambda Functions with Code

### Update Ingestion Lambda

1. **Go to Lambda Console**
   - Navigate to https://console.aws.amazon.com/lambda/
   - Find function: `robust-data-processor-ingestion-production`

2. **Upload Code**
   - Scroll to "Code source"
   - Click "Upload from" → ".zip file"
   - Upload `ingestion.zip`
   - Click "Save"

### Update Worker Lambda

1. **Go to Lambda Console**
   - Find function: `robust-data-processor-worker-production`

2. **Upload Code**
   - Scroll to "Code source"
   - Click "Upload from" → ".zip file"
   - Upload `worker.zip`
   - Click "Save"

**Alternative: Using AWS CLI**

```bash
# Update Ingestion Lambda
aws lambda update-function-code \
  --function-name robust-data-processor-ingestion-production \
  --zip-file fileb://ingestion.zip

# Update Worker Lambda
aws lambda update-function-code \
  --function-name robust-data-processor-worker-production \
  --zip-file fileb://worker.zip
```

## Step 6: Configure Lambda Environment Variables

### Ingestion Lambda

1. Go to Lambda function: `robust-data-processor-ingestion-production`
2. Configuration → Environment variables
3. Verify `SQS_QUEUE_URL` is set (should be auto-configured)

### Worker Lambda

1. Go to Lambda function: `robust-data-processor-worker-production`
2. Configuration → Environment variables
3. Verify `DYNAMODB_TABLE_NAME` is set (should be auto-configured)

## Step 7: Test the API

### Test JSON Ingestion

```bash
# Replace YOUR_API_URL with the ApiEndpoint from CloudFormation outputs
curl -X POST "YOUR_API_URL/ingest" \
  -H "Content-Type: application/json" \
  -d '{
    "tenant_id": "acme",
    "log_id": "test-001",
    "text": "User 555-0199 accessed the system at 10:00 AM"
  }'
```

Expected response:
```json
{
  "message": "Request accepted for processing",
  "tenant_id": "acme",
  "log_id": "test-001"
}
```

### Test TXT Ingestion

```bash
curl -X POST "YOUR_API_URL/ingest" \
  -H "Content-Type: text/plain" \
  -H "X-Tenant-ID: beta_inc" \
  -d "User 555-0123 accessed the database at 11:30 AM"
```

## Step 8: Verify Data Processing

### Check DynamoDB

1. **Go to DynamoDB Console**
   - Navigate to https://console.aws.amazon.com/dynamodb/
   - Click "Tables" → `robust-data-processor-logs-production`

2. **Explore Table**
   - Click "Explore table items"
   - Filter by `tenant_id = "acme"` or `tenant_id = "beta_inc"`
   - Verify logs are stored with tenant isolation

### Check CloudWatch Logs

1. **Ingestion Lambda Logs**
   - Lambda → `robust-data-processor-ingestion-production`
   - Click "Monitor" → "View CloudWatch logs"

2. **Worker Lambda Logs**
   - Lambda → `robust-data-processor-worker-production`
   - Click "Monitor" → "View CloudWatch logs"
   - Should see processing messages

## Step 9: Load Testing (1000 RPM)

Create a load test script:

```bash
# Save as load_test.sh
#!/bin/bash

API_URL="YOUR_API_URL/ingest"

for i in {1..1000}; do
  # Mix of JSON and TXT requests
  if [ $((i % 2)) -eq 0 ]; then
    curl -X POST "$API_URL" \
      -H "Content-Type: application/json" \
      -d "{\"tenant_id\": \"acme\", \"log_id\": \"load-$i\", \"text\": \"Test log $i\"}" &
  else
    curl -X POST "$API_URL" \
      -H "Content-Type: text/plain" \
      -H "X-Tenant-ID: beta_inc" \
      -d "Test log $i" &
  fi
done

wait
echo "Load test complete"
```

**For Windows PowerShell:**
```powershell
# Save as load_test.ps1
$API_URL = "YOUR_API_URL/ingest"

1..1000 | ForEach-Object -Parallel {
    $i = $_
    if ($i % 2 -eq 0) {
        $body = @{
            tenant_id = "acme"
            log_id = "load-$i"
            text = "Test log $i"
        } | ConvertTo-Json
        
        Invoke-RestMethod -Uri $using:API_URL -Method Post -ContentType "application/json" -Body $body
    } else {
        $headers = @{
            "Content-Type" = "text/plain"
            "X-Tenant-ID" = "beta_inc"
        }
        
        Invoke-RestMethod -Uri $using:API_URL -Method Post -Headers $headers -Body "Test log $i"
    }
} -ThrottleLimit 50
```

## Step 10: Monitor Performance

### CloudWatch Metrics

1. **API Gateway Metrics**
   - CloudWatch → Metrics → API Gateway
   - Monitor: Count, Latency, 4XX/5XX errors

2. **Lambda Metrics**
   - CloudWatch → Metrics → Lambda
   - Monitor: Invocations, Duration, Errors, Throttles

3. **SQS Metrics**
   - CloudWatch → Metrics → SQS
   - Monitor: ApproximateNumberOfMessagesVisible (should stay low)

4. **DynamoDB Metrics**
   - CloudWatch → Metrics → DynamoDB
   - Monitor: ConsumedReadCapacityUnits, ConsumedWriteCapacityUnits

## Step 11: Multi-Tenant Verification

### Verify Tenant Isolation

Query DynamoDB to verify tenants are isolated:

```bash
# Check acme tenant logs
aws dynamodb query \
  --table-name robust-data-processor-logs-production \
  --key-condition-expression "tenant_id = :tid" \
  --expression-attribute-values '{":tid": {"S": "acme"}}'

# Check beta_inc tenant logs
aws dynamodb query \
  --table-name robust-data-processor-logs-production \
  --key-condition-expression "tenant_id = :tid" \
  --expression-attribute-values '{":tid": {"S": "beta_inc"}}'
```

## Troubleshooting

### API Returns 500 Error
- Check CloudWatch logs for Ingestion Lambda
- Verify SQS_QUEUE_URL environment variable is set

### Messages Not Processing
- Check Worker Lambda logs in CloudWatch
- Verify SQS Event Source Mapping is enabled
- Check SQS queue for dead letter messages

### DynamoDB Throttling
- CloudFormation uses PAY_PER_REQUEST (no throttling)
- If using provisioned capacity, increase RCU/WCU

### High Latency
- Check Lambda timeout settings (Worker: 900s)
- Monitor CloudWatch metrics for bottlenecks
- Consider increasing Lambda memory

## Cost Estimation (Free Tier)

- **Lambda**: 1M requests/month free
- **API Gateway**: 1M requests/month free
- **SQS**: 1M requests/month free
- **DynamoDB**: 25GB storage free, On-demand pricing after

Estimated cost for testing: **$0** (within free tier)

## Architecture Diagram Notes for Video

When creating your walkthrough video, highlight:

1. **API Gateway** - Show the /ingest endpoint
2. **SQS Queue** - Show messages in flight
3. **Lambda Functions** - Show invocation logs
4. **DynamoDB** - Show multi-tenant structure:
   - Partition key: `tenant_id`
   - Sort key: `log_id`
   - Query by tenant_id to show isolation

## Cleanup (After Testing)

```bash
# Delete CloudFormation stack (deletes all resources)
aws cloudformation delete-stack \
  --stack-name robust-data-processor-production

# Wait for deletion
aws cloudformation wait stack-delete-complete \
  --stack-name robust-data-processor-production
```

Or in AWS Console:
- CloudFormation → Select stack → Delete

---

## Quick Reference: Your API Endpoint

After deployment, your API endpoint will be:
```
https://[api-id].execute-api.[region].amazonaws.com/production/ingest
```

Find it in CloudFormation outputs or API Gateway console.

