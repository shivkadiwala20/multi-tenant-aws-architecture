# Quick Start Checklist - Follow This Order!

Use this checklist to track your progress. Check off each item as you complete it.

## ✅ Phase 1: Account & Software Setup

- [ ] **1.1** Created AWS account at https://aws.amazon.com/free-tier/
- [ ] **1.2** Verified AWS account is active (can sign in)
- [ ] **1.3** Installed Node.js (version 20.x or higher)
  - Verify: `node --version` works
- [ ] **1.4** Verified npm is installed
  - Verify: `npm --version` works
- [ ] **1.5** Installed AWS CLI
  - Verify: `aws --version` works

**⏱️ Time: ~20 minutes**

---

## ✅ Phase 2: AWS Configuration

- [ ] **2.1** Created AWS Access Keys
  - Go to: AWS Console → Your Username → Security credentials
  - Create access key (save both keys securely!)
- [ ] **2.2** Configured AWS CLI
  - Run: `aws configure`
  - Enter: Access Key ID, Secret Key, Region (us-east-1), Format (json)
- [ ] **2.3** Verified AWS connection
  - Run: `aws sts get-caller-identity`
  - Should show your account info

**⏱️ Time: ~10 minutes**

---

## ✅ Phase 3: Project Setup

- [ ] **3.1** Located project folder (e.g., `D:\Shiv Task`)
- [ ] **3.2** Opened PowerShell in project folder
- [ ] **3.3** Verified project structure exists
  - Check: `lambda\ingestion` and `lambda\worker` folders exist

**⏱️ Time: ~5 minutes**

---

## ✅ Phase 4: Install Dependencies

- [ ] **4.1** Installed Ingestion Lambda dependencies
  ```powershell
  cd lambda\ingestion
  npm install
  cd ..\..
  ```
- [ ] **4.2** Installed Worker Lambda dependencies
  ```powershell
  cd lambda\worker
  npm install
  cd ..\..
  ```
- [ ] **4.3** Verified `node_modules` folders created in both Lambda directories

**⏱️ Time: ~5 minutes**

---

## ✅ Phase 5: Package Lambda Functions

- [ ] **5.1** Ran packaging script
  ```powershell
  .\scripts\package_lambdas.ps1
  ```
- [ ] **5.2** Verified `ingestion.zip` created in project root
- [ ] **5.3** Verified `worker.zip` created in project root

**⏱️ Time: ~3 minutes**

---

## ✅ Phase 6: Deploy Infrastructure

- [ ] **6.1** Opened CloudFormation Console
  - URL: https://console.aws.amazon.com/cloudformation/
- [ ] **6.2** Selected region: **us-east-1** (top right)
- [ ] **6.3** Created stack from template
  - Uploaded: `infrastructure\cloudformation\infrastructure.yaml`
  - Stack name: `robust-data-processor-production`
- [ ] **6.4** Checked "I acknowledge IAM resources" checkbox
- [ ] **6.5** Waited for stack creation (5-10 minutes)
- [ ] **6.6** Verified stack status: `CREATE_COMPLETE`

**⏱️ Time: ~10 minutes**

---

## ✅ Phase 7: Get API Endpoint

- [ ] **7.1** Opened CloudFormation stack outputs
  - Click stack → "Outputs" tab
- [ ] **7.2** Copied `ApiEndpoint` URL
- [ ] **7.3** Saved API endpoint URL for testing

**⏱️ Time: ~2 minutes**

---

## ✅ Phase 8: Upload Lambda Code

- [ ] **8.1** Opened Lambda Console
  - URL: https://console.aws.amazon.com/lambda/
- [ ] **8.2** Uploaded `ingestion.zip` to Ingestion Lambda
  - Function: `robust-data-processor-ingestion-production`
  - Upload from → .zip file → Select `ingestion.zip`
- [ ] **8.3** Uploaded `worker.zip` to Worker Lambda
  - Function: `robust-data-processor-worker-production`
  - Upload from → .zip file → Select `worker.zip`

**⏱️ Time: ~5 minutes**

---

## ✅ Phase 9: Verify Configuration

- [ ] **9.1** Checked Ingestion Lambda environment variables
  - Should have: `SQS_QUEUE_URL`
- [ ] **9.2** Checked Worker Lambda environment variables
  - Should have: `DYNAMODB_TABLE_NAME`

**⏱️ Time: ~3 minutes**

---

## ✅ Phase 10: Test API

- [ ] **10.1** Tested JSON ingestion
  - Should return: 202 Accepted
- [ ] **10.2** Tested TXT ingestion
  - Should return: 202 Accepted
- [ ] **10.3** Both tests passed successfully

**⏱️ Time: ~5 minutes**

---

## ✅ Phase 11: Verify Data Storage

- [ ] **11.1** Opened DynamoDB Console
  - URL: https://console.aws.amazon.com/dynamodb/
- [ ] **11.2** Waited 1-2 minutes for processing
- [ ] **11.3** Checked table: `robust-data-processor-logs-production`
- [ ] **11.4** Verified data appears in table
- [ ] **11.5** Verified multi-tenant isolation
  - Filter by tenant_id shows only that tenant's data

**⏱️ Time: ~5 minutes**

---

## ✅ Phase 12: Check Logs (Optional)

- [ ] **12.1** Checked Ingestion Lambda logs in CloudWatch
- [ ] **12.2** Checked Worker Lambda logs in CloudWatch
- [ ] **12.3** Verified no errors in logs

**⏱️ Time: ~5 minutes**

---

## 🎉 Deployment Complete!

**Total Time:** ~1.5 hours (for first-time setup)

**What You Have:**
- ✅ Fully deployed backend API
- ✅ Working `/ingest` endpoint
- ✅ Multi-tenant data storage
- ✅ Async processing pipeline
- ✅ Crash recovery enabled

**Next Steps:**
- Record video walkthrough
- Run load tests
- Submit your solution!

---

## 🆘 Stuck? Quick Help

**Issue with a step?**
- Check `COMPLETE_SETUP_GUIDE.md` for detailed instructions
- Check error messages in AWS Console
- Verify you're in the correct AWS region (us-east-1)

**Common Issues:**
- Access denied → Check AWS credentials
- Stack fails → Check CloudFormation Events tab
- API 500 error → Check Lambda logs

---

**You've got this! Follow the checklist step by step! 🚀**

