---
title: "Week 7 Worklog"
date: 2026-11-02
weight: 7
chapter: false
pre: "<b> 1.7. </b>"
---

**Period:** 02/11 – 06/11/2026  
**Status:** Completed

## Week 7 Objectives

Learn container fundamentals with Docker, Amazon ECS, and Amazon ECR.

Set up comprehensive monitoring and logging with CloudWatch, CloudTrail, and X-Ray.

Study infrastructure as code with CloudFormation and agree on the workshop topic.

## Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Monday | Study container packaging with Docker, image storage in ECR, and orchestration with ECS. | 02/11/2026 | 02/11/2026 | https://cloudjourney.awsfcaj.com/ |
| Tuesday | Practice CloudWatch monitoring and logging, configure retention, and query logs for troubleshooting. | 03/11/2026 | 03/11/2026 | https://000014.awsfcaj.com/ |
| Wednesday | Study CloudTrail security audit logs and distributed tracing with X-Ray. | 04/11/2026 | 04/11/2026 | https://cloudjourney.awsfcaj.com/ |
| Thursday | Study CloudFormation templates and the stack management lifecycle. | 05/11/2026 | 05/11/2026 | https://cloudjourney.awsfcaj.com/ |
| Friday | Review the service-learning phase with the mentor, finalize the capstone topic, and plan workshop documentation. | 06/11/2026 | 06/11/2026 | https://workshop-sample.awsfcaj.com/ |

## Week 7 Achievements

Understood packaging applications as Docker containers, pushing images to ECR, and deploying on ECS Fargate, including the tradeoffs between containers and serverless functions.

Set up monitoring and logging with CloudWatch, CloudTrail, and X-Ray to observe performance, audit actions, and trace latency across components.

Identified and addressed CloudWatch cost traps by limiting retention, controlling log verbosity, and configuring automatic error alerts.

Understood infrastructure as code with CloudFormation and learned to read templates and deploy resources together.

Completed the service-learning phase of the AWS Free Tier roadmap and prepared to start the practical workshop in Week 8.

## Week 7 Challenges and Solutions

**Hidden CloudWatch costs from default settings:** Automatically created log groups may retain logs indefinitely, while verbose loop logging increases ingestion. **Solution:** Set short retention periods for all log groups, control logging through environment variables, and send error alerts through SNS.

**Difficulty locating latency across chained serverless services:** Comparing separate logs took time. **Solution:** Enable X-Ray active tracing to inspect the service map and locate slow components.

**CloudFormation rollback caused by incorrect resource dependencies:** **Solution:** Inspect stack Events and use template dependency attributes to control creation order.
