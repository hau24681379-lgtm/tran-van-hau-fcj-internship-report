---
title: "Self-Assessment"
date: 2024-01-01
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

During my internship with the **AWS First Cloud Journey (FCAJ) program**, from **September 21, 2026 to December 21, 2026**, I had the opportunity to experience a practical learning environment, gain professional knowledge, and apply what I had learned at university through study and hands-on work.

During the internship, I focused on studying and practicing Amazon Web Services (AWS), including EC2, IAM, VPC, S3, Lambda, API Gateway, and DynamoDB, using AWS Study Group materials. I also explored building serverless applications, completed hands-on exercises, and prepared an individual workshop. These activities gradually strengthened my Cloud Computing knowledge, independent learning, documentation research, problem-solving, and technical reporting skills.

In terms of work attitude and conduct, I tried to follow the program's rules, proactively learn new topics, and communicate with team members when I encountered difficulties. However, I recognize that I still have room to improve my communication and how I handle issues during practical work.

To evaluate my internship objectively, I have assessed myself using the following criteria:

| No. | Criteria | Description | Good | Fair | Average |
| --- | --- | --- | --- | --- | --- |
| 1 | **Professional knowledge and skills** | Understanding of the field, applying knowledge in practice, tool proficiency, and work quality. | ✅ | ☐ | ☐ |
| 2 | **Ability to learn** | Absorb new knowledge and learn quickly. | ☐ | ✅ | ☐ |
| 3 | **Initiative** | Learn independently and take on tasks without waiting for instructions. | ☐ | ✅ | ☐ |
| 4 | **Sense of responsibility** | Complete work on time and ensure quality. | ✅ | ☐ | ☐ |
| 5 | **Discipline** | Follow schedules, rules, and work processes. | ✅ | ☐ | ☐ |
| 6 | **Willingness to improve** | Accept feedback and work on personal development. | ☐ | ✅ | ☐ |
| 7 | **Communication** | Present ideas and report work clearly. | ☐ | ✅ | ☐ |
| 8 | **Teamwork** | Work effectively with colleagues and participate in the team. | ✅ | ☐ | ☐ |
| 9 | **Professional conduct** | Respect colleagues, partners, and the work environment. | ✅ | ☐ | ☐ |
| 10 | **Problem-solving** | Identify problems, propose solutions, and think creatively. | ✅ | ☐ | ☐ |
| 11 | **Contribution to the project/organization** | Work effectiveness, improvement ideas, and recognition from the team. | ✅ | ☐ | ☐ |
| 12 | **Overall** | General assessment of the entire internship period. | ✅ | ☐ | ☐ |

### Specific contributions to FLASHRUSH and the report

In the FLASHRUSH team project, I designed part of the AWS infrastructure and contributed to developing and refining application features. My work focused on product and order data, asynchronous processing, access permissions and the user experience during Flash Sale campaigns.

#### AWS infrastructure design

I designed the Products and Orders data models in DynamoDB, defining access keys and how order states are stored. The design focused on conditional writes and transactions to protect inventory, handle out-of-stock cases and prevent repeated stock deductions when requests are retried.

I designed SQS/DLQ queues to separate order acceptance from processing, support retries and retain messages that fail processing. I also designed separate IAM roles for the API and Worker, limiting permissions to each component's responsibilities. Beyond my main tasks, I supported team members with S3, CloudFront and Cognito deployment and resource cleanup after the lab.

#### Application development

I contributed to multiple Flash Sale campaign management, sale-window selection and campaign data preparation. For the countdown and sale-status features, I helped integrate backend data and fix issues involving upcoming campaigns so that the displayed information better matched campaign timing.

I also improved the admin dashboard, refined the customer interface and navigation, and removed mock content. When integrating changes, I helped review code, resolve conflicts and fix related interface issues to maintain consistency across the application.

### Lessons learned and reflection on my skills

The project strengthened my understanding of serverless architecture, asynchronous order processing and AWS permissions. Supporting S3, CloudFront and Cognito deployment helped me understand frontend integration, content delivery and user authentication. I also gained a clearer appreciation of data protection, least-privilege access and resource cleanup to control costs.

During the project, I practiced reading logs, identifying root causes, using Git and integrating the team's work. I learned to communicate responsibilities clearly, verify each change and act on feedback. I still need to improve how I explain issues and record test results with supporting evidence.

### Areas for Improvement

- **Strengthen discipline:** Follow rules consistently, plan my work, and complete tasks on schedule.
- **Improve problem-solving:** Practice analyzing issues, identifying root causes, and finding solutions to errors, while becoming less reliant on others' guidance.
- **Develop communication skills:** Be more proactive in discussions, asking questions, and presenting ideas.
- **Record tests systematically:** Complete the results table for login, ordering, permissions, retries and alerts, linking each result to a screenshot, log or video timestamp. Mark a case as passed only when supporting evidence is available.
- **Maintain an accurate worklog:** Add daily results and update weeks still marked as planned when the work is complete.
