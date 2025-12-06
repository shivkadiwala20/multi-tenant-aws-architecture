# AWS Step-by-Step Deployment Guide

This is your complete, detailed guide to deploying the Robust Data Processor on AWS. Follow these steps in order.

## Prerequisites Setup

### Step 1: Create AWS Account

1. Go to https://aws.amazon.com/free-tier/
2. Click "Create a Free Account"
3. Follow the registration process
4. Verify your email and phone number
5. **Important**: You'll need a credit card, but free tier won't charge you

### Step 2: Install AWS CLI

**Windows:**
1. Download AWS CLI from: https://awscli.amazonaws.com/AWSCLIV2.msi
2. Run the installer
3. Open PowerShell and verify: `aws --version`

**Mac:**
```bash
brew install awscli
```

**Linux:**
```bash
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install
```

### Step 3: Configure AWS CLI

```bash
aws configure
```

You'll need:
- **AWS Access Key ID**: Get from AWS Console → IAM → Users → Security credentials → Create access key
- **AWS Secret Access Key**: Copy when creating access key (shown only once!)
- **Default region**: Use `us-east-1` (cheapest region)
- **Default output format**: `json`

**How to get Access Keys:**
1. Sign in to AWS Console
2. Go to IAM (Identity and Access Management)
3. Click "Users" → Your username (or create new user)
4. Click "Security credentials" tab
5. Click "Create access key"
6. Select "Command Line Interface (CLI)"
7. Copy both Access Key ID and Secret Access Key

### Step 4: Install Node.js (if not already installed)

**Windows:**
- Download from https://nodejs.org/ (install LTS version)
- During installation, Node.js and npm will be added to PATH

**Mac:**
```bash
brew install node
```

**Linux:**
```bash
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt-get install -y nodejs
```

**Verify:**
```bash
node --version  # Should show v20.x.x or higher
npm --version
```

## Package Lambda Functions

### Step 5: Create Lambda Deployment Packages

**On Windows (PowerShell):**

```powershell
# Navigate to project directory
cd "D:\Shiv Task"

# Run packaging script
.\scripts\package_lambdas.ps1
```

**Or manually:**

```powershell
# Package Ingestion Lambda
cd lambda\ingestion
npm install --production
Compress-Archive -Path * -DestinationPath ..\..\ingestion.zip -Force
cd ..\..

# Package Worker Lambda
cd lambda\worker
npm install --production
Compress-Archive -Path * -DestinationPath ..\..\worker.zip -Force
cd ..\..
```

**On Linux/Mac:**

```bash
cd /path/to/project
chmod +x scripts/package_lambdas.sh
./scripts/package_lambdas.sh
```

**Verify packages created:**
- `ingestion.zip` should exist in project root (contains Node.js code + node_modules)
- `worker.zip` should exist in project root (contains Node.js code + node_modules)

**Note:** Node.js packages include `node_modules` folder with AWS SDK and dependencies.

## Deploy Infrastructure (CloudFormation)

### Step 6: Open AWS CloudFormation Console

1. Go to https://console.aws.amazon.com/cloudformation/
2. Make sure you're in the correct region (us-east-1 recommended)
3. Click "Create stack" → "With new resources (standard)"

### Step 7: Create Stack from Template

1. **Specify template:**
   - Select "Upload a template file"
   - Click "Choose file"
   - Select: `infrastructure/cloudformation/infrastructure.yaml`
   - Click "Next"

2. **Specify stack details:**
   - Stack name: `robust-data-processor-production`
   - Parameters:
     - ProjectName: `robust-data-processor` (default)
     - Environment: `production` (default)
   - Click "Next"

3. **Configure stack options:**
   - Leave all defaults
   - Click "Next"

4. **Review:**
   - Scroll down and check: "I acknowledge that AWS CloudFormation might create IAM resources"
   - Click "Create stack"

5. **Wait for creation:**
   - This takes 5-10 minutes
   - Watch the "Events" tab for progress
   - Status will change to "CREATE_COMPLETE" when done

**Troubleshooting:**
- If stack creation fails, check the "Events" tab for errors
- Common issue: Region not supported - try `us-east-1`

### Step 8: Get Your API Endpoint

After stack creation completes:

1. Click on your stack name
2. Go to "Outputs" tab
3. Copy the value of `ApiEndpoint`
   - Format: `https://[id].execute-api.[region].amazonaws.com/production/ingest`

**Or via CLI:**
```bash
aws cloudformation describe-stacks \
  --stack-name robust-data-processor-production \
  --query 'Stacks[0].Outputs[?OutputKey==`ApiEndpoint`].OutputValue' \
  --output text
```

## Upload Lambda Code

### Step 9: Update Ingestion Lambda

**Via AWS Console:**

1. Go to https://console.aws.amazon.com/lambda/
2. Find function: `robust-data-processor-ingestion-production`
3. Scroll to "Code source" section
4. Click "Upload from" → ".zip file"
5. Select `ingestion.zip` from your project directory
6. Click "Save"
7. Wait for upload to complete (1-2 minutes)

**Via AWS CLI:**

```bash
aws lambda update-function-code \
  --function-name robust-data-processor-ingestion-production \
  --zip-file fileb://ingestion.zip \
  --region us-east-1
```

**Verify:**
- Go to Lambda function → Configuration → Environment variables
- Verify `SQS_QUEUE_URL` is set (should be auto-configured)

### Step 10: Update Worker Lambda

**Via AWS Console:**

1. In Lambda Console, find: `robust-data-processor-worker-production`
2. Scroll to "Code source" section
3. Click "Upload from" → ".zip file"
4. Select `worker.zip` from your project directory
5. Click "Save"
6. Wait for upload to complete

**Via AWS CLI:**

```bash
aws lambda update-function-code \
  --function-name robust-data-processor-worker-production \
  --zip-file fileb://worker.zip \
  --region us-east-1
```

**Verify:**
- Go to Lambda function → Configuration → Environment variables
- Verify `DYNAMODB_TABLE_NAME` is set (should be auto-configured)

## Test Your Deployment

### Step 11: Test JSON Ingestion

**Using curl (if installed):**

```bash
curl -X POST "YOUR_API_ENDPOINT/ingest" \
  -H "Content-Type: application/json" \
  -d "{\"tenant_id\": \"acme\", \"log_id\": \"test-001\", \"text\": \"User 555-0199 accessed system\"}"
```

**Using PowerShell:**

```powershell
$apiUrl = "YOUR_API_ENDPOINT/ingest"
$body = @{
    tenant_id = "acme"
    log_id = "test-001"
    text = "User 555-0199 accessed system"
} | ConvertTo-Json

Invoke-RestMethod -Uri $apiUrl -Method Post -ContentType "application/json" -Body $body
```

**Expected Response:**
```json
{
  "message": "Request accepted for processing",
  "tenant_id": "acme",
  "log_id": "test-001"
}
```

**If you get 500 error:**
- Check CloudWatch logs for Ingestion Lambda
- Verify Lambda code was uploaded correctly

### Step 12: Test TXT Ingestion

**Using curl:**

```bash
curl -X POST "YOUR_API_ENDPOINT/ingest" \
  -H "Content-Type: text/plain" \
  -H "X-Tenant-ID: beta_inc" \
  -d "User 555-0123 accessed database at 11:30 AM"
```

**Using PowerShell:**

```powershell
$apiUrl = "YOUR_API_ENDPOINT/ingest"
$headers = @{
    "Content-Type" = "text/plain"
    "X-Tenant-ID" = "beta_inc"
}
$body = "User 555-0123 accessed database at 11:30 AM"

Invoke-RestMethod -Uri $apiUrl -Method Post -Headers $headers -Body $body
```

### Step 13: Verify Data in DynamoDB

1. **Open DynamoDB Console:**
   - Go to https://console.aws.amazon.com/dynamodb/
   - Make sure you're in the correct region

2. **View Table:**
   - Click "Tables" in left sidebar
   - Find: `robust-data-processor-logs-production`
   - Click on table name

3. **Explore Items:**
   - Click "Explore table items" button
   - You should see your test data after 1-2 minutes (processing time)

4. **Verify Multi-Tenant Isolation:**
   - Use filter: `tenant_id = "acme"`
   - Should only show acme logs
   - Change filter to: `tenant_id = "beta_inc"`
   - Should only show beta_inc logs

**Via AWS CLI:**

```bash
# Query by tenant
aws dynamodb query \
  --table-name robust-data-processor-logs-production \
  --key-condition-expression "tenant_id = :tid" \
  --expression-attribute-values '{":tid": {"S": "acme"}}' \
  --region us-east-1
```

## Monitor and Verify

### Step 14: Check CloudWatch Logs

**Ingestion Lambda Logs:**

1. Go to Lambda Console
2. Click `robust-data-processor-ingestion-production`
3. Click "Monitor" tab → "View CloudWatch logs"
4. Should see successful invocations

**Worker Lambda Logs:**

1. Go to Lambda Console
2. Click `robust-data-processor-worker-production`
3. Click "Monitor" tab → "View CloudWatch logs"
4. Should see processing messages like:
   - "Processing log test-001 for tenant acme..."
   - "Successfully processed log..."

### Step 15: Check SQS Queue

1. Go to https://console.aws.amazon.com/sqs/
2. Find queue: `robust-data-processor-queue-production`
3. Click on queue name
4. Check "Messages available" - should be 0 (processed)
5. Check "Messages in flight" - should be 0

## Load Testing

### Step 16: Run Load Test

**Using PowerShell script:**

```powershell
.\scripts\load_test.ps1 -ApiUrl "YOUR_API_ENDPOINT/ingest" -TotalRequests 100
```

Start with 100 requests, then increase to 1000.

**Monitor during load test:**

1. API Gateway Console → Your API → Metrics
2. Lambda Console → Monitor tab → Metrics
3. CloudWatch → Dashboards

**Success Criteria:**
- All requests return 202 Accepted
- No 5xx errors
- Messages processed within 1-2 minutes
- DynamoDB receives all records

## Video Walkthrough Checklist

Record a 3-5 minute video showing:

1. **CloudFormation Stack** (30 seconds)
   - Show stack in AWS Console
   - Show "Outputs" tab with API endpoint

2. **API Gateway** (30 seconds)
   - Show REST API configuration
   - Show /ingest endpoint

3. **Lambda Functions** (1 minute)
   - Show Ingestion Lambda (code, environment variables)
   - Show Worker Lambda (code, environment variables)
   - Show one CloudWatch log entry

4. **SQS Queue** (30 seconds)
   - Show queue configuration
   - Show message metrics

5. **Live Request** (1 minute)
   - Make a curl/PowerShell request to API
   - Show 202 response
   - Check CloudWatch logs
   - Check SQS queue (message in transit)

6. **DynamoDB Multi-Tenancy** (1 minute)
   - Show table structure
   - Show partition key (tenant_id)
   - Query by tenant_id = "acme" (show only acme data)
   - Query by tenant_id = "beta_inc" (show only beta_inc data)
   - Explain isolation

7. **Architecture Summary** (30 seconds)
   - Explain data flow
   - Explain multi-tenant structure
   - Explain crash recovery

## Troubleshooting Common Issues

### Issue: Stack Creation Fails

**Solution:**
- Check "Events" tab in CloudFormation
- Common cause: IAM permissions
- Ensure you're using a region that supports all services (try us-east-1)

### Issue: API Returns 500 Error

**Solution:**
1. Check Ingestion Lambda logs in CloudWatch
2. Verify SQS_QUEUE_URL environment variable is set
3. Check Lambda execution role has SQS permissions

### Issue: Messages Not Processing

**Solution:**
1. Check Worker Lambda logs
2. Verify SQS Event Source Mapping is enabled
3. Check Dead Letter Queue for failed messages
4. Verify DYNAMODB_TABLE_NAME environment variable

### Issue: DynamoDB Empty After Request

**Solution:**
1. Wait 1-2 minutes (processing takes time)
2. Check Worker Lambda logs for errors
3. Verify Worker Lambda has DynamoDB write permissions

### Issue: "Function not found" Error

**Solution:**
- Ensure you're in the correct AWS region
- Verify Lambda function names match CloudFormation outputs
- Re-check function names in Lambda Console

## Cleanup (After Testing)

### Step 17: Delete Resources

**Via Console:**

1. Go to CloudFormation Console
2. Select stack: `robust-data-processor-production`
3. Click "Delete"
4. Confirm deletion
5. Wait 5-10 minutes for cleanup

**Via CLI:**

```bash
aws cloudformation delete-stack \
  --stack-name robust-data-processor-production \
  --region us-east-1
```

**Verify deletion:**

```bash
aws cloudformation describe-stacks \
  --stack-name robust-data-processor-production \
  --region us-east-1
```

Should return error: "Stack does not exist"

## Cost Monitoring

### Step 18: Monitor Costs

1. Go to AWS Billing Console: https://console.aws.amazon.com/billing/
2. Click "Cost Explorer"
3. Filter by service to see usage
4. Within free tier, should be $0

**Free Tier Limits:**
- Lambda: 1M requests/month
- API Gateway: 1M requests/month
- SQS: 1M requests/month
- DynamoDB: 25GB storage, on-demand pricing

## Summary

You've successfully deployed:

✅ Multi-tenant data ingestion API
✅ Event-driven processing pipeline
✅ Scalable serverless architecture
✅ Production-ready error handling

**Your API Endpoint:** `YOUR_API_ENDPOINT/ingest`

**Next Steps:**
1. ✅ Complete load testing
2. ✅ Record video walkthrough
3. ✅ Verify multi-tenant isolation
4. ✅ Submit your solution!

---

**Need help? Check:**
- `QUICK_START.md` for condensed version
- `AWS_DEPLOYMENT_GUIDE.md` for detailed reference
- `DEPLOYMENT_CHECKLIST.md` for pre-submission verification

**Congratulations! Your backend is live! 🚀**

