# Complete Setup Guide - From Scratch to Deployed

This is your **complete step-by-step guide** to set up and deploy the Robust Data Processor from absolutely nothing to a fully working system on AWS.

## 🎯 What You'll Build

A scalable backend API that:

- Accepts JSON and TXT data via `/ingest` endpoint
- Processes data asynchronously
- Stores data with multi-tenant isolation
- Handles 1000+ requests per minute
- Recovers from crashes automatically

## 📋 Prerequisites Checklist

Before starting, make sure you have:

- [ ] A computer (Windows/Mac/Linux)
- [ ] Internet connection
- [ ] Email address (for AWS account)
- [ ] Credit card (for AWS account verification - won't be charged in free tier)

---

## STEP 1: Create AWS Account (15 minutes)

### Why AWS Account?

AWS (Amazon Web Services) is where we'll host your backend. The free tier covers everything you need for testing.

### Step-by-Step:

1. **Go to AWS Website**

   - Open browser and go to: https://aws.amazon.com/free-tier/
   - Click the **"Create a Free Account"** button

2. **Enter Your Email**

   - Enter your email address
   - Choose a password (save it securely!)
   - Click "Continue"

3. **Account Information**

   - Enter your full name
   - Choose a password
   - Click "Create Account"

4. **Contact Information**

   - Enter your phone number
   - Choose your country
   - Click "Continue"

5. **Payment Information** ⚠️

   - Enter credit card details (required for verification)
   - **Don't worry**: Free tier won't charge you
   - AWS will verify your card but won't charge anything
   - Click "Secure Submit"

6. **Identity Verification**

   - AWS will call your phone
   - Enter the verification code they provide
   - Or choose text message option

7. **Support Plan**

   - Choose "Basic Plan" (Free)
   - Click "Complete sign up"

8. **Wait for Activation**
   - Wait 2-5 minutes for account activation
   - You'll receive a confirmation email
   - Once active, you can sign in!

**✅ Checkpoint**: You should be able to sign in at https://console.aws.amazon.com/

---

## STEP 2: Install Required Software

### 2.1 Install Node.js

**What is Node.js?**
Node.js is the runtime we'll use for our Lambda functions. It's like the engine that runs our code.

**Windows:**

1. Go to: https://nodejs.org/
2. Click the green **"LTS"** button (recommended version)
3. Download the `.msi` file
4. Run the installer
5. **Important**: Check "Add to PATH" during installation
6. Click "Next" through all prompts
7. Click "Finish"

**Verify Installation:**

1. Open **PowerShell** (search for "PowerShell" in Start menu)
2. Type these commands:
   ```powershell
   node --version
   npm --version
   ```
3. You should see version numbers (like `v20.x.x` and `10.x.x`)
4. If you see errors, restart your computer and try again

**Mac:**

1. Open Terminal
2. Type: `brew install node`
3. Wait for installation
4. Verify: `node --version` and `npm --version`

**Linux:**

1. Open Terminal
2. Run these commands:
   ```bash
   curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
   sudo apt-get install -y nodejs
   ```
3. Verify: `node --version` and `npm --version`

**✅ Checkpoint**: Both `node` and `npm` commands work without errors

---

### 2.2 Install AWS CLI

**What is AWS CLI?**
AWS Command Line Interface lets you control AWS from your computer's terminal.

**Windows:**

1. Go to: https://awscli.amazonaws.com/AWSCLIV2.msi
2. Download the installer
3. Run the installer
4. Click "Next" through all prompts
5. Click "Finish"

**Verify Installation:**

1. Open PowerShell
2. Type: `aws --version`
3. You should see something like: `aws-cli/2.x.x`

**Mac:**

1. Open Terminal
2. Type: `brew install awscli`
3. Verify: `aws --version`

**Linux:**

1. Open Terminal
2. Run:
   ```bash
   curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
   unzip awscliv2.zip
   sudo ./aws/install
   ```
3. Verify: `aws --version`

**✅ Checkpoint**: `aws --version` command works

---

## STEP 3: Configure AWS CLI

Now we need to connect your computer to your AWS account.

### Step-by-Step:

1. **Get AWS Access Keys**

   a. Sign in to AWS Console: https://console.aws.amazon.com/

   b. Click on your username (top right) → **"Security credentials"**

   c. Scroll down to **"Access keys"** section

   d. Click **"Create access key"**

   e. Select **"Command Line Interface (CLI)"**

   f. Check the confirmation box and click **"Next"**

   g. Add description: "Robust Data Processor Project"

   h. Click **"Create access key"**

   i. **IMPORTANT**: You'll see:

   - **Access Key ID**: Copy this (looks like: `AKIAIOSFODNN7EXAMPLE`)
   - **Secret Access Key**: Click "Show" and copy this (looks like: `wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY`)

   j. **SAVE THESE**: Write them down or save in a secure place. You can't see the secret key again!

   k. Click **"Done"**

2. **Configure AWS CLI on Your Computer**

   a. Open PowerShell (Windows) or Terminal (Mac/Linux)

   b. Type: `aws configure`

   c. It will ask 4 questions:

   **AWS Access Key ID:**

   - Paste your Access Key ID (from step 1.i)
   - Press Enter

   **AWS Secret Access Key:**

   - Paste your Secret Access Key (from step 1.i)
   - Press Enter

   **Default region name:**

   - Type: `us-east-1`
   - Press Enter
   - (This is the cheapest AWS region)

   **Default output format:**

   - Type: `json`
   - Press Enter

3. **Verify Configuration**

   Type: `aws sts get-caller-identity`

   You should see your AWS account information. If you see an error, check your access keys.

**✅ Checkpoint**: AWS CLI is configured and can connect to your account

---

## STEP 4: Download/Prepare Your Project

### Option A: If You Have the Project Files

1. Make sure all project files are in a folder (like `D:\Shiv Task`)

2. Open PowerShell in that folder:

   - Right-click in the folder
   - Select "Open in Terminal" or "Open PowerShell window here"
   - Or navigate: `cd "D:\Shiv Task"`

3. Verify project structure:
   ```powershell
   ls lambda
   ```
   You should see `ingestion` and `worker` folders

### Option B: If You Need to Set Up Project

1. Create a project folder: `D:\Shiv Task` (or any name you want)

2. Make sure all files from the project are in this folder

**✅ Checkpoint**: You're in the project folder and can see the `lambda` directory

---

## STEP 5: Install Node.js Dependencies

Before packaging, we need to install AWS SDK in each Lambda function.

### Step-by-Step:

1. **Install Dependencies for Ingestion Lambda**

   ```powershell
   cd lambda\ingestion
   npm install
   cd ..\..
   ```

   Wait for it to finish. You should see:

   - `node_modules` folder created
   - Packages being downloaded
   - "added X packages" message

2. **Install Dependencies for Worker Lambda**

   ```powershell
   cd lambda\worker
   npm install
   cd ..\..
   ```

   Wait for it to finish.

**✅ Checkpoint**: Both Lambda folders have `node_modules` folder

---

## STEP 6: Package Lambda Functions

Now we'll create deployment packages (zip files) for each Lambda function.

### Option A: Using the Script (Easiest)

```powershell
# Make sure you're in project root (D:\Shiv Task)
.\scripts\package_lambdas.ps1
```

This script will:

- Clean old packages
- Install dependencies
- Create `ingestion.zip` and `worker.zip`

Wait for completion. You should see:

- "Packaging Ingestion Lambda..."
- "Packaging Worker Lambda..."
- "Packaging complete!"

### Option B: Manual Packaging

If the script doesn't work, do it manually:

```powershell
# Package Ingestion Lambda
cd lambda\ingestion
Compress-Archive -Path * -DestinationPath ..\..\ingestion.zip -Force
cd ..\..

# Package Worker Lambda
cd lambda\worker
Compress-Archive -Path * -DestinationPath ..\..\worker.zip -Force
cd ..\..
```

**✅ Checkpoint**: You have `ingestion.zip` and `worker.zip` in your project root

---

## STEP 7: Deploy Infrastructure (CloudFormation)

CloudFormation will create all AWS resources automatically.

### Step-by-Step:

1. **Open AWS CloudFormation Console**

   - Go to: https://console.aws.amazon.com/cloudformation/
   - Make sure you're in the correct region: **us-east-1** (top right)

2. **Create Stack**

   - Click the **"Create stack"** button
   - Select **"With new resources (standard)"**

3. **Specify Template**

   - Select **"Upload a template file"**
   - Click **"Choose file"**
   - Navigate to your project folder
   - Select: `infrastructure\cloudformation\infrastructure.yaml`
   - Click **"Open"**
   - Click **"Next"**

4. **Specify Stack Details**

   - **Stack name**: `robust-data-processor-production`
   - **Parameters** (leave defaults):
     - ProjectName: `robust-data-processor`
     - Environment: `production`
   - Click **"Next"**

5. **Configure Stack Options**

   - Leave everything as default
   - Click **"Next"**

6. **Review**

   - Scroll down to the bottom
   - **Important**: Check the box: **"I acknowledge that AWS CloudFormation might create IAM resources"**
   - Click **"Create stack"**

7. **Wait for Creation** (5-10 minutes)
   - You'll see the stack being created
   - Status will show: `CREATE_IN_PROGRESS`
   - Watch the "Events" tab to see progress
   - When done, status changes to: `CREATE_COMPLETE`

**✅ Checkpoint**: Stack creation completes successfully

---

## STEP 8: Get Your API Endpoint

After CloudFormation completes, get your API URL.

1. **In CloudFormation Console:**
   - Click on your stack: `robust-data-processor-production`
   - Click the **"Outputs"** tab
   - Look for `ApiEndpoint`
   - Copy the URL (looks like: `https://abc123.execute-api.us-east-1.amazonaws.com/production/ingest`)
   - **Save this URL** - you'll need it!

**✅ Checkpoint**: You have your API endpoint URL

---

## STEP 9: Upload Lambda Code

Now we need to upload the actual Lambda function code.

### Upload Ingestion Lambda:

1. **Go to Lambda Console**

   - Go to: https://console.aws.amazon.com/lambda/
   - Click on function: `robust-data-processor-ingestion-production`

2. **Upload Code**

   - Scroll to **"Code source"** section
   - Click **"Upload from"** dropdown
   - Select **".zip file"**
   - Click **"Upload"**
   - Navigate to your project folder
   - Select `ingestion.zip`
   - Click **"Open"**
   - Click **"Save"**

3. **Wait for Upload** (1-2 minutes)
   - You'll see "Uploading..." then "Upload complete"

### Upload Worker Lambda:

1. **Go to Lambda Console**

   - Click on function: `robust-data-processor-worker-production`

2. **Upload Code**
   - Same process as above
   - Upload `worker.zip`

**✅ Checkpoint**: Both Lambda functions have code uploaded

---

## STEP 10: Verify Environment Variables

Check that Lambda functions have correct environment variables.

### Ingestion Lambda:

1. Go to function: `robust-data-processor-ingestion-production`
2. Click **"Configuration"** tab
3. Click **"Environment variables"** (left sidebar)
4. Verify: `SQS_QUEUE_URL` is set (should have a URL)

### Worker Lambda:

1. Go to function: `robust-data-processor-worker-production`
2. Click **"Configuration"** tab
3. Click **"Environment variables"** (left sidebar)
4. Verify: `DYNAMODB_TABLE_NAME` is set (should be: `robust-data-processor-logs-production`)

**✅ Checkpoint**: Environment variables are set correctly

---

## STEP 11: Test Your API

Now let's test if everything works!

### Test JSON Ingestion:

Open PowerShell and run (replace `YOUR_API_URL` with your endpoint):

```powershell
$apiUrl = "YOUR_API_URL/ingest"
$body = @{
    tenant_id = "acme"
    log_id = "test-001"
    text = "User 555-0199 accessed the system at 10:00 AM"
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

### Test TXT Ingestion:

```powershell
$apiUrl = "YOUR_API_URL/ingest"
$headers = @{
    "Content-Type" = "text/plain"
    "X-Tenant-ID" = "beta_inc"
}
$body = "User 555-0123 accessed the database at 11:30 AM"

Invoke-RestMethod -Uri $apiUrl -Method Post -Headers $headers -Body $body
```

**Expected Response:**

```json
{
  "message": "Request accepted for processing",
  "tenant_id": "beta_inc",
  "log_id": "log_..."
}
```

**✅ Checkpoint**: Both tests return 202 Accepted

---

## STEP 12: Verify Data in DynamoDB

Let's check if data was stored correctly.

1. **Go to DynamoDB Console**

   - Go to: https://console.aws.amazon.com/dynamodb/
   - Make sure region is: **us-east-1**

2. **View Table**

   - Click **"Tables"** in left sidebar
   - Click on: `robust-data-processor-logs-production`

3. **Explore Items**

   - Wait 1-2 minutes (processing takes time)
   - Click **"Explore table items"** button
   - You should see your test data!

4. **Verify Multi-Tenant Isolation**
   - Use filter: `tenant_id = "acme"`
   - Should only show acme logs
   - Change filter to: `tenant_id = "beta_inc"`
   - Should only show beta_inc logs

**✅ Checkpoint**: Data is stored with tenant isolation

---

## STEP 13: Check Logs (Optional but Recommended)

Verify everything is working by checking Lambda logs.

1. **Ingestion Lambda Logs**

   - Go to Lambda Console
   - Click: `robust-data-processor-ingestion-production`
   - Click **"Monitor"** tab
   - Click **"View CloudWatch logs"**
   - You should see successful invocations

2. **Worker Lambda Logs**
   - Go to Lambda Console
   - Click: `robust-data-processor-worker-production`
   - Click **"Monitor"** tab
   - Click **"View CloudWatch logs"**
   - You should see processing messages

**✅ Checkpoint**: Logs show successful processing

---

## STEP 14: Run Load Test (Optional)

Test if your API can handle high traffic.

Use the provided script:

```powershell
.\scripts\load_test.ps1 -ApiUrl "YOUR_API_URL/ingest" -TotalRequests 100
```

Start with 100 requests, then increase to 1000.

**✅ Checkpoint**: API handles load without errors

---

## 🎉 Success Checklist

You've successfully deployed when:

- [x] AWS account created and verified
- [x] Node.js and AWS CLI installed
- [x] AWS CLI configured
- [x] Lambda functions packaged
- [x] CloudFormation stack created
- [x] Lambda code uploaded
- [x] API endpoint working
- [x] JSON test passes (202 Accepted)
- [x] TXT test passes (202 Accepted)
- [x] Data stored in DynamoDB
- [x] Multi-tenant isolation verified

---

## 🆘 Troubleshooting

### Issue: "Access Denied" Error

**Solution**: Check your AWS credentials are correct: `aws configure`

### Issue: Stack Creation Fails

**Solution**: Check the "Events" tab in CloudFormation for error details

### Issue: API Returns 500 Error

**Solution**:

- Check CloudWatch logs for Ingestion Lambda
- Verify Lambda code was uploaded correctly
- Check environment variables

### Issue: No Data in DynamoDB

**Solution**:

- Wait 1-2 minutes (processing takes time)
- Check Worker Lambda logs for errors
- Verify Worker Lambda has DynamoDB permissions

### Issue: "Function not found"

**Solution**: Make sure you're in the correct AWS region (us-east-1)

---

## 📚 Next Steps

1. ✅ Test both JSON and TXT endpoints
2. ✅ Verify multi-tenant isolation
3. ✅ Run load tests
4. ✅ Record video walkthrough
5. ✅ Submit your solution!

---

## 💰 Cost Check

Check your AWS billing:

1. Go to: https://console.aws.amazon.com/billing/
2. Click "Cost Explorer"
3. Should be **$0** (within free tier)

**Free Tier Limits:**

- Lambda: 1M requests/month FREE
- API Gateway: 1M requests/month FREE
- SQS: 1M requests/month FREE
- DynamoDB: 25GB storage FREE

---

## 📞 Quick Reference

**Your API Endpoint:**

```
https://[api-id].execute-api.us-east-1.amazonaws.com/production/ingest
```

**Important URLs:**

- AWS Console: https://console.aws.amazon.com/
- Lambda: https://console.aws.amazon.com/lambda/
- DynamoDB: https://console.aws.amazon.com/dynamodb/
- CloudFormation: https://console.aws.amazon.com/cloudformation/
- CloudWatch Logs: https://console.aws.amazon.com/cloudwatch/

---

**Congratulations! Your backend is live! 🚀**

If you get stuck at any step, check the error message and refer to the troubleshooting section above.
