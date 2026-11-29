---
title: "Week 10 Worklog"
date: 2026-11-23
weight: 10
chapter: false
pre: "<b> 1.10. </b>"
---

**Period:** 23/11 – 27/11/2026  
**Status:** Workshop consolidation and submission preparation completed

## Week 10 Objectives

Finalize the FLASHRUSH workshop content based on the team project and my individual contributions; organize the architecture, deployment, testing, monitoring, and cleanup instructions into the Hugo report.

Review Vietnamese and English content, references, and evidence for submission on November 30, 2026. Clearly distinguish verified results from tests still required on the manual deployment.

## Week 10 Tasks

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Monday | Summarize my FLASHRUSH contributions: AWS infrastructure design, feature development, and integration support.<br>Review the architecture, order flow, and service responsibilities to complete the solution introduction. | 23/11/2026 | 23/11/2026 | [FLASHRUSH source](https://github.com/kinnynee/FLASHRUSH-Serverless-Flash-Sale.git)<br>[Workshop overview]({{< relref "/5-Workshop/5.1-Workshop-overview/" >}}) |
| Tuesday | Review the DynamoDB, SQS, Cognito, IAM, Lambda, and API Gateway instructions in dependency order.<br>Cross-check resource names, configuration, and permissions; identify values readers must replace during the lab. | 24/11/2026 | 24/11/2026 | [Infrastructure deployment]({{< relref "/5-Workshop/5.3-Infrastructure/" >}})<br>[AWS IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html) |
| Wednesday | Complete descriptions of login, authorization, ordering, duplicate processing, and order-status tests.<br>Compare expected results with available logs, data, and evidence; distinguish team-project tests from manual-environment tests. | 25/11/2026 | 25/11/2026 | [Testing and monitoring]({{< relref "/5-Workshop/5.5-Testing-and-monitoring/" >}})<br>[CloudWatch](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html) |
| Thursday | Consolidate security, cost assumptions, monitoring, and cleanup instructions.<br>Review the Proposal and Workshop, image captions, evidence links, and Vietnamese/English content; list corrections needed before submission. | 26/11/2026 | 26/11/2026 | [Proposal]({{< relref "/2-Proposal/" >}})<br>[AWS Well-Architected](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html) |
| Friday | Finalize the week's consolidated workshop draft; review the report structure, images, links, and Hugo build checks.<br>Prepare source code, documentation, and the demo video for November 30 submission; record final checks to complete before sending. | 27/11/2026 | 27/11/2026 | [FLASHRUSH Workshop]({{< relref "/5-Workshop/" >}})<br>[Cleanup guide]({{< relref "/5-Workshop/5.6-Cleanup/" >}}) |

## Week 10 Achievements

- Completed consolidation of FLASHRUSH into an individual workshop report, documenting my contributions to AWS infrastructure, application features, and system integration.
- Organized the documentation into overview, prerequisites, infrastructure deployment, application deployment, testing, and cleanup.
- Completed descriptions of test scenarios and result verification through data, logs, metrics, and alerts; separately recorded results without confirming evidence.
- Collected documentation, source references, and the demo video link for submission on November 30, 2026; prepared a final checklist covering translations, the diagram, publishing configuration, and attachments.

**Completion scope:** Week 10 closes the workshop content consolidation phase. Submission edits and checks continue until delivery; this status does not establish end-to-end acceptance or confirm that all manual-environment resources have been deleted.

## Week 10 Challenges and Solutions

- **Distinguishing team-project evidence from the manual environment:** Identify each image's source, environment, and test scope; do not use results from one environment to certify another.
- **Keeping technical content consistent across sections and languages:** Cross-check service names, resources, deployment order, and expected results; record corrections before packaging the submission.
- **Cleanup resource dependencies:** Document the order for stopping access, handling queues, disabling CloudFront, and deleting resources; require actual inventory checks before declaring cleanup complete.
