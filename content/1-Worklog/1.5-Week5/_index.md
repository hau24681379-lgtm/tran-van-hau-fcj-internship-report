---
title: "Week 5 Worklog"
date: 2026-10-19
weight: 5
chapter: false
pre: "<b> 1.5. </b>"
---

**Period:** 19/10 – 23/10/2026  
**Status:** Completed

## Week 5 Objectives

Master serverless computing with AWS Lambda.

Configure and administer APIs with Amazon API Gateway.

Work with NoSQL data in Amazon DynamoDB and build a complete REST API backend.

## Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Monday | Study AWS Lambda serverless computing, event triggers, and execution permissions. | 19/10/2026 | 19/10/2026 | https://cloudjourney.awsfcaj.com/ |
| Tuesday | Study Amazon DynamoDB, primary-key design, conditional writes, and SDK queries. | 20/10/2026 | 20/10/2026 | https://000017.awsfcaj.com/ |
| Wednesday | Study API Gateway resources, HTTP methods, and Lambda integration. | 21/10/2026 | 21/10/2026 | https://cloudjourney.awsfcaj.com/ |
| Thursday | Build a complete REST API backend combining API Gateway, Lambda, and DynamoDB. | 22/10/2026 | 22/10/2026 | https://cloudjourney.awsfcaj.com/ |
| Friday | Test all API endpoints, check HTTP error handling, and optimize Lambda response times. | 23/10/2026 | 23/10/2026 | https://cloudjourney.awsfcaj.com/ |

## Week 5 Achievements

Understood Lambda event-driven execution, reusing connections outside the handler to reduce initialization overhead, and separating configuration through environment variables.

Designed DynamoDB tables and accessed them through the AWS SDK, with particular attention to conditional writes for atomic concurrent updates.

Configured API Gateway RESTful endpoints, secure CORS settings, and request traffic controls.

Successfully deployed the REST API lab, scaling with actual traffic without maintaining idle servers.

Tested the complete data lifecycle using API testing tools, with low response latency and standardized JSON data.

## Week 5 Challenges and Solutions

**Cross-origin access and API Gateway response errors:** Browser calls or incorrectly structured integration responses produced errors, including 502 Bad Gateway. **Solution:** Standardize the Lambda response with a status code, CORS headers, and JSON body string, and enable CORS in API Gateway.

**DynamoDB modeling differed from relational database design:** Keys that did not match access patterns required slow, costly full-table scans. **Solution:** Analyze query scenarios before designing primary keys and secondary indexes.

**Initial Lambda invocation latency:** The first invocation after an idle period took longer. **Solution:** Initialize database clients globally outside the handler so subsequent invocations can reuse them.
