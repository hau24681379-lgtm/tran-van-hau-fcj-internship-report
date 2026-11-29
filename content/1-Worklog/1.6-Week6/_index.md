---
title: "Week 6 Worklog"
date: 2026-10-26
weight: 6
chapter: false
pre: "<b> 1.6. </b>"
---

**Period:** 26/10 – 30/10/2026  
**Status:** Completed

## Week 6 Objectives

Master application integration with Amazon SQS queues and Amazon SNS notifications.

Understand event routing with Amazon EventBridge and workflow orchestration with AWS Step Functions.

Practice building an event-driven architecture capable of handling high traffic.

## Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Monday | Study Amazon SQS, dead-letter queues, and multi-channel Amazon SNS notifications. | 26/10/2026 | 26/10/2026 | https://cloudjourney.awsfcaj.com/ |
| Tuesday | Study EventBridge event routing, event filtering rules, and scheduled automation. | 27/10/2026 | 27/10/2026 | https://cloudjourney.awsfcaj.com/ |
| Wednesday | Study Step Functions workflow orchestration, state-machine design, and automatic retries. | 28/10/2026 | 28/10/2026 | https://cloudjourney.awsfcaj.com/ |
| Thursday | Build an asynchronous flow from an API through SQS to a Lambda Worker. | 29/10/2026 | 29/10/2026 | https://cloudjourney.awsfcaj.com/ |
| Friday | Simulate message-processing failures to test dead-letter isolation and safe recovery. | 30/10/2026 | 30/10/2026 | https://cloudjourney.awsfcaj.com/ |

## Week 6 Achievements

Understood how application integration decouples distributed components and helps the system withstand traffic spikes.

Configured SQS with a DLQ, appropriate visibility timeouts, long polling to reduce empty requests, and retry thresholds to isolate failed messages.

Distinguished SNS notification fan-out from EventBridge content-based event routing.

Learned to build complex business workflows with Step Functions, visualize each state, and handle transaction compensation.

Completed an event-driven lab demonstrating how queues absorb traffic spikes without overloading downstream processing.

## Week 6 Challenges and Solutions

**Duplicate SQS processing caused by an unsuitable visibility timeout:** Messages became visible again before Lambda finished processing. **Solution recorded in the worklog:** Set the SQS visibility timeout to 3–6 times the Lambda timeout and implement idempotency checks in storage.

**Malformed messages caused repeated SQS retries:** Without isolation, a bad message repeatedly consumed execution attempts. **Solution:** Configure a redrive policy and DLQ to isolate the message after the specified number of receives.
