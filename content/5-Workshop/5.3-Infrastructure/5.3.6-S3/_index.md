---
title: "5.3.6 Amazon S3"
weight: 6
draft: false
---

Goal: Create a private S3 bucket for the frontend; verify bucket type, name, Object Ownership, Block Public Access, and SSE-S3 encryption.

Prerequisites: Complete [5.2 Preparation]({{< relref "/5-Workshop/5.2-Prerequisite/" >}}) and preceding 5.3 sections. Know the active account ID for bucket naming.

Reading the walkthrough: Blue boxes mark controls or values to verify. Blue circles with white numbers identify global steps 1–7. Each walkthrough image occupies one landscape page.

Required configuration

Region: us-east-1. Bucket type: General purpose. The screenshots select Global namespace.

Bucket name: flashrush-manual-web-YOUR_AWS_ACCOUNT_ID-us-east-1. Replace YOUR_AWS_ACCOUNT_ID with your account ID. If the name exists, verify ownership before using it.

Object Ownership: Bucket owner enforced; ACLs disabled. Enable Block all public access and all four sub-options.

Default encryption: Server-side encryption with Amazon S3 managed keys (SSE-S3).

For CloudFront, keep Static website hosting Disabled; use an S3 REST origin with OAC in 5.3.7.

### 5.3.6.1 Open bucket creation

**Step 1.** Open Amazon S3 in us-east-1 → Create bucket.

![Create bucket on the Amazon S3 page.](/images/5-Workshop/FLASHRUSH/evidence/5.3.6-S3/image-01.png)

*Figure 5.3.6.1. Create bucket on the Amazon S3 page.*

### 5.3.6.1 Select Region and bucket type

**Step 2.** Verify AWS Region = US East (N. Virginia) us-east-1 → select General purpose.

![Region us-east-1 and General purpose.](/images/5-Workshop/FLASHRUSH/evidence/5.3.6-S3/image-02.png)

*Figure 5.3.6.2. Region us-east-1 and General purpose.*

### 5.3.6.1 Name the bucket

**Step 3.** Keep Global namespace → enter flashrush-manual-web-YOUR_AWS_ACCOUNT_ID-us-east-1. Substitute your own account ID; screenshots use the account where they were captured.

![Global namespace and the full bucket name.](/images/5-Workshop/FLASHRUSH/evidence/5.3.6-S3/image-03.png)

*Figure 5.3.6.3. Global namespace and the full bucket name.*

### 5.3.6.1 Keep ACLs disabled

**Step 4.** Under Object Ownership, keep ACLs disabled (recommended) and verify Bucket owner enforced.

![ACLs disabled and Bucket owner enforced.](/images/5-Workshop/FLASHRUSH/evidence/5.3.6-S3/image-04.png)

*Figure 5.3.6.4. ACLs disabled and Bucket owner enforced.*

### 5.3.6.1 Block public access

**Step 5.** Keep Block all public access selected and verify all four sub-options are checked.

![Block all public access and its four sub-options before creation.](/images/5-Workshop/FLASHRUSH/evidence/5.3.6-S3/image-05.png)

*Figure 5.3.6.5. Block all public access and its four sub-options before creation.*

### 5.3.6.1 Select encryption and create

**Step 6.** Keep Server-side encryption with Amazon S3 managed keys (SSE-S3). Review the previous settings and choose Create bucket.

![SSE-S3 and Create bucket.](/images/5-Workshop/FLASHRUSH/evidence/5.3.6-S3/image-06.png)

*Figure 5.3.6.6. SSE-S3 and Create bucket.*

### 5.3.6.2 Verify the created bucket

**Step 7.** Open the bucket → Permissions. Verify its name and Block all public access = On. The screenshot has Individual Block Public Access settings collapsed.

![The existing bucket Permissions tab shows Block all public access = On.](/images/5-Workshop/FLASHRUSH/evidence/5.3.6-S3/image-07.png)

*Figure 5.3.6.7. The existing bucket Permissions tab shows Block all public access = On.*

### Cognito mapping

Keep the website bucket private behind CloudFront OAC. Cognito login does not require public S3, an Identity Pool, or browser AWS credentials. Do not upload .env or session artifacts.
