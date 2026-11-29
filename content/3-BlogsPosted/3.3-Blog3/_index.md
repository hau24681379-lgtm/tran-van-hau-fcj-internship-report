---
title: "Blog 3"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 3.3. </b> "
---

# WHAT IS AMAZON CLOUDWATCH? MONITORING AWS RESOURCES AND APPLICATIONS

Amazon CloudWatch is a monitoring and observability service from Amazon Web Services (AWS). It helps users track performance, collect activity logs, and detect issues while applications are running. CloudWatch monitors many AWS services, including Amazon EC2, AWS Lambda, Amazon RDS, and Amazon API Gateway, helping improve system reliability and operational efficiency.

This article introduces Amazon CloudWatch, its main components, how it works, and the benefits of using it in a cloud environment.

### Key points

- **CloudWatch Metrics:** Collects and tracks performance indicators such as CPU utilization, request counts, execution duration, and errors.
- **CloudWatch Logs:** Stores and analyzes activity logs, helping developers investigate and identify the causes of issues.
- **CloudWatch Alarms:** Monitors metrics and automatically triggers alerts when configured thresholds are exceeded.
- **CloudWatch Dashboards:** Presents monitoring data in visual charts so users can easily track system health.
- **Monitoring AWS Lambda:** Tracks key metrics such as Invocations, Errors, Duration, Throttles, and ConcurrentExecutions.
- **Benefits:** Centralized monitoring, issue detection, troubleshooting support, automatic alerts, and improved operational efficiency.

In practice, Amazon CloudWatch can monitor a Serverless application that combines Amazon API Gateway, AWS Lambda, and Amazon DynamoDB. When Lambda encounters errors or its processing time increases, developers can use CloudWatch Metrics and Logs to investigate the cause, then configure CloudWatch Alarms to notify them when the system shows unusual behavior.

### Illustration

![Amazon CloudWatch architecture showing AWS services connected to CloudWatch Metrics, Logs, Alarms, and Dashboards](/images/3-BlogsPosted/blog3.png)

### Article link

[Read the post on Facebook](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2332489897515969/?rdid=qED7QurEpjATArQR#)

### References

- [Amazon CloudWatch Documentation](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html)
- [Amazon CloudWatch Logs Documentation](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/)
- [AWS First Cloud Journey](https://cloudjourney.awsfcaj.com/)
