---
title: "Blog 4"
date: 2026-11-25
weight: 4
chapter: false
pre: "<b>3.4. </b>"
---

# 3 HIDDEN AMAZON CLOUDWATCH CONFIGURATION TRAPS THAT CAN SPIKE YOUR AWS BILL

When deploying serverless applications with **AWS Lambda** and **Amazon API Gateway**, developers may focus on Lambda request costs while overlooking **Amazon CloudWatch** log ingestion and storage. Keeping default settings can lead to unexpected month-end charges even on a Free Tier account.

This article summarizes three common CloudWatch configuration traps and ways to address them when setting up the system.

## Key points

* **Trap 1 – Keeping the default "Never expire" log retention:** When Lambda first runs and creates a log group with indefinite retention, old logs continue accumulating and can incur monthly storage charges.
* **Configure log retention:** Open **CloudWatch Logs**, select a **Log Group**, choose **Actions → Edit retention setting**, and set **7 days**, or **14 days** for a development/test environment.
* **Trap 2 – Excessive `console.log()` inside loops:** Dumping large JSON payloads or logging within `for`/`map` loops over hundreds of **SQS** or **DynamoDB Streams** records can sharply increase **Data Ingestion** charges per GB, which the article identifies as more expensive than storage.
* **Reduce log volume:** Record important identifiers (`requestId`, `orderId`, error codes) and use `LOG_LEVEL`. Keep **INFO** or **ERROR** during normal operation and enable **DEBUG** only for troubleshooting.
* **Trap 3 – Leaving background processing without alerts:** Repeated failures, such as a Lambda/SQS retry loop, can continuously consume resources without the developer noticing.
* **Set up proactive monitoring:** Create a **CloudWatch Alarm** for Lambda `Errors` or `Throttles` with an appropriate threshold, such as `Errors >= 5` in five minutes, and connect **Amazon SNS** for email alerts.

Combining **Log Retention**, control of **Data Ingestion** through `LOG_LEVEL`, and **CloudWatch Alarm + Amazon SNS** improves visibility, troubleshooting, and control over monthly AWS costs.

## Illustration

![Blog 4 illustration – Three hidden Amazon CloudWatch configuration traps](/images/3-BlogsPosted/blog4.png)

## Article link

[Read the post on Facebook](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2348781605886798/?rdid=qgEds4WGScBajQW7#)

## References

* [Amazon CloudWatch Logs User Guide](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/WhatIsCloudWatchLogs.html)
* [Amazon CloudWatch Pricing](https://aws.amazon.com/cloudwatch/pricing/)
* [AWS Cloud Journey](https://cloudjourney.awsstudygroup.com/)
