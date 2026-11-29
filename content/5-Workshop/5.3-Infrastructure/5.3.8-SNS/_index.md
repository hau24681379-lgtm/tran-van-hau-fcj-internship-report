---
title: "5.3.8 Amazon SNS"
weight: 8
draft: false
---

### Lab objectives

In this section, configure Amazon Simple Notification Service (Amazon SNS) through AWS Management Console to send email notifications for FLASHRUSH.

After completing this section, you can:

- Create a Standard SNS topic.
- Configure an access policy allowing CloudWatch to publish alerts to the topic.
- Create an email subscription and confirm it through Gmail.
- Publish a test notification to verify email delivery.
- Prepare the topic for CloudWatch Alarms in the next section.

Use the flashrush-manual namespace in us-east-1. These manual Console operations may incur charges. Keep manual resources separate from other lab environments.

### Prerequisites

Before starting, ensure:

- You have an AWS account with SNS permissions.
- You are signed in to AWS Management Console.
- US East (N. Virginia) us-east-1 is selected.
- You have a valid email address for notifications.
- You have completed the FLASHRUSH preparation steps.

Lab configuration:

| Component | Value |
|---|---|
| AWS Region | us-east-1 |
| AWS Service | Amazon SNS |
| Topic type | Standard |
| Topic name | flashrush-manual-alerts |
| AWS Account ID | YOUR_AWS_ACCOUNT_ID |
| Subscription protocol | Email-JSON |
| Notification service | Amazon CloudWatch |

Replace YOUR_AWS_ACCOUNT_ID with your actual AWS account ID.

### Deployment procedure

### 5.3.8.1 Open Amazon SNS

**Step 1.** Sign in at https://console.aws.amazon.com/.

![Open AWS Console.](/images/5-Workshop/FLASHRUSH/evidence/5.3.8-SNS/update-001.png)

*Figure 5.3.8.1. Open AWS Console.*

**Step 2.** Search for SNS or Simple Notification Service.

![Find SNS.](/images/5-Workshop/FLASHRUSH/evidence/5.3.8-SNS/update-002.png)

*Figure 5.3.8.2. Find SNS.*

**Step 3.** Select Simple Notification Service in the results.

**Step 4.** Check the Region at the top right is us-east-1.

**Step 5.** Select Topics. Some localized interfaces may show Sections or Rubriques.

![SNS and the Topics menu.](/images/5-Workshop/FLASHRUSH/evidence/5.3.8-SNS/update-003.png)

*Figure 5.3.8.3. SNS and the Topics menu.*

### 5.3.8.2 Create an SNS topic

**Step 1.** Choose Create topic. Some interfaces show Create the section.

**Step 2.** Under Details, configure:

| Setting | Value |
|---|---|
| Type / Kind | Standard |
| Name | flashrush-manual-alerts |
| Display name / Full name | Leave empty |
| Maximum message size | 256 KiB |

![Standard type and topic name.](/images/5-Workshop/FLASHRUSH/evidence/5.3.8-SNS/update-004.png)

*Figure 5.3.8.4. Standard type and topic name.*

**Step 3.** Keep defaults for settings not needed yet:

Encryption

Access policy / Access strategy

Delivery policy / Distribution strategy

Delivery status logging

Tags

Active tracing

Update the access policy after creating the topic.

**Step 4.** Choose Create topic or Create section.

![Create the SNS topic.](/images/5-Workshop/FLASHRUSH/evidence/5.3.8-SNS/update-005.png)

*Figure 5.3.8.5. Create the SNS topic.*

**Step 5.** Inspect the new topic.

The topic ARN has this structure:

arn:aws:sns:us-east-1:YOUR_AWS_ACCOUNT_ID:flashrush-manual-alerts

Verify the type is Standard and the name is exactly flashrush-manual-alerts.

![Topic details for flashrush-manual-alerts.](/images/5-Workshop/FLASHRUSH/evidence/5.3.8-SNS/update-006.png)

*Figure 5.3.8.6. Topic details for flashrush-manual-alerts.*

### 5.3.8.3 Configure the CloudWatch access policy

SNS access policies define which principals may perform actions on a topic.

FLASHRUSH needs CloudWatch to publish notifications when its alarms trigger.

**Step 1.** Open:

Amazon SNS → Topics / Sections → flashrush-manual-alerts.

**Step 2.** Choose Edit or To modify.

![Edit the topic.](/images/5-Workshop/FLASHRUSH/evidence/5.3.8-SNS/update-007.png)

*Figure 5.3.8.7. Edit the topic.*

**Step 3.** Expand Access policy / Access strategy.

![Open Access policy.](/images/5-Workshop/FLASHRUSH/evidence/5.3.8-SNS/update-008.png)

*Figure 5.3.8.8. Open Access policy.*

**Step 4.** Open the JSON editor and inspect the current default policy.

Do not remove existing administrative statements.

**Step 5.** Add this CloudWatch statement to the Statement array:

```json
{
"Sid": "AllowCloudWatchFlashrushAlarmsPublish",
"Effect": "Allow",
"Principal": {
"Service": "cloudwatch.amazonaws.com"
},
"Action": "sns:Publish",
"Resource": "arn:aws:sns:us-east-1:YOUR_AWS_ACCOUNT_ID:flashrush-manual-alerts",
"Condition": {
"StringEquals": {
"aws:SourceAccount": "YOUR_AWS_ACCOUNT_ID"
},
"ArnLike": {
"aws:SourceArn": "arn:aws:cloudwatch:us-east-1:YOUR_AWS_ACCOUNT_ID:alarm:flashrush-manual-*"
}
}
}
```

Policy fields:

| Field | Meaning |
|---|---|
| Effect: Allow | Allows the specified action |
| Principal | Identifies the CloudWatch service |
| Action: sns:Publish | Allows publishing to the SNS topic |
| Resource | Identifies the permitted topic |
| aws:SourceAccount | Restricts the source AWS account |
| aws:SourceArn | Restricts permission to CloudWatch alarms named flashrush-manual-* |

This is one policy statement, not a complete policy. The full JSON must retain Version, the Statement array, and the existing default statements.

**Step 6.** Choose Save changes.

![Add CloudWatch publish permission.](/images/5-Workshop/FLASHRUSH/evidence/5.3.8-SNS/update-009.png)

*Figure 5.3.8.9. Add CloudWatch publish permission.*

**Step 7.** Verify the Console reports a successful save.

For InvalidParameter: Policy Error, check JSON structure, commas between statements, ARNs, and conditions.

![Topic policy save notification.](/images/5-Workshop/FLASHRUSH/evidence/5.3.8-SNS/update-010.png)

*Figure 5.3.8.10. Topic policy save notification.*

### 5.3.8.4 Create an email subscription

Open flashrush-manual-alerts → Subscriptions. If the intended endpoint is already Confirmed with Email-JSON, reuse it and proceed to testing. Create a subscription only if the endpoint is absent.

**Step 1.** Open flashrush-manual-alerts.

![Check existing subscriptions.](/images/5-Workshop/FLASHRUSH/evidence/5.3.8-SNS/update-011.png)

*Figure 5.3.8.11. Check existing subscriptions.*

**Step 2.** Select Subscriptions.

**Step 3.** Choose Create subscription or Create a subscription.

![Open Create subscription.](/images/5-Workshop/FLASHRUSH/evidence/5.3.8-SNS/update-012.png)

*Figure 5.3.8.12. Open Create subscription.*

**Step 4.** Enter:

| Setting | Value |
|---|---|
| Topic ARN | ARN of flashrush-manual-alerts |
| Protocol | Email-JSON |
| Endpoint | Email address for alerts |
|  |  |

![Enter Email-JSON and the endpoint.](/images/5-Workshop/FLASHRUSH/evidence/5.3.8-SNS/update-013.png)

*Figure 5.3.8.13. Enter Email-JSON and the endpoint.*

**Step 5.** Keep other options unchanged and choose Create subscription.

The new subscription may show Pending confirmation.

This means the email owner must confirm; it is not a creation error.

![Subscription awaiting confirmation.](/images/5-Workshop/FLASHRUSH/evidence/5.3.8-SNS/update-014.png)

*Figure 5.3.8.14. Subscription awaiting confirmation.*

### 5.3.8.5 Confirm through Gmail

SNS requires the email owner to confirm before receiving notifications.

**Step 1.** Open the Gmail inbox used for the subscription.

**Step 2.** Find the email with the subject:

AWS Notification - Subscription Confirmation

The sender is usually:

AWS Notifications no-reply@sns.amazonaws.com

**Step 3.** Open the email and locate SubscribeURL or Confirm subscription.

**Step 4.** Follow the AWS confirmation link.

**Step 5.** Check the confirmation result.

**Step 6.** Return to the Console, open the topic, and refresh Subscriptions.

Verify the intended topic subscription shows Status = Confirmed and Protocol = Email-JSON.

Do not publish SubscribeURL or confirmation tokens. Redact tokens, signatures, and unnecessary personal information from screenshots.

![Confirmation email with token and URL redacted.](/images/5-Workshop/FLASHRUSH/evidence/5.3.8-SNS/update-015.png)

*Figure 5.3.8.15. Confirmation email with token and URL redacted.*

![Confirmed Email-JSON subscription with recipient redacted.](/images/5-Workshop/FLASHRUSH/evidence/5.3.8-SNS/update-016.png)

*Figure 5.3.8.16. Confirmed Email-JSON subscription with recipient redacted.*

The screenshot shows the flashrush-manual-alerts subscription as Confirmed and EMAIL-JSON.

### 5.3.8.6 Publish a test notification

Once the subscription is confirmed, test SNS Publish.

**Step 1.** Open flashrush-manual-alerts.

**Step 2.** Choose Publish message or Publish the message.

![Open Publish message.](/images/5-Workshop/FLASHRUSH/evidence/5.3.8-SNS/update-017.png)

*Figure 5.3.8.17. Open Publish message.*

**Step 3.** Enter Subject:

TEST LAB - FLASHRUSH SNS

**Step 4.** Enter Message body:

TEST LAB - FLASHRUSH

This is a test notification from Amazon SNS.

Project: FLASHRUSH

Topic: flashrush-manual-alerts

Region: us-east-1

Status: SNS email notification test.

![Enter the TEST LAB message.](/images/5-Workshop/FLASHRUSH/evidence/5.3.8-SNS/update-018.png)

*Figure 5.3.8.18. Enter the TEST LAB message.*

**Step 5.** Choose Publish message.

![Send the test notification.](/images/5-Workshop/FLASHRUSH/evidence/5.3.8-SNS/image-19.png)

*Figure 5.3.8.19. Send the test notification.*

**Step 6.** Check the Console result.

**Step 7.** Open Gmail and verify receipt of the test email.

If it is absent from Inbox, check Spam/Junk and subscription confirmation.

![SNS accepts the Publish request.](/images/5-Workshop/FLASHRUSH/evidence/5.3.8-SNS/update-020.png)

*Figure 5.3.8.20. SNS accepts the Publish request.*

![TEST LAB email received, sensitive details redacted.](/images/5-Workshop/FLASHRUSH/evidence/5.3.8-SNS/update-021.png)

*Figure 5.3.8.21. TEST LAB email received, sensitive details redacted.*

### Validate results

Acceptance criteria:

| No. | Criterion | Expected result |
|---|---|---|
| 1 | SNS topic creation | flashrush-manual-alerts exists |
| 2 | Topic type | Standard |
| 3 | Access policy | A statement grants sns:Publish to CloudWatch |
| 4 | Email subscription | Uses Email-JSON |
| 5 | Confirmation | No longer Pending confirmation |
| 6 | Publish message | AWS accepts the test notification |
| 7 | Gmail | TEST LAB email received |

Recorded results: The Standard topic and access-policy save were captured. The subscription screenshot shows Confirmed with Email-JSON. Gmail received TEST LAB from direct SNS Publish. CloudWatch Alarm → SNS → email testing remains pending under the agreed scenario.

### Common issues

Issue 1: Cannot find Amazon SNS

Possible cause: Searching for Topics in the AWS service search or using a different Console language.

Resolution: Search Simple Notification Service, then select Topics, Sections, or Rubriques within the service.

Issue 2: Cannot find Edit

The interface may use To modify instead.

Resolution: Open the topic details and find the editing control at the top right.

Issue 3: InvalidParameter: Policy Error

Common causes are invalid JSON or a missing required policy structure.

Resolution: Keep the default policy and add the CloudWatch statement to Statement; do not replace the entire policy with one statement.

Issue 4: Pending confirmation

The recipient has not confirmed by email.

Resolution: Open AWS Notifications, follow SubscribeURL, and refresh the Console.

Issue 5: Publish succeeds but no email arrives

Check subscription status, recipient address, Spam/Junk, and message details. SNS accepting Publish does not guarantee Inbox delivery.

### Conclusion

SNS provides the FLASHRUSH email alert channel.

This lab creates a Standard topic, grants CloudWatch access, subscribes and confirms an email endpoint, and publishes a test message.

The integration supports operational monitoring by notifying recipients when CloudWatch detects configured abnormal conditions.

Direct SNS Publish tests only SNS → email. Testing that CloudWatch Alarms actually trigger SNS belongs to the next section.

### References

AWS Documentation Amazon SNS: https://docs.aws.amazon.com/sns/

AWS Documentation Sending Amazon SNS messages to an email address: https://docs.aws.amazon.com/sns/latest/dg/sns-email-notifications.html

AWS Documentation Amazon CloudWatch alarm notifications: https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/US_SetupSNS.html

### Cognito mapping

SNS alarm email confirmation is separate from Cognito email verification. Neither replaces the other or grants an application role.
