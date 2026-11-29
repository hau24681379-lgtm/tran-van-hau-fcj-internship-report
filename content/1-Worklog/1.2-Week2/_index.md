---
title: "Week 2 Worklog"
date: 2026-09-28
weight: 2
chapter: false
pre: "<b> 1.2. </b>"
---

**Period:** 28/09 – 02/10/2026  
**Status:** Completed

## Week 2 Objectives

Master the core AWS storage services, Amazon S3 and Amazon EBS.

Deploy and administer relational databases in the cloud with Amazon RDS.

Practice building a file upload and management system combining S3 and RDS.

## Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Monday | Study Amazon S3 object storage, storage classes, versioning, and lifecycle policies. | 28/09/2026 | 28/09/2026 | https://000009.awsfcaj.com/ |
| Tuesday | Study Amazon EBS block storage, attaching volumes to instances, creating snapshots, and expanding capacity.<br>Attend AWS Cloud Day and AI Day Hanoi – Watch Party Ho Chi Minh City. | 29/09/2026 | 29/09/2026 | https://cloudjourney.awsfcaj.com/; [Event reflection](/4-eventparticipated/4.3-event3/) |
| Wednesday | Study Amazon RDS relational database architecture, Multi-AZ redundancy, and automated backups. | 30/09/2026 | 30/09/2026 | https://000010.awsfcaj.com/ |
| Thursday | Create a Free Tier Amazon RDS database, connect from EC2, and test data operations. | 01/10/2026 | 01/10/2026 | https://000010.awsfcaj.com/ |
| Friday | Build a web application that uploads files to Amazon S3 and stores file metadata in Amazon RDS.<br>Attend Fireside Chat with Dr. Werner. | 02/10/2026 | 02/10/2026 | https://000009.awsfcaj.com/, https://000010.awsfcaj.com/; [Event reflection](/4-eventparticipated/4.2-event2/) |

## Week 2 Achievements

Mastered Amazon S3 data management: creating secure buckets, configuring lifecycle rules to move infrequently accessed files to lower-cost storage classes, and automatically removing old versions.

Became proficient in Amazon EBS volume management: attaching and detaching EC2 volumes, creating regular snapshots to preserve data, and expanding disk partitions.

Successfully created and operated an Amazon RDS relational database, and understood Multi-AZ failover, Read Replicas for read scaling, and restoring data from snapshots.

Completed the EC2 + S3 + RDS file upload lab, separating file storage in S3 from metadata in RDS to optimize queries.

Cleaned up all lab resources after testing to preserve the credit budget.

## Week 2 Challenges and Solutions

**EC2 application could not connect to Amazon RDS:** The connection failed despite a correct endpoint and password. **Solution:** Configure the RDS security group's inbound rule to accept the database port from the EC2 security group ID rather than a broad public IP range.

**EC2 did not recognize expanded EBS capacity:** The operating system still reported the old size after the volume was enlarged in the Console. **Solution:** Extend the partition and filesystem inside the Linux instance.

**Risk of exposing uploaded files in S3:** Making the bucket public would violate the security requirements. **Solution:** Keep the bucket private, attach an IAM role to EC2 for S3 access, and use presigned URLs for temporary file sharing.

### Events Attended This Week

- October 2, 2026: Attended **Fireside Chat with Dr. Werner**; [Event reflection](/4-eventparticipated/4.2-event2/).

- September 29, 2026: Attended **AWS Cloud Day and AI Day Hanoi – Watch Party Ho Chi Minh City**; [Event reflection](/4-eventparticipated/4.3-event3/).
