# Deployment Checklist

Use this checklist to ensure you complete all required steps for the Robust Data Processor task.

## Pre-Deployment

- [ ] AWS Account created and verified
- [ ] AWS CLI installed and configured (`aws configure`)
- [ ] Python 3.11+ installed
- [ ] Project code reviewed and understood

## Infrastructure Setup

- [ ] CloudFormation stack created successfully
- [ ] All resources created (API Gateway, Lambda, SQS, DynamoDB)
- [ ] Stack status: `CREATE_COMPLETE`
- [ ] API endpoint URL copied from CloudFormation outputs

## Lambda Functions

- [ ] Ingestion Lambda code packaged (`ingestion.zip`)
- [ ] Worker Lambda code packaged (`worker.zip`)
- [ ] Ingestion Lambda code uploaded to AWS
- [ ] Worker Lambda code uploaded to AWS
- [ ] Environment variables verified:
  - [ ] Ingestion Lambda: `SQS_QUEUE_URL`
  - [ ] Worker Lambda: `DYNAMODB_TABLE_NAME`

## API Testing

### JSON Ingestion
- [ ] Test JSON request sent successfully
- [ ] Received 202 Accepted response
- [ ] Response contains tenant_id and log_id

### TXT Ingestion
- [ ] Test TXT request sent successfully
- [ ] Used X-Tenant-ID header
- [ ] Received 202 Accepted response

### Error Handling
- [ ] Tested missing tenant_id (should return 400)
- [ ] Tested invalid JSON (should return 400)
- [ ] Tested missing X-Tenant-ID header for TXT (should return 400)

## Data Verification

- [ ] DynamoDB table exists: `robust-data-processor-logs-production`
- [ ] Data stored after processing (wait 1-2 minutes)
- [ ] Multi-tenant isolation verified:
  - [ ] Query by `tenant_id = "acme"` returns only acme logs
  - [ ] Query by `tenant_id = "beta_inc"` returns only beta_inc logs
  - [ ] No cross-tenant data leakage

## Load Testing

- [ ] Sent 100+ requests successfully
- [ ] API responds with 202 for all requests (no timeouts)
- [ ] No errors in CloudWatch logs
- [ ] All messages processed and stored in DynamoDB

## Performance Verification

- [ ] API Gateway metrics show successful requests
- [ ] Lambda invocations tracked in CloudWatch
- [ ] SQS queue depth stays low (messages processed quickly)
- [ ] DynamoDB writes successful

## Architecture Verification

- [ ] API Gateway → Ingestion Lambda flow works
- [ ] Ingestion Lambda → SQS flow works
- [ ] SQS → Worker Lambda flow works (Event Source Mapping)
- [ ] Worker Lambda → DynamoDB flow works
- [ ] Dead Letter Queue configured
- [ ] Point-in-time recovery enabled on DynamoDB

## Crash Recovery (Bonus)

- [ ] Understand visibility timeout mechanism
- [ ] Understand idempotency check in worker
- [ ] Documented crash recovery strategy in README

## Documentation

- [ ] README.md completed with:
  - [ ] Architecture diagram
  - [ ] API usage examples
  - [ ] Testing instructions
- [ ] AWS_DEPLOYMENT_GUIDE.md reviewed
- [ ] ARCHITECTURE_DIAGRAM.md reviewed

## Video Walkthrough Preparation

- [ ] Screenshot/screen recording software ready
- [ ] Plan to show:
  - [ ] CloudFormation stack in AWS Console
  - [ ] API Gateway endpoint
  - [ ] SQS queue (messages in flight)
  - [ ] Lambda functions and their logs
  - [ ] DynamoDB table structure
  - [ ] Multi-tenant data isolation
  - [ ] A live request → API → Database flow

## Final Checks

- [ ] API endpoint is publicly accessible (no auth)
- [ ] All resources use serverless (no EC2/always-on VMs)
- [ ] Multi-tenant structure uses partition key (tenant_id)
- [ ] Code follows best practices
- [ ] Error handling implemented
- [ ] Logging implemented (CloudWatch)

## Submission

- [ ] API endpoint URL ready to share
- [ ] Video walkthrough recorded (3-5 minutes)
- [ ] Code pushed to repository (if applicable)
- [ ] README contains all required information

## Post-Submission

- [ ] Monitor for any issues during evaluation
- [ ] Keep resources running until evaluation complete
- [ ] Clean up resources after evaluation (delete CloudFormation stack)

---

## Quick Health Check Commands

```bash
# Check API is responding
curl -X POST "YOUR_API_URL/ingest" \
  -H "Content-Type: application/json" \
  -d '{"tenant_id": "health", "log_id": "check", "text": "test"}'

# Check DynamoDB item count
aws dynamodb scan \
  --table-name robust-data-processor-logs-production \
  --select COUNT

# Check Lambda function status
aws lambda get-function \
  --function-name robust-data-processor-ingestion-production

# Check SQS queue attributes
aws sqs get-queue-attributes \
  --queue-url YOUR_QUEUE_URL \
  --attribute-names All
```

---

**Checklist complete? You're ready to submit! 🎉**

