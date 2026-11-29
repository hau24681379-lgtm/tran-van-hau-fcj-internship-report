---
title: "Week 9 Worklog"
date: 2026-11-16
weight: 9
chapter: false
pre: "<b> 1.9. </b>"
---

**Period:** 16/11 – 20/11/2026  
**Status:** Completed

## Week 9 Objectives

Deploy the designed DynamoDB, SQS/DLQ, and IAM components and coordinate S3/CloudFront delivery.

Develop the assigned F01, F02, and F05 Admin Dashboard features using real data.

Write step-by-step Console instructions and capture screenshots for the Hugo Workshop.

## Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Monday | Deploy DynamoDB tables, the SQS queue, DLQ, and the designed IAM execution roles. | 16/11/2026 | 16/11/2026 | https://000017.awsfcaj.com/, https://000004.awsfcaj.com/, https://cloudjourney.awsfcaj.com/ |
| Tuesday | Configure the private S3 bucket, OAC, CloudFront HTTPS delivery, and caching with the team. | 17/11/2026 | 17/11/2026 | https://000009.awsfcaj.com/, https://000020.awsfcaj.com/ |
| Wednesday | Implement F01 for multiple flash-sale campaigns, sale-window selection, and campaign data preparation. | 18/11/2026 | 18/11/2026 | https://github.com/kinnynee/FLASHRUSH-Serverless-Flash-Sale.git |
| Thursday | Develop F02 countdown and backend sale-status display, fix rejection of upcoming sales, and develop F05 Admin Dashboard with real data. | 19/11/2026 | 19/11/2026 | https://github.com/kinnynee/FLASHRUSH-Serverless-Flash-Sale.git |
| Friday | Capture infrastructure configuration screenshots and write the Hugo Workshop instructions. | 20/11/2026 | 20/11/2026 | https://workshop-sample.awsfcaj.com/ |

## Week 9 Achievements

Deployed FLASHRUSH data, queue, and permission infrastructure: Products and Orders tables, the main SQS queue linked to its DLQ, ReportBatchItemFailures, and two least-privilege IAM roles.

Configured frontend delivery with a private S3 bucket, blocked direct public access, CloudFront OAC and HTTPS, and verified cache behavior, invalidation, and SPA routing.

Completed F01 multiple-campaign management, selecting sale windows and synchronizing campaign data between backend and UI.

Completed F02 countdown and backend sale status, synchronizing directly with the API and fixing rejection of upcoming sale sessions.

Developed F05 Admin Dashboard using real system data instead of the initial mock data.

Captured Console configuration screenshots and documented the steps in the Hugo Workshop.

## Week 9 Challenges and Solutions

**F02 status handling rejected orders for upcoming campaigns:** Backend/frontend time synchronization exposed inconsistent sale-status conditions. **Solution:** Standardize backend timestamps, update campaign-status checks, and test before, during, and after sale windows.

**Access denial and nested-route errors with S3 and CloudFront OAC:** **Solution:** Correct the bucket policy to allow the intended distribution to read objects, configure SPA routing, and invalidate the cache after build updates.
