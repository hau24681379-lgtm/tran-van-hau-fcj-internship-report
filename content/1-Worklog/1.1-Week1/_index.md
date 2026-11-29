---
title: "Week 1 Worklog"
date: 2026-09-21
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---

**Period:** September 21–26, 2026  
**Status:** Completed

## Week 1 Objectives

Get familiar with the First Cloud AI Journey program, explore the AWS Management Console, and understand AWS global infrastructure.

Complete the five activities for earning additional Free Tier credits and set up cost alerts from the start.

Launch the first Amazon EC2 instance and deploy a simple web server.

## Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
| ---- | ---- | ---- | ---- | ---- |
| Monday | Get familiar with the First Cloud AI Journey program, explore the AWS Management Console, and learn about AWS global infrastructure. | 09/21/2026 | 09/21/2026 | <https://cloudjourney.awsfcaj.com/> |
| Tuesday | Learn how AWS Free Tier works, create the first AWS account, and complete introductory activities to earn additional practice credits. | 09/22/2026 | 09/22/2026 | <https://000001.awsfcaj.com/> |
| Wednesday | Set up billing alerts and create a budget to monitor daily spending on AWS. | 09/23/2026 | 09/23/2026 | <https://000002.awsfcaj.com/> |
| Thursday | Study the Amazon EC2 compute service and install the AWS CLI on the local computer. | 09/24/2026 | 09/24/2026 | <https://000006.awsfcaj.com/>, <https://000016.awsfcaj.com/> |
| Friday | Practice launching an EC2 instance eligible for the free tier, connect remotely, and deploy a basic static web server. | 09/25/2026 | 09/25/2026 | <https://000006.awsfcaj.com/> |
| Saturday | Attend Buildrathon Kickoff: Code the Future with CMC Global. | 09/26/2026 | 09/26/2026 | [Event reflection]({{< relref "/4-EventParticipated/4.1-Event1/" >}}) |

## Week 1 Achievements

Understood the goals and training roadmap of the First Cloud AI Journey – Workforce Bootcamp program, along with its working procedures and weekly progress reporting process.

Understood AWS global infrastructure, including Regions, Availability Zones, and Edge Locations, and became proficient in using the AWS Management Console and AWS CLI.

Created an AWS account following the required process, activated AWS Free Tier, and completed all five introductory activities to earn the maximum available practice credits.

Set up cost monitoring with AWS Budgets and CloudWatch Billing Alarms, including automatic email notifications.

Successfully launched and operated the first Amazon EC2 instance, opened the HTTP port, and deployed a working static web server.

## Week 1 Challenges and Solutions

**Getting familiar with AWS services and Regions:** The Console contains many services and separates resources by Region, making it easy to work in the wrong Region. **Solution:** Check the selected Region in the top navigation bar before creating resources and pin frequently used services to Favorites.

**Concern about charges beyond Free Tier:** The limits on free runtime and storage were initially unfamiliar. **Solution:** Set up AWS Budgets alerts starting at $0.01 and carefully check the Free tier eligible label during configuration.

**Unable to access the web server through the EC2 public IP address:** After installing the web service, the browser connection timed out. **Solution:** Review the inbound rules of the security group attached to the instance and add a rule allowing incoming HTTP traffic.

### Events Attended This Week

- September 26, 2026: Attended **Buildrathon Kickoff: Code the Future with CMC Global**; [Event reflection]({{< relref "/4-EventParticipated/4.1-Event1/" >}}).

