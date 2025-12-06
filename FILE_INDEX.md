# File Index - Complete Project Reference

This document lists all files in the project and their purpose.

## 📁 Project Structure

```
robust-data-processor/
│
├── 📄 Documentation Files
│   ├── README.md                    # Main project documentation
│   ├── AWS_DEPLOYMENT_GUIDE.md      # Detailed deployment guide
│   ├── AWS_STEP_BY_STEP_GUIDE.md    # Step-by-step AWS deployment (START HERE!)
│   ├── QUICK_START.md               # 30-minute quick start guide
│   ├── ARCHITECTURE_DIAGRAM.md      # Visual architecture explanation
│   ├── DEPLOYMENT_CHECKLIST.md      # Pre-submission checklist
│   ├── PROJECT_SUMMARY.md           # Project overview
│   └── FILE_INDEX.md                # This file
│
├── 📁 Lambda Functions
│   ├── lambda/
│   │   ├── ingestion/
│   │   │   ├── ingestion_handler.py    # API endpoint handler
│   │   │   └── requirements.txt        # Python dependencies (boto3)
│   │   └── worker/
│   │       ├── worker_handler.py       # Background processor
│   │       └── requirements.txt        # Python dependencies (boto3)
│
├── 📁 Infrastructure as Code
│   ├── infrastructure/
│   │   ├── cloudformation/
│   │   │   └── infrastructure.yaml     # CloudFormation template (recommended)
│   │   └── terraform/
│   │       ├── main.tf                 # Terraform main configuration
│   │       ├── variables.tf            # Terraform variables
│   │       └── outputs.tf              # Terraform outputs
│
├── 📁 Scripts
│   ├── scripts/
│   │   ├── package_lambdas.ps1        # Package Lambda functions (Windows)
│   │   ├── package_lambdas.sh         # Package Lambda functions (Linux/Mac)
│   │   ├── test_api.ps1               # Test API endpoints
│   │   └── load_test.ps1              # Load testing script
│
└── 📄 Configuration Files
    ├── .gitignore                     # Git ignore patterns
    └── extract_pdf.py                 # Temporary PDF extraction script
```

## 📚 Documentation Files Explained

### README.md
**Purpose:** Main project documentation  
**Contains:**
- Architecture overview
- Data flow diagrams
- Component descriptions
- Local testing instructions
- Project structure

**When to read:** Start here for overall understanding

### AWS_STEP_BY_STEP_GUIDE.md ⭐
**Purpose:** Complete step-by-step AWS deployment guide  
**Contains:**
- Prerequisites setup
- AWS account creation
- AWS CLI configuration
- CloudFormation deployment
- Lambda code upload
- Testing instructions
- Troubleshooting

**When to read:** Follow this for deployment (START HERE!)

### AWS_DEPLOYMENT_GUIDE.md
**Purpose:** Detailed deployment reference  
**Contains:**
- Complete deployment steps
- Testing procedures
- Monitoring setup
- Cost information
- Cleanup instructions

**When to read:** Reference guide during deployment

### QUICK_START.md
**Purpose:** 30-minute deployment guide  
**Contains:**
- Condensed deployment steps
- Quick commands
- Essential testing

**When to read:** If you're experienced and want speed

### ARCHITECTURE_DIAGRAM.md
**Purpose:** Visual architecture explanation  
**Contains:**
- High-level architecture diagrams
- Data flow explanations
- Multi-tenant structure
- Scalability details
- Cost breakdown

**When to read:** Understand how the system works

### DEPLOYMENT_CHECKLIST.md
**Purpose:** Pre-submission verification  
**Contains:**
- Complete checklist of requirements
- Testing verification
- Health check commands

**When to read:** Before submitting your solution

### PROJECT_SUMMARY.md
**Purpose:** Project overview  
**Contains:**
- What the project does
- Key components
- Requirements checklist
- Next steps

**When to read:** Quick overview of the project

## 💻 Lambda Function Files

### lambda/ingestion/ingestion_handler.py
**Purpose:** API Gateway handler for `/ingest` endpoint  
**Functionality:**
- Receives JSON and TXT requests
- Validates input data
- Normalizes data format
- Publishes to SQS queue
- Returns 202 Accepted (non-blocking)

**Key Features:**
- Multi-format support (JSON/TXT)
- Header extraction (X-Tenant-ID)
- Error handling
- Base64 decoding support

### lambda/ingestion/requirements.txt
**Purpose:** Python dependencies for ingestion Lambda  
**Dependencies:**
- boto3 (AWS SDK)

### lambda/worker/worker_handler.py
**Purpose:** Background worker that processes messages  
**Functionality:**
- Triggered by SQS messages
- Simulates heavy processing (0.05s per character)
- Applies data transformations
- Stores results in DynamoDB
- Implements idempotency

**Key Features:**
- Batch processing (up to 10 messages)
- Crash recovery (idempotency check)
- Error handling
- Logging

### lambda/worker/requirements.txt
**Purpose:** Python dependencies for worker Lambda  
**Dependencies:**
- boto3 (AWS SDK)

## 🏗️ Infrastructure Files

### infrastructure/cloudformation/infrastructure.yaml
**Purpose:** CloudFormation template (recommended)  
**Creates:**
- API Gateway REST API
- Ingestion Lambda function
- Worker Lambda function
- SQS queue + Dead Letter Queue
- DynamoDB table
- IAM roles and policies
- Event Source Mapping

**Usage:** Upload to AWS CloudFormation Console

### infrastructure/terraform/main.tf
**Purpose:** Terraform main configuration  
**Creates:** Same resources as CloudFormation  
**Usage:** For Terraform users (advanced)

### infrastructure/terraform/variables.tf
**Purpose:** Terraform variable definitions  
**Variables:**
- aws_region
- project_name
- environment
- Lambda zip file paths

### infrastructure/terraform/outputs.tf
**Purpose:** Terraform output values  
**Outputs:**
- API endpoint URL
- SQS queue URL
- DynamoDB table name
- Lambda ARNs

## 🛠️ Script Files

### scripts/package_lambdas.ps1
**Purpose:** Package Lambda functions (Windows)  
**Action:**
- Installs dependencies
- Creates ingestion.zip
- Creates worker.zip

**Usage:** Run from project root: `.\scripts\package_lambdas.ps1`

### scripts/package_lambdas.sh
**Purpose:** Package Lambda functions (Linux/Mac)  
**Action:** Same as PowerShell version  
**Usage:** `chmod +x scripts/package_lambdas.sh && ./scripts/package_lambdas.sh`

### scripts/test_api.ps1
**Purpose:** Test API endpoints  
**Tests:**
- JSON ingestion
- TXT ingestion

**Usage:** `.\scripts\test_api.ps1 -ApiUrl "YOUR_API_URL/ingest"`

### scripts/load_test.ps1
**Purpose:** Load test the API  
**Features:**
- Sends configurable number of requests
- Mixes JSON and TXT requests
- Reports success/failure rates
- Calculates RPM

**Usage:** `.\scripts\load_test.ps1 -ApiUrl "YOUR_API_URL/ingest" -TotalRequests 1000`

## 📋 Configuration Files

### .gitignore
**Purpose:** Git ignore patterns  
**Ignores:**
- Python cache files
- Lambda zip packages
- IDE files
- AWS credentials
- Terraform state files

## 🚀 Quick Start Guide

### For First-Time Deployment:

1. **Read:** `AWS_STEP_BY_STEP_GUIDE.md` (complete walkthrough)
2. **Package:** Run `scripts/package_lambdas.ps1`
3. **Deploy:** Upload CloudFormation template
4. **Update:** Upload Lambda code packages
5. **Test:** Use `scripts/test_api.ps1`
6. **Verify:** Check DynamoDB console

### For Quick Reference:

- **Deployment:** `AWS_STEP_BY_STEP_GUIDE.md`
- **Architecture:** `ARCHITECTURE_DIAGRAM.md`
- **Testing:** `DEPLOYMENT_CHECKLIST.md`
- **Overview:** `PROJECT_SUMMARY.md`

## 📖 Reading Order

1. **README.md** - Understand the project
2. **ARCHITECTURE_DIAGRAM.md** - Understand the system
3. **AWS_STEP_BY_STEP_GUIDE.md** - Deploy the system
4. **DEPLOYMENT_CHECKLIST.md** - Verify everything works
5. **AWS_DEPLOYMENT_GUIDE.md** - Reference as needed

## 🎯 Key Files for Submission

Required for submission:
- ✅ Lambda function code (`lambda/` directory)
- ✅ Infrastructure code (`infrastructure/` directory)
- ✅ README.md with architecture diagram
- ✅ Your live API endpoint URL
- ✅ Video walkthrough (3-5 minutes)

Optional but recommended:
- ✅ All documentation files
- ✅ Test scripts
- ✅ Deployment guide

---

**Need to find something? Use this index as your map! 🗺️**

