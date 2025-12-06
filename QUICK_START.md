# Quick Start Guide

Get your Robust Data Processor up and running in AWS in 30 minutes!

## Prerequisites Checklist

- [ ] AWS Account (https://aws.amazon.com/free-tier/)
- [ ] AWS CLI installed and configured (`aws configure`)
- [ ] Node.js 20.x+ installed
- [ ] npm installed

## Step-by-Step Deployment

### 1. Package Lambda Functions (5 minutes)

**Windows PowerShell:**
```powershell
# From project root
.\scripts\package_lambdas.ps1
```

**Linux/Mac:**
```bash
chmod +x scripts/package_lambdas.sh
./scripts/package_lambdas.sh
```

This creates `ingestion.zip` and `worker.zip` in the project root.

### 2. Deploy Infrastructure via CloudFormation (10 minutes)

#### Option A: AWS Console (Easiest)

1. Open https://console.aws.amazon.com/cloudformation/
2. Click "Create stack" → "With new resources"
3. Choose "Upload a template file"
4. Upload: `infrastructure/cloudformation/infrastructure.yaml`
5. Stack name: `robust-data-processor-production`
6. Parameters (leave defaults):
   - ProjectName: `robust-data-processor`
   - Environment: `production`
7. Check "I acknowledge that AWS CloudFormation might create IAM resources"
8. Click "Create stack"
9. Wait 5-10 minutes for stack creation

#### Option B: AWS CLI

```bash
aws cloudformation create-stack \
  --stack-name robust-data-processor-production \
  --template-body file://infrastructure/cloudformation/infrastructure.yaml \
  --parameters ParameterKey=ProjectName,ParameterValue=robust-data-processor \
               ParameterKey=Environment,ParameterValue=production \
  --capabilities CAPABILITY_NAMED_IAM
```

### 3. Get Your API Endpoint (1 minute)

After CloudFormation completes:

```bash
aws cloudformation describe-stacks \
  --stack-name robust-data-processor-production \
  --query 'Stacks[0].Outputs[?OutputKey==`ApiEndpoint`].OutputValue' \
  --output text
```

Or in AWS Console:
- CloudFormation → Your Stack → "Outputs" tab
- Copy `ApiEndpoint` value

### 4. Upload Lambda Code (5 minutes)

**Ingestion Lambda:**
```bash
aws lambda update-function-code \
  --function-name robust-data-processor-ingestion-production \
  --zip-file fileb://ingestion.zip
```

**Worker Lambda:**
```bash
aws lambda update-function-code \
  --function-name robust-data-processor-worker-production \
  --zip-file fileb://worker.zip
```

**Or via AWS Console:**
1. Lambda → `robust-data-processor-ingestion-production`
2. "Code" tab → "Upload from" → ".zip file"
3. Upload `ingestion.zip`
4. Repeat for worker Lambda with `worker.zip`

### 5. Test Your API (2 minutes)

Replace `YOUR_API_URL` with your endpoint from Step 3:

**Test JSON:**
```bash
curl -X POST "YOUR_API_URL/ingest" \
  -H "Content-Type: application/json" \
  -d '{"tenant_id": "acme", "log_id": "test-001", "text": "User 555-0199 accessed system"}'
```

**Test TXT:**
```bash
curl -X POST "YOUR_API_URL/ingest" \
  -H "Content-Type: text/plain" \
  -H "X-Tenant-ID: beta_inc" \
  -d "User 555-0123 accessed database"
```

**Or use PowerShell script:**
```powershell
.\scripts\test_api.ps1 -ApiUrl "YOUR_API_URL/ingest"
```

### 6. Verify Data in DynamoDB (2 minutes)

1. Open DynamoDB Console: https://console.aws.amazon.com/dynamodb/
2. Tables → `robust-data-processor-logs-production`
3. Click "Explore table items"
4. Filter by `tenant_id = "acme"` or `"beta_inc"`
5. Verify your logs are stored!

## Load Testing (Optional)

Test with 1000 requests:

```powershell
.\scripts\load_test.ps1 -ApiUrl "YOUR_API_URL/ingest" -TotalRequests 1000
```

## Monitoring

- **CloudWatch Logs**: View Lambda execution logs
- **CloudWatch Metrics**: Monitor API Gateway, Lambda, SQS metrics
- **DynamoDB Console**: View stored data

## Troubleshooting

**API returns 500?**
- Check Ingestion Lambda logs in CloudWatch
- Verify `SQS_QUEUE_URL` environment variable

**Messages not processing?**
- Check Worker Lambda logs
- Verify SQS Event Source Mapping is enabled

**Need help?**
- Check full deployment guide: `AWS_DEPLOYMENT_GUIDE.md`
- Review architecture: `ARCHITECTURE_DIAGRAM.md`

## Next Steps

1. ✅ Test both JSON and TXT ingestion
2. ✅ Verify multi-tenant isolation in DynamoDB
3. ✅ Run load test (1000 requests)
4. ✅ Create video walkthrough
5. ✅ Submit your API endpoint!

## Cleanup

Delete everything when done testing:

```bash
aws cloudformation delete-stack \
  --stack-name robust-data-processor-production
```

---

**That's it! You're ready to process data at scale! 🚀**

