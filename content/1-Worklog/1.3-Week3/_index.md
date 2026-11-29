---
title: "Week 3 Worklog"
date: 2026-10-05
weight: 3
chapter: false
pre: "<b> 1.3. </b>"
---

**Period:** 05/10 – 09/10/2026  
**Status:** Completed

## Week 3 Objectives

Understand Amazon VPC architecture, IP address planning, subnetting, and route tables.

Configure network firewall layers and Internet gateways correctly.

Practice building a complete, secure multi-tier network.

## Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Monday | Study Amazon VPC architecture, IP address planning, and subnet allocation across Availability Zones. | 05/10/2026 | 05/10/2026 | https://000005.awsfcaj.com/ |
| Tuesday | Configure network routing, attach an Internet Gateway for public networking, and deploy a NAT Gateway for private networking. | 06/10/2026 | 06/10/2026 | https://000005.awsfcaj.com/ |
| Wednesday | Analyze the two firewall layers provided by security groups and network ACLs. | 07/10/2026 | 07/10/2026 | https://000019.awsfcaj.com/ |
| Thursday | Design and deploy a multi-tier network separating the web, application, and data tiers.<br>Attend AWS for Software & Financial Services Companies Day. | 08/10/2026 | 08/10/2026 | https://000019.awsfcaj.com/; [Event reflection](/4-eventparticipated/4.4-event4/) |
| Friday | Test connectivity between tiers, verify database isolation, and remove the NAT Gateway to avoid further charges. | 09/10/2026 | 09/10/2026 | https://000001.awsfcaj.com/vi/6-danh-s%C3%A1ch-s%C3%A1t-th%E1%BB%A7-credit-c%E1%BA%A7n-tr%C3%A1nh/ |

## Week 3 Achievements

Independently planned IP ranges and designed a custom Amazon VPC across two Availability Zones for high availability and infrastructure resilience.

Correctly configured route tables with an Internet Gateway and NAT Gateway so private-subnet instances could download updates without directly exposing their IP addresses to the Internet.

Understood defense in depth using security groups and network ACLs to control incoming and outgoing traffic.

Successfully deployed the web, application, and database tiers and verified that the database tier was isolated from direct Internet access.

Identified resources billed by the hour and removed them promptly after testing.

## Week 3 Challenges and Solutions

**Private-subnet instances could not access the Internet for updates:** Attaching an Internet Gateway to the VPC did not provide outbound access for the internal application tier. **Solution:** Deploy a NAT Gateway in a public subnet and route outbound private-subnet traffic through it.

**Network ACL rules blocked response packets:** NACLs are stateless, so allowing only the initial traffic direction dropped responses. **Solution:** Add the required ephemeral-port rules to inbound and outbound NACL rules.

**Hourly NAT Gateway charges could quickly consume credits:** **Solution:** Make deletion of the NAT Gateway and release of its Elastic IP mandatory at the end of each lab session.

### Events Attended This Week

- October 8, 2026: Attended **AWS for Software & Financial Services Companies Day**; [Event reflection](/4-eventparticipated/4.4-event4/).
