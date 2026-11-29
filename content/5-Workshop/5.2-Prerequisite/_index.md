---
title: "5.2 Prepare AWS Console"
weight: 2
draft: false
---

## 5.2.1 Prepare AWS Console

Create regional resources in US East (N. Virginia), `us-east-1`. Use the prefix `flashrush-manual-` to identify lab resources. Replace YOUR_AWS_ACCOUNT_ID in policy templates with your 12-digit AWS account ID.

### 5.2.1.1 Sign in to the correct account and Region

1. Open [Console us-east-1](https://us-east-1.console.aws.amazon.com/console/home?region=us-east-1#).

2. Sign in with the assigned IAM user. If prompted to change the initial password, do so on the AWS website.

3. Open the account menu at the top right and verify Account ID **YOUR_AWS_ACCOUNT_ID**.

4. In the Region menu, select **US East N. Virginia us-east-1**.

5. Use the search bar to open each service. Multiple tabs can help when copying ARNs and URLs between configuration pages.

6. This Console lab does not require access keys. Do not store passwords in Lambda, S3, or .env files.

IAM and CloudFront are global services. Keep regional services in us-east-1 throughout the lab.

### 5.2.1.2 Resource names and inventory

| Group | Lab resource names |
|---|---|
| DynamoDB | flashrush-manual-products; flashrush-manual-orders; flashrush-manual-campaigns; flashrush-manual-customers; flashrush-manual-business |
| SQS | flashrush-manual-orders; flashrush-manual-dlq |
| IAM | flashrush-manual-api-role; flashrush-manual-worker-role |
| Lambda | flashrush-manual-api; flashrush-manual-worker |
| API Gateway | flashrush-manual-api |
| S3 | flashrush-manual-web-YOUR_AWS_ACCOUNT_ID-us-east-1 |
| CloudFront OAC and Function | flashrush-manual-oac; flashrush-manual-spa-rewrite |
| SNS | flashrush-manual-alerts |

Before choosing Create, search for the resource name to avoid duplicates. Where supported, add Project=FLASHRUSH and Environment=manual tags. An SQS queue and DynamoDB table may share a name because they belong to different services.

Keep a local inventory and update it after each step. Record the five table ARNs, main queue URL/ARN, DLQ ARN, and two IAM role ARNs. Also record the API endpoint, CloudFront Distribution ID and domain, and SNS Topic ARN for later configuration. Do not include order tokens in shared notes.

### 5.2.1.3 Prepare the source code

The application directory is `<PATH_TO_APP_DIRECTORY>`, containing backend and frontend.

- In the Lambda editor, create app.py, business.py, customer.py, monitoring.py, and vouchers.py at the root. Take all five modules from the same commit. Use app.api for the API handler and app.worker for the Worker.

- Once you have the API URL, follow 5.4.1 to build frontend/dist locally and upload its files through the S3 Console.

- If reusing a previous dist build, verify the embedded API URL before uploading.

Open Service Quotas → AWS Lambda → Concurrent executions to check the account limit. This lab Worker processes at most 5 batches concurrently. The API and other applications share the quota, so check it before increasing load.

## 5.2.2 Preflight checklist

- [ ] The account can use DynamoDB, SQS, IAM, Lambda, API Gateway, S3, CloudFront, CloudWatch, SNS, and Cognito. Obtain role-creation or policy-editing permissions first if needed.
- [ ] Verify Account ID and select `us-east-1`.
- [ ] Check for existing `flashrush-manual-*` resources; do not overwrite another group’s resources.
- [ ] Plan cost monitoring and understand that budgets/alerts warn rather than automatically stop spending.
- [ ] Have `backend/app.py` and `frontend/` at the application root, and permission to run local build tools.
- [ ] Record resources to clean up in 5.6.

Continue to [5.3 Create AWS services]({{< relref "/5-Workshop/5.3-Infrastructure/" >}}) only after satisfying these conditions.

## Obtain the pinned source version

Use commit `a870b73bc225454d43b4394f975c00b210c8b50f` for both frontend and backend. It is pinned to match this guide and may differ from the latest main branch. If a local copy lacks a provenance manifest, obtain it again with Git. These commands download source locally; they do not create AWS resources:

```powershell
git clone https://github.com/kinnynee/FLASHRUSH-Serverless-Flash-Sale.git
Set-Location FLASHRUSH-Serverless-Flash-Sale
git checkout --detach a870b73bc225454d43b4394f975c00b210c8b50f
if ($LASTEXITCODE -ne 0) { throw 'Unable to obtain baseline' }
$workshopSha = git rev-parse HEAD
if ($LASTEXITCODE -ne 0 -or $workshopSha -ne 'a870b73bc225454d43b4394f975c00b210c8b50f') { throw 'Unexpected source revision' }
Set-Location FLASHRUSH-Serverless-Flash-Sale
Test-Path backend/app.py
Test-Path frontend/package-lock.json
```

Both Test-Path commands must return True. The nested FLASHRUSH-Serverless-Flash-Sale directory is the application root; preserve this structure. If you already have a clone, save your changes before checkout and do not run reset --hard.

Use Node.js 22.12 or later and npm ci to install dependencies from package-lock. Lambda uses Python 3.12. Git and Node.js are for source retrieval and local builds; provision infrastructure through the Console. This version requires Products, Orders, Campaigns, Customers, and Business tables, Cognito, all public/protected routes, and five Lambda modules. Configure them before testing.

Use the flashrush-manual resource prefix. If sharing an account, agree on naming with the account owner before creating resources. Follow the Console steps rather than substituting scripts/deploy/deploy.py or deleting a stack.


## Full-project configuration

Complete this page and [5.3.10 Cognito]({{< relref "/5-Workshop/5.3-Infrastructure/5.3.10-Cognito/" >}}). Each manual environment must use its own User Pool, app client, and tables, not values copied from the reference lab.


Before copying modules or building, confirm git rev-parse HEAD returns `a870b73bc225454d43b4394f975c00b210c8b50f`. If unavailable, investigate the repository; do not silently switch to main or the guest baseline. Read release notes when comparing with the lab: a deployment may update only some components, so running AWS modules may not all match main.

Add UserPoolId, UserPoolClientId, JWT authorizer ID, CustomersTable, and BusinessTable to the inventory. Use the environment being built, not hard-coded reference-lab IDs.

Create DynamoDB and SQS first, then Cognito pool/client/groups using steps 1–6 of 5.3.10. Continue with IAM, Lambda, API Gateway/JWT, then S3 and CloudFront. Configure SNS and CloudWatch and run tests last. Although numbered 5.3.10, Cognito must precede Lambda/API integration.

### Cognito mapping

Record AccountId, Region, UserPoolId, UserPoolClientId, issuer, API URL, and CloudFront origin before integration to cross-check service configuration.
