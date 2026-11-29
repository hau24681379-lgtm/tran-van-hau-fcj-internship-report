---
title: "Week 8 Worklog"
date: 2026-11-09
weight: 8
chapter: false
pre: "<b> 1.8. </b>"
---

**Period:** 09/11 – 13/11/2026  
**Status:** Completed

## Week 8 Objectives

Start the FLASHRUSH team workshop: finalize the AWS serverless flash-sale topic and system architecture.

Take responsibility for core backend infrastructure: DynamoDB data modeling, SQS/DLQ queues, and IAM security permissions.

Create the Hugo Workshop and Worklog structure and synchronize the team repository.

## Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Monday | Agree with the team on FLASHRUSH scope, CloudFront/S3 access, asynchronous ordering, and the API contract. | 09/11/2026 | 09/11/2026 | https://cloudjourney.awsfcaj.com/, https://github.com/kinnynee/FLASHRUSH-Serverless-Flash-Sale.git |
| Tuesday | Design the Products and Orders DynamoDB tables, partition keys, billing mode, and atomic inventory update protocol. | 10/11/2026 | 10/11/2026 | https://000017.awsfcaj.com/, https://cloudjourney.awsfcaj.com/ |
| Wednesday | Design the SQS order queue, DLQ, redrive policy, and Lambda Worker trigger. | 11/11/2026 | 11/11/2026 | https://cloudjourney.awsfcaj.com/ |
| Thursday | Design separate least-privilege IAM execution roles for the API and Worker. | 12/11/2026 | 12/11/2026 | https://000004.awsfcaj.com/, https://cloudjourney.awsfcaj.com/ |
| Friday | Initialize Hugo documentation, standardize Proposal, Workshop, and Worklog directories, and test the local site. | 13/11/2026 | 13/11/2026 | https://github.com/thienluhoan/fcj-workshop-template, https://workshop-sample.awsfcaj.com/ |

## Week 8 Achievements

Launched FLASHRUSH with the team, agreeing on the CloudFront/S3 -> API Gateway -> Lambda API -> SQS -> Lambda Worker -> DynamoDB flow and CloudWatch/SNS monitoring. Defined the API contract, 202 Accepted responses, idempotency, and token-based order lookup.

Completed the Products and Orders design with productId and orderId partition keys, PAY_PER_REQUEST billing, SSE encryption, conditional order creation, and inventory transactions transitioning PENDING to CONFIRMED or OUT_OF_STOCK to prevent overselling.

Completed SQS/DLQ design: visibility timeout, retention, maxReceiveCount, RedriveAllowPolicy, and the Lambda event-source mapping with batch size 1, ReportBatchItemFailures, and concurrency limits.

Designed separate Order API and Order Worker execution roles with narrowly scoped DynamoDB, SQS, and CloudWatch Logs permissions, without broad runtime administrator access.

Built the Hugo documentation skeleton and began working with https://github.com/kinnynee/FLASHRUSH-Serverless-Flash-Sale.git.

## Week 8 Challenges and Solutions

**Aligning data schemas and asynchronous order states across the team:** The UI needed accurate status lookup without duplicate orders on retries. **Solution:** Standardize order states, introduce idempotency keys, and define token-based lookup during design.

**Hugo version conflicts in the local documentation environment:** **Solution:** Install a version compatible with the program template and adjust multilingual configuration.
