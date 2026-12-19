---
title: "Week 9 Worklog"
date: 2026-11-23
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Week 9 Objectives

* Develop the project idea and divide responsibilities among team members.
* Design the system architecture, estimate costs, and assess operational risks for OmniInbox.

### Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Discuss project ideas<br>- Agree on the project topic and scope<br>- Divide responsibilities among team members | 23/11/2026 | 23/11/2026 | [AWS Serverless Architecture](https://aws.amazon.com/architecture/serverless/) |
| 3 | - Analyze system requirements<br>&emsp;+ Identify core features<br>&emsp;+ Select suitable AWS services<br>&emsp;+ Define security requirements<br>- Choose an architecture for the system | 24/11/2026 | 24/11/2026 | [AWS Architecture Center](https://aws.amazon.com/architecture/) |
| 4 | - Design the architecture diagram in draw.io<br>&emsp;+ Identify system components<br>&emsp;+ Map data flows<br>&emsp;+ Add security and monitoring components<br>- Review and finalize the architecture diagram | 25/11/2026 | 25/11/2026 | [Draw.io](https://app.diagrams.net/)<br>[AWS Architecture Icons](https://aws.amazon.com/architecture/icons/) |
| 5 | - Estimate costs using AWS Pricing Calculator<br>&emsp;+ Define the expected usage<br>&emsp;+ Estimate traffic volume<br>&emsp;+ Calculate the cost of each service<br>- Set an operating budget | 26/11/2026 | 26/11/2026 | [AWS Pricing Calculator](https://calculator.aws/) |
| 6 | Assess the risks of lost connections, message processing failures, and budget overruns. Identify a response for each scenario. | 27/11/2026 | 27/11/2026 | [AWS Well-Architected Framework](https://aws.amazon.com/architecture/well-architected/) |

### Week 9 Achievements

* Agreed on the concept for **OmniInbox – A Multichannel Customer Support System** and divided the work among team members.

* Defined my responsibilities for the project
  * Design and maintain the system architecture.
  * Implement security services and manage access permissions.
  * Estimate, monitor, and optimize AWS costs.
  * Assess risks and help integrate the system components.

* Evaluated the requirements and selected a **serverless, event-driven architecture** for OmniInbox to
  * Reduce the effort required to manage and operate servers.
  * Scale resources automatically as demand changes.
  * Support asynchronous message processing.
  * Reduce dependencies between system components.
  * Optimize costs for an application with low and variable traffic.

* Selected AWS services for each system component.

  | Component | AWS services |
  | --- | --- |
  | Frontend and content delivery | Amazon S3, CloudFront |
  | APIs and business logic | API Gateway, Lambda |
  | Message queuing | Amazon SQS |
  | Database | Amazon DynamoDB |
  | Authentication and access control | Amazon Cognito, IAM |
  | Sensitive configuration management | SSM Parameter Store |
  | Web application protection | AWS WAF |
  | Monitoring and alerts | CloudWatch, SNS, CloudTrail |
  | AI-assisted replies (optional) | Amazon Bedrock |

* Completed the system architecture diagram in **draw.io** using AWS Architecture Icons to illustrate six workflows
  * Accessing the website.
  * Signing in and authenticating users.
  * Receiving and processing messages.
  * Delivering real-time updates.
  * Sending replies to customers.
  * Monitoring the system and sending alerts.

* Defined the system's security approach
  * Use Amazon Cognito to authenticate support agents.
  * Apply the principle of least privilege when designing IAM roles for Lambda.
  * Store sensitive configuration values as SecureString parameters in Parameter Store.
  * Use AWS WAF with CloudFront to filter incoming requests.
  * Use CloudTrail to track changes to AWS resources.

* Estimated operating costs for the **Asia Pacific (Sydney)** Region using the following assumptions.

  | Parameter | Estimate |
  | --- | ---: |
  | Support agents | 2 |
  | Messages | 6,000 per month |
  | REST API and webhook requests | 12,000 per month |
  | Static content requests | 10,000 per month |
  | Baseline operating cost | **USD 8.45 per month** |
  | Proposed budget | **USD 10 per month** |

* Proposed using AWS Budgets to monitor spending at two alert thresholds
  * **80% of the budget** corresponds to USD 8.
  * **100% of the budget** corresponds to USD 10.

* Identified two ways to recover from interruptions in message delivery.
  * If a WebSocket connection drops, agents can reload the conversation to retrieve saved messages.
  * If processing fails repeatedly, the system can move the message to a dead-letter queue for another attempt once the cause is resolved.
