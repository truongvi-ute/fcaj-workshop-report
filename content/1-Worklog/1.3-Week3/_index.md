---
title: "Week 3 Worklog"
date: 2026-10-12
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Week 3 Objectives

* Understand the structure of AWS Global Infrastructure.
* Learn how to design and manage a virtual private cloud using Amazon VPC.
* Get familiar with the AWS CLI and AWS CloudShell.

### Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Study Module 4 – Going Global<br>&emsp;+ AWS Regions<br>&emsp;+ Availability Zones<br>&emsp;+ Edge Locations<br>- Review the criteria for selecting a Region | 12/10/2026 | 12/10/2026 | [AWS Skill Builder](https://skillbuilder.aws/learn/94T2BEN85A/aws-cloud-practitioner-essentials) |
| 3 | - Study Module 5 – Networking<br>&emsp;+ Amazon VPC<br>&emsp;+ CIDR blocks<br>&emsp;+ Public and private subnets<br>&emsp;+ Route tables<br>&emsp;+ Internet gateways and NAT gateways | 13/10/2026 | 13/10/2026 | [AWS Skill Builder](https://skillbuilder.aws/learn/94T2BEN85A/aws-cloud-practitioner-essentials) |
| 4 | - Review how to set up an Amazon VPC<br>&emsp;+ Create a VPC<br>&emsp;+ Divide the network into subnets<br>&emsp;+ Create an internet gateway<br>&emsp;+ Configure route tables | 14/10/2026 | 14/10/2026 | [Amazon VPC](https://000003.awsfcaj.com/) |
| 5 | - Explore network security controls<br>&emsp;+ Security groups<br>&emsp;+ Network ACLs<br>- Compare stateful and stateless filtering<br>- Learn about AWS Site-to-Site VPN and AWS Direct Connect | 15/10/2026 | 15/10/2026 | [Amazon VPC](https://000003.awsfcaj.com/) |
| 6 | - Explore the AWS CLI and AWS CloudShell<br>- Review basic commands<br>&emsp;+ Check account information<br>&emsp;+ List EC2 instances<br>&emsp;+ List S3 buckets | 16/10/2026 | 16/10/2026 | [AWS CLI](https://000011.awsfcaj.com/)<br>[AWS CloudShell](https://docs.aws.amazon.com/cloudshell/latest/userguide/welcome.html) |

### Week 3 Achievements

* Identified the main components of **AWS Global Infrastructure**
  * A **Region** is a geographic area that contains multiple Availability Zones.
  * An **Availability Zone (AZ)** consists of one or more data centers with independent power, networking, and cooling.
  * An **Edge Location** delivers content closer to end users to reduce latency.

* Identified four criteria for selecting an AWS Region
  * Compliance with data residency requirements.
  * Geographic proximity to users.
  * Availability of the required AWS services.
  * Service pricing in each Region.

* Learned how the main components of **Amazon VPC** work together
  * A **VPC** provides an isolated network environment on AWS.
  * A **CIDR block** defines the network's IP address range.
  * **Subnets** divide a VPC into smaller networks.
  * A **route table** determines where network traffic goes.
  * An **internet gateway** connects a VPC to the internet.
  * A **public NAT gateway** allows resources in a private subnet to access the internet without assigning a public IPv4 address to each resource.

* Learned how to divide a VPC address range of 10.0.0.0/16 into subnets across two Availability Zones using the following example.

  | Subnet | CIDR Block | Availability Zone |
  | --- | --- | --- |
  | Public Subnet 1 | 10.0.1.0/24 | AZ 1 |
  | Public Subnet 2 | 10.0.2.0/24 | AZ 2 |
  | Private Subnet 1 | 10.0.3.0/24 | AZ 1 |
  | Private Subnet 2 | 10.0.4.0/24 | AZ 2 |

* Compared the two mechanisms for controlling VPC traffic.

  | Criterion | Security Group | Network ACL |
  | --- | --- | --- |
  | Scope | Resource level | Subnet level |
  | Filtering | Stateful | Stateless |
  | Rules | Allow | Allow and deny |
  | Return traffic | Automatically allowed for permitted connections | Requires rules for both directions |

* Distinguished two ways to connect an on-premises network to AWS
  * **AWS Site-to-Site VPN** establishes an encrypted connection over the internet.
  * **AWS Direct Connect** provides a dedicated network connection between an organization and AWS.

* Became familiar with **AWS CloudShell** and the syntax of basic AWS CLI commands
  * aws sts get-caller-identity – Identify the user or role making the request.
  * aws ec2 describe-instances – View EC2 instances in the current Region.
  * aws s3 ls – List the account's S3 buckets.
