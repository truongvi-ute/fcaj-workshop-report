---
title: "Week 8 Worklog"
date: 2026-11-16
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Week 8 Objectives

* Learn how to monitor systems and estimate costs on AWS.
* Understand the design principles of the AWS Well-Architected Framework.
* Get familiar with Infrastructure as Code (IaC) and the AWS CDK.

### Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Explore Module 10 – Monitoring, Compliance and Governance<br>- Explore Amazon CloudWatch<br>&emsp;+ Metrics and logs<br>&emsp;+ Alarms and dashboards<br>&emsp;+ Log retention<br>- Learn how to send alerts through Amazon SNS | 16/11/2026 | 16/11/2026 | [AWS Skill Builder](https://skillbuilder.aws/learn/94T2BEN85A/aws-cloud-practitioner-essentials)<br>[Amazon CloudWatch](https://000008.awsfcaj.com/) |
| 3 | - Explore Module 11 – Pricing and Support<br>&emsp;+ AWS pricing models<br>&emsp;+ AWS Support plans<br>&emsp;+ Cost optimization<br>- Learn how to use AWS Pricing Calculator | 17/11/2026 | 17/11/2026 | [AWS Skill Builder](https://skillbuilder.aws/learn/94T2BEN85A/aws-cloud-practitioner-essentials)<br>[AWS Pricing Calculator](https://calculator.aws/) |
| 4 | - Explore Module 12 – Migrating to the AWS Cloud<br>&emsp;+ AWS Cloud Adoption Framework<br>&emsp;+ Seven migration strategies<br>- Explore Module 13 – Well-Architected Solutions<br>&emsp;+ AWS Well-Architected Framework<br>&emsp;+ AWS Well-Architected Tool | 18/11/2026 | 18/11/2026 | [AWS Skill Builder](https://skillbuilder.aws/learn/94T2BEN85A/aws-cloud-practitioner-essentials)<br>[Well-Architected Framework](https://aws.amazon.com/architecture/well-architected/) |
| 5 | - Explore Infrastructure as Code (IaC)<br>&emsp;+ AWS CloudFormation<br>&emsp;+ AWS Serverless Application Model (SAM)<br>&emsp;+ AWS Cloud Development Kit (CDK)<br>- Compare manual deployment with deployment using IaC | 19/11/2026 | 19/11/2026 | [AWS CloudFormation](https://000037.awsfcaj.com/)<br>[AWS SAM](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/what-is-sam.html) |
| 6 | - Explore the AWS CDK with TypeScript<br>&emsp;+ Apps, stacks, and constructs<br>&emsp;+ CDK project structure<br>&emsp;+ CDK CLI commands<br>- Review AWS concepts in preparation for the team project | 20/11/2026 | 20/11/2026 | [AWS CDK](https://000038.awsfcaj.com/)<br>[AWS Documentation](https://docs.aws.amazon.com/cdk/v2/guide/home.html) |

### Week 8 Achievements

* Identified the main components of **Amazon CloudWatch**
  * **Metrics** track the performance and activity of AWS resources over time.
  * **Logs** store records of application and service activity.
  * A **log group** contains log streams that share retention settings and access permissions.
  * A **metric filter** converts matching log events into metrics that can be monitored.
  * **Alarms** notify users when a metric meets a specified condition.
  * **Dashboards** display system metrics in charts and other visualizations.

* Identified key metrics to monitor for individual AWS services.

  | Service | Metric | Meaning |
  | --- | --- | --- |
  | EC2 | CPUUtilization | Percentage of CPU capacity in use |
  | Lambda | Invocations | Number of function invocations |
  | Lambda | Errors | Number of invocations that result in errors |
  | Lambda | Duration | Function execution time |
  | API Gateway | 5XXError | Number of server-side errors for a REST API |
  | DynamoDB | ThrottledRequests | Number of throttled requests |
  | SQS | ApproximateNumberOfMessagesVisible | Estimated number of messages available for processing |

* Learned how to configure notifications with **CloudWatch alarms and Amazon SNS**
  * Select a metric to monitor.
  * Define the alarm threshold and evaluation period.
  * Create an SNS topic and subscribe an email address.
  * Confirm the subscription by email.
  * CloudWatch notifies the SNS topic when the alarm enters the configured state.

* Identified the three main states of a CloudWatch alarm
  * **OK** means the metric is within the defined threshold.
  * **ALARM** means the metric meets the alarm condition.
  * **INSUFFICIENT_DATA** means there is not enough data to evaluate the alarm.

* Learned how to use **AWS Pricing Calculator** to estimate costs
  * Create an estimate and select the deployment Region.
  * Add the required AWS services.
  * Specify inputs such as request volume, execution time, storage capacity, and data transfer.
  * Review the estimated monthly cost for each service and the overall total.
  * Compare configurations to find an option that fits the budget.

* Distinguished the **seven migration strategies for moving workloads to AWS (7 Rs)**.

  | Strategy | Meaning |
  | --- | --- |
  | Rehost | Move an application to AWS with minimal changes |
  | Replatform | Adjust parts of the platform to take advantage of cloud services |
  | Refactor | Redesign the application architecture |
  | Repurchase | Replace the existing solution with a different software product or service |
  | Relocate | Move an infrastructure environment to a compatible platform |
  | Retain | Keep the existing system in place |
  | Retire | Decommission a system that is no longer needed |

* Identified the **six pillars of the AWS Well-Architected Framework**.

  | Pillar | Purpose |
  | --- | --- |
  | Operational Excellence | Improve operations and continually refine the system |
  | Security | Protect data and resources and control access |
  | Reliability | Maintain reliable operation and recover from failures |
  | Performance Efficiency | Use resources efficiently to meet performance requirements |
  | Cost Optimization | Manage and optimize operating costs |
  | Sustainability | Reduce resource waste and environmental impact |

* Learned how **Infrastructure as Code (IaC)** supports infrastructure management
  * Automate resource provisioning and management.
  * Keep deployment environments consistent.
  * Reduce errors caused by manual configuration.
  * Track infrastructure changes in Git.
  * Recreate environments when needed.

* Compared tools for deploying infrastructure on AWS.

  | Tool | Main feature |
  | --- | --- |
  | AWS CloudFormation | Defines resources in YAML or JSON templates |
  | AWS SAM | Simplifies the definition and deployment of serverless applications |
  | AWS CDK | Defines infrastructure in programming languages such as TypeScript, Python, and Java |

* Became familiar with the main components of the **AWS CDK**
  * An **app** is the root of a CDK application and contains its stacks.
  * A **stack** groups AWS resources into a deployment unit.
  * A **construct** represents one or more AWS resources.

* Learned the purpose of basic CDK CLI commands
  * cdk init – Initialize a CDK project.
  * cdk bootstrap – Provision the resources required for deployment in an environment.
  * cdk synth – Generate CloudFormation templates from CDK code.
  * cdk diff – Compare the proposed changes with the deployed stack.
  * cdk deploy – Deploy a stack to AWS.
  * cdk destroy – Delete a deployed stack.
