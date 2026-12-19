---
title: "Week 4 Worklog"
date: 2026-10-19
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Week 4 Objectives

* Explore scalability and serverless architecture on AWS.
* Understand how AWS Lambda and AWS storage services work.

### Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Continue Module 2 – Compute in the Cloud<br>&emsp;+ Scalability and elasticity<br>&emsp;+ Amazon EC2 Auto Scaling<br>&emsp;+ Elastic Load Balancing<br>- Explore different types of load balancers | 19/10/2026 | 19/10/2026 | [AWS Skill Builder](https://skillbuilder.aws/learn/94T2BEN85A/aws-cloud-practitioner-essentials) |
| 3 | - Study Module 3 – Exploring Compute Services<br>&emsp;+ Serverless computing<br>&emsp;+ AWS Lambda<br>&emsp;+ Amazon ECS and Amazon EKS<br>&emsp;+ AWS Fargate<br>- Compare EC2, containers, and serverless computing | 20/10/2026 | 20/10/2026 | [AWS Skill Builder](https://skillbuilder.aws/learn/94T2BEN85A/aws-cloud-practitioner-essentials) |
| 4 | - Review how to create and configure an AWS Lambda function<br>&emsp;+ Create a Lambda function<br>&emsp;+ Configure the runtime and execution role<br>&emsp;+ Set environment variables<br>&emsp;+ Create a test event<br>&emsp;+ Review execution results and logs | 21/10/2026 | 21/10/2026 | [AWS Lambda](https://000022.awsfcaj.com/)<br>[AWS Documentation](https://docs.aws.amazon.com/lambda/latest/dg/getting-started.html) |
| 5 | - Explore Module 6 – Storage<br>&emsp;+ Amazon EBS<br>&emsp;+ Amazon EFS<br>&emsp;+ Amazon FSx<br>&emsp;+ Amazon S3<br>- Compare block, file, and object storage | 22/10/2026 | 22/10/2026 | [AWS Skill Builder](https://skillbuilder.aws/learn/94T2BEN85A/aws-cloud-practitioner-essentials) |
| 6 | - Learn how to use Amazon S3<br>&emsp;+ Create an S3 bucket<br>&emsp;+ Upload and download objects<br>&emsp;+ S3 storage classes<br>&emsp;+ S3 Versioning and Lifecycle<br>&emsp;+ Block Public Access and bucket policies | 23/10/2026 | 23/10/2026 | [Amazon S3](https://000057.awsfcaj.com/) |

### Week 4 Achievements

* Distinguished between **scalability and elasticity**
  * **Scalability** is the ability to expand capacity to meet growing demand.
  * **Elasticity** is the ability to add or release resources automatically as demand changes.
  * **Vertical scaling (scaling up or down)** changes a server's CPU or memory capacity.
  * **Horizontal scaling (scaling out or in)** increases or decreases the number of servers.

* Learned how **Amazon EC2 Auto Scaling** uses three main capacity settings
  * **Minimum capacity** is the minimum number of instances in the group.
  * **Desired capacity** is the target number of instances.
  * **Maximum capacity** is the upper limit on the number of instances.
  * Combining EC2 Auto Scaling with Elastic Load Balancing distributes incoming traffic across instances and improves availability.

* Compared three types of load balancers in **Elastic Load Balancing**
  * An **Application Load Balancer (ALB)** distributes HTTP and HTTPS traffic at the application layer.
  * A **Network Load Balancer (NLB)** distributes TCP, UDP, and TLS traffic with low latency.
  * A **Gateway Load Balancer (GWLB)** distributes traffic to virtual network appliances such as firewalls.

* Compared application deployment models on AWS.

  | Criterion | EC2 | Containers (ECS/EKS) | Lambda |
  | --- | --- | --- | --- |
  | Deployment unit | Virtual server | Container | Function |
  | Infrastructure management | Customer | Depends on the choice of EC2 or Fargate | AWS |
  | Scaling | Auto Scaling | Container scaling | Automatic |
  | Use case | Applications requiring server control | Microservices | Event processing |

* Learned how **AWS Lambda** works and identified its main components
  * A **trigger** initiates a function invocation.
  * The **event** contains the input data for the function.
  * The **handler** receives and processes the event.
  * The **context** provides information about the execution environment and the current invocation.
  * The **execution role** grants the function permission to access other AWS services.
  * **Environment variables** store function configuration values.

* Learned how to interpret Lambda execution reports in CloudWatch Logs
  * **Duration** shows how long the function ran.
  * **Billed Duration** shows the time used to calculate charges.
  * **Memory Size** shows the amount of memory allocated to the function.
  * **Max Memory Used** shows the highest recorded memory usage.

* Distinguished three types of data storage on AWS.

  | Storage type | Service | Use case |
  | --- | --- | --- |
  | Block storage | Amazon EBS | EC2 volumes and database storage |
  | File storage | Amazon EFS, Amazon FSx | Sharing files across servers |
  | Object storage | Amazon S3 | Images, videos, documents, and static websites |

* Learned the core concepts and features of **Amazon S3**
  * A **bucket** is a container for objects.
  * An **object** is a unit of data stored in a bucket.
  * **Storage classes** provide options for different access patterns and cost requirements.
  * **Versioning** retains multiple versions of an object to help recover from accidental overwrites or deletions.
  * **Lifecycle** rules automatically transition objects between storage classes or expire them.
  * **Block Public Access** helps prevent unintended public access.
  * A **bucket policy** controls access to the bucket and its objects.
