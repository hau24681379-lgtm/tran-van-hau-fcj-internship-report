---
title: "Blog 2"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 3.2. </b> "
---

# WHAT IS AWS LAMBDA? AN INTRODUCTION TO SERVERLESS COMPUTING ON AWS

AWS Lambda is an Amazon Web Services (AWS) Serverless compute service that lets developers run code without directly managing servers. It simplifies application development, automatically scales resources to meet demand, and optimizes costs based on actual usage.

This article introduces AWS Lambda, the Serverless Computing model, how Lambda works, and practical use cases that combine it with other AWS services.

### Key points

- **Serverless Computing:** A cloud computing model that lets developers focus on building applications without managing server infrastructure.
- **AWS Lambda:** A service that runs code in response to events and supports programming languages such as Python, Node.js, and Java.
- **Core components:** Lambda Function, Runtime, Trigger, Execution Role, and Event.
- **How it works:** Lambda receives an event, runs the code, and returns a result or interacts with other AWS services.
- **Benefits:** No server management, automatic scaling, usage-based costs, and easy integration with AWS services.
- **Use cases:** Building REST APIs, processing images in S3, accessing data in DynamoDB, and automating tasks.
- **Considerations:** Execution time limits, Cold Starts, IAM permissions, and monitoring with Amazon CloudWatch.

A common example is a Serverless application built with **Amazon API Gateway, AWS Lambda, and Amazon DynamoDB**. When a user sends an HTTP request, API Gateway forwards it to Lambda for processing. Lambda then interacts with DynamoDB and returns the result to the user.

### Illustration

![A Serverless architecture diagram connecting a Client, Amazon API Gateway, AWS Lambda, and Amazon DynamoDB](/images/3-BlogsPosted/blog2.png)

### Article link

[Read the post on Facebook](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2325088481589444/?rdid=86LxRDzW3sezLoOm#)

### References

- [AWS Lambda Developer Guide](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html)
- [AWS Lambda](https://aws.amazon.com/lambda/)
- [AWS Cloud Journey](https://cloudjourney.awsfcaj.com/)
