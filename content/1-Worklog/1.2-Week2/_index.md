---
title: "Week 2 Worklog"
date: 2026-10-05
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Week 2 Objectives

* Understand the fundamentals of cloud computing and how to manage AWS costs.
* Learn how IAM controls access and how Amazon EC2 instances use Amazon EBS storage.

### Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Study Module 1 – Introduction to the Cloud<br>&emsp;+ Cloud computing fundamentals<br>&emsp;+ Six benefits of cloud computing<br>&emsp;+ AWS Shared Responsibility Model | 05/10/2026 | 05/10/2026 | [AWS Skill Builder](https://skillbuilder.aws/learn/94T2BEN85A/aws-cloud-practitioner-essentials) |
| 3 | - Explore AWS cost management tools<br>&emsp;+ AWS Billing and Cost Management<br>&emsp;+ AWS Cost Explorer<br>&emsp;+ AWS Budgets<br>- Learn how to set up email alerts for AWS spending | 06/10/2026 | 06/10/2026 | [AWS Budgets](https://000007.awsfcaj.com/) |
| 4 | - Study the components of AWS IAM<br>&emsp;+ IAM User<br>&emsp;+ IAM Group<br>&emsp;+ IAM Role<br>&emsp;+ IAM Policy<br>- Learn about the principle of least privilege | 07/10/2026 | 07/10/2026 | [AWS IAM](https://000002.awsfcaj.com/) |
| 5 | - Study Module 2 – Compute in the Cloud<br>&emsp;+ Amazon EC2<br>&emsp;+ Amazon Machine Image (AMI)<br>&emsp;+ EC2 Instance Types<br>&emsp;+ EC2 Pricing Options | 08/10/2026 | 08/10/2026 | [AWS Skill Builder](https://skillbuilder.aws/learn/94T2BEN85A/aws-cloud-practitioner-essentials) |
| 6 | - Review how to launch and manage an EC2 instance<br>&emsp;+ Launch an EC2 instance<br>&emsp;+ Configure a key pair and a security group<br>&emsp;+ Connect via SSH<br>&emsp;+ Attach an EBS volume<br>&emsp;+ Assign an IAM role to an EC2 instance<br>- Compare stopping and terminating an instance | 09/10/2026 | 09/10/2026 | [Amazon EC2](https://000004.awsfcaj.com/)<br>[IAM Role for EC2](https://000048.awsfcaj.com/) |

### Week 2 Achievements

* Identified **six benefits of cloud computing**
  * Replace upfront investment with usage-based spending.
  * Reduce costs through economies of scale.
  * Reduce the risk of overestimating or underestimating capacity needs.
  * Deploy applications faster and adapt to changing requirements.
  * Spend less time operating data centers.
  * Deploy applications globally with ease.

* Learned how the **AWS Shared Responsibility Model** divides security responsibilities
  * AWS protects the physical infrastructure, hardware, and virtualization layer.
  * Customers manage their data, access permissions, and resource security settings.

* Distinguished the roles of AWS cost management tools
  * **Billing and Cost Management** shows invoices and the remaining AWS credit balance.
  * **Cost Explorer** helps track and analyze costs by service and time period.
  * **AWS Budgets** lets users set budgets and receive email alerts when actual or forecasted costs exceed a defined threshold.

* Learned how **AWS IAM** manages access to resources
  * An **IAM user** represents an identity in an AWS account.
  * An **IAM group** brings together IAM users who need the same permissions.
  * An **IAM role** lets users or AWS services obtain temporary access.
  * An **IAM policy** specifies which actions are allowed or denied on resources.
  * The **principle of least privilege** means granting only the permissions required for a task.

* Identified the main components involved in launching an **Amazon EC2** instance
  * An **AMI** defines the operating system and preinstalled software.
  * The **instance type** determines CPU, memory, and network capacity.
  * A **key pair** supports authentication for SSH connections.
  * A **security group** controls inbound and outbound traffic.
  * An **EBS volume** provides storage for the instance.

* Compared **On-Demand Instances, Reserved Instances, Savings Plans, and Spot Instances** and identified suitable use cases for each EC2 pricing option.

* Learned the difference between **stopping and terminating** an EC2 instance. EBS volumes can still incur storage charges while an instance is stopped, so it is important to check for unused resources and clean them up after each lab.
