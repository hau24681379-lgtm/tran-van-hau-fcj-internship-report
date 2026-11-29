---
title: "5.3.2 Amazon SQS"
weight: 2
draft: false
---

**Goal:** Standard queue, DLQ, and redrive policy.

> **Method:** Provision manually through **AWS Management Console**. These steps create or update real AWS resources and may incur charges. Use only `flashrush-manual-*`; do not modify the CloudFormation-managed `flashrush-lab`. Screenshots appear below; recheck any unverified settings on AWS.

**Prerequisites:** Complete [5.2 Preparation]({{< relref "/5-Workshop/5.2-Prerequisite/" >}}) and the preceding 5.3 sections. Use `us-east-1` and replace `YOUR_AWS_ACCOUNT_ID` with your account ID.

### 5.3.2.1 Create the DLQ first

**Step 1.** Console → SQS → Create queue.

![Open Create queue.](/images/5-Workshop/FLASHRUSH/evidence/5.3.2-SQS/image-01.png)

*Figure 5.3.2.1. Open Create queue.*

**Step 2.** Type: **Standard**; name: `flashrush-manual-dlq`.

![Select Standard and the DLQ name.](/images/5-Workshop/FLASHRUSH/evidence/5.3.2-SQS/image-02.png)

*Figure 5.3.2.2. Select Standard and the DLQ name.*

**Step 3.** Message retention: **14 days**, or 1,209,600 seconds.

![Set DLQ message retention.](/images/5-Workshop/FLASHRUSH/evidence/5.3.2-SQS/image-03.png)

*Figure 5.3.2.3. Set DLQ message retention.*

**Step 4.** Encryption: SQS managed keys, SSE-SQS.

![Select SSE-SQS encryption.](/images/5-Workshop/FLASHRUSH/evidence/5.3.2-SQS/image-04.png)

*Figure 5.3.2.4. Select SSE-SQS encryption.*

**Step 5.** Keep the access policy private to the account; do not allow a public Principal.

![Verify the private access policy.](/images/5-Workshop/FLASHRUSH/evidence/5.3.2-SQS/image-05.png)

*Figure 5.3.2.5. Verify the private access policy.*

**Step 6.** Create the queue and copy its ARN and URL.

![Create the DLQ and inspect its details.](/images/5-Workshop/FLASHRUSH/evidence/5.3.2-SQS/image-06.png)

*Figure 5.3.2.6. Create the DLQ and inspect its details.*

![Create the DLQ and inspect its details.](/images/5-Workshop/FLASHRUSH/evidence/5.3.2-SQS/image-07.png)

*Figure 5.3.2.7. Create the DLQ and inspect its details.*

### 5.3.2.2 Create the main queue

**Step 1.** Create queue → Standard → name `flashrush-manual-orders`.

![Name the main queue.](/images/5-Workshop/FLASHRUSH/evidence/5.3.2-SQS/image-08.png)

*Figure 5.3.2.8. Name the main queue.*

**Step 2.** Visibility timeout: **90 seconds**.

**Step 3.** Message retention: **4 days**, or 345,600 seconds.

**Step 4.** Receive message wait time: **20 seconds**.

![Receive wait time 20 seconds, visibility timeout 90 seconds, and retention 4 days.](/images/5-Workshop/FLASHRUSH/evidence/5.3.2-SQS/update-001.png)

*Receive wait time 20 seconds, visibility timeout 90 seconds, and retention 4 days.*

![DLQ and maxReceiveCount 5; verify again after Save.](/images/5-Workshop/FLASHRUSH/evidence/5.3.2-SQS/update-002.png)

*DLQ and maxReceiveCount 5; verify again after Save.*

**Step 5.** Delivery delay: 0.

![Configure visibility timeout, retention, and long polling.](/images/5-Workshop/FLASHRUSH/evidence/5.3.2-SQS/image-09.png)

*Figure 5.3.2.9. Configure visibility timeout, retention, and long polling.*

**Step 6.** Encryption: SSE-SQS.

![Main queue encryption.](/images/5-Workshop/FLASHRUSH/evidence/5.3.2-SQS/image-10.png)

*Figure 5.3.2.10. Main queue encryption.*

**Step 7.** Enable Dead-letter queue, select the new DLQ, and set Maximum receives to **5**.

![Select the DLQ and maximum receives.](/images/5-Workshop/FLASHRUSH/evidence/5.3.2-SQS/image-11.png)

*Figure 5.3.2.11. Select the DLQ and maximum receives.*

**Step 8.** Create the queue. Record its URL and ARN.

![Create the main queue and verify that the DLQ is enabled.](/images/5-Workshop/FLASHRUSH/evidence/5.3.2-SQS/image-12.png)

*Figure 5.3.2.12. Create the main queue and verify that the DLQ is enabled.*

![Create the main queue and verify that the DLQ is enabled.](/images/5-Workshop/FLASHRUSH/evidence/5.3.2-SQS/image-13.png)

*Figure 5.3.2.13. Create the main queue and verify that the DLQ is enabled.*

**Step 9.** Open DLQ → Edit → Redrive allow policy → By queue; allow only the new main queue to use this DLQ.

![Restrict the redrive allow policy to the main queue.](/images/5-Workshop/FLASHRUSH/evidence/5.3.2-SQS/image-14.png)

*Figure 5.3.2.14. Restrict the redrive allow policy to the main queue.*

![Restrict the redrive allow policy to the main queue.](/images/5-Workshop/FLASHRUSH/evidence/5.3.2-SQS/image-15.png)

*Figure 5.3.2.15. Restrict the redrive allow policy to the main queue.*

![Restrict the redrive allow policy to the main queue.](/images/5-Workshop/FLASHRUSH/evidence/5.3.2-SQS/image-16.png)

*Figure 5.3.2.16. Restrict the redrive allow policy to the main queue.*

The 90-second visibility timeout equals 6 × the 15-second Worker timeout. Recalculate if increasing the timeout or batching window. This follows the AWS Lambda/SQS integration recommendation. [Event source mapping configuration](https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-configure.html).

Standard queues may deliver a message more than once. Deduplication relies on Worker logic and transaction conditions; do not assume exactly-once execution.

**Checkpoint:** The main queue references the correct DLQ and maxReceiveCount=5. Do not send arbitrary text to a queue used for order demos: the Worker requires a valid payload and an order created by the API.

### Cognito mapping

Do not place access or refresh tokens in messages. The Worker uses its execution role and stored order/customer references; browser JWT authorizers do not attach to SQS.
