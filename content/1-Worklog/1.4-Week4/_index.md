---
title: "Week 4 Worklog"
date: 2026-10-12
weight: 4
chapter: false
pre: "<b> 1.4. </b>"
---

**Period:** 12/10 – 16/10/2026  
**Status:** Completed

## Week 4 Objectives

Master identity and access management with AWS IAM.

Enable multi-factor authentication and apply least privilege.

Practice building a secure environment for multiple users.

## Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Monday | Study IAM users, groups, roles, and temporary permission mechanisms. | 12/10/2026 | 12/10/2026 | https://000004.awsfcaj.com/ |
| Tuesday | Study the JSON structure of IAM policies and distinguish policy types. | 13/10/2026 | 13/10/2026 | https://cloudjourney.awsfcaj.com/ |
| Wednesday | Enable MFA for administrator accounts and configure password security policies. | 14/10/2026 | 14/10/2026 | https://000004.awsfcaj.com/ |
| Thursday | Build a secure multi-user environment with separate permissions for each job role. | 15/10/2026 | 15/10/2026 | https://cloudjourney.awsfcaj.com/ |
| Friday | Test permission boundaries using the policy simulator and practice assigning IAM roles to AWS services. | 16/10/2026 | 16/10/2026 | https://000007.awsfcaj.com/ |

## Week 4 Achievements

Understood IAM permission evaluation and clearly distinguished identity-based from resource-based permissions.

Wrote and customized JSON policies following least privilege, restricting individual actions and resources.

Strengthened authentication by requiring MFA for the root account and all administrators, together with password complexity requirements.

Completed a secure multi-user lab with development, operations, and audit groups and clear permission boundaries.

Used IAM roles to provide temporary permissions for AWS service interactions, eliminating the need for static access keys in those interactions.

## Week 4 Challenges and Solutions

**Custom IAM policies omitted dependent permissions:** Some Console operations failed because associated list or metadata-read permissions were missing. **Solution:** Use IAM Policy Simulator and analyze AWS STS errors to add only the required permissions.

**Manual credential management introduced security risks:** Static access keys could accidentally be committed to source control. **Solution:** Attach IAM roles to AWS services so temporary credentials are issued and rotated automatically.
