---
title: "Week 5 Worklog"
date: 2026-10-26
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Week 5 Objectives

* Learn how to deliver content and protect web applications with Amazon CloudFront and AWS WAF.
* Understand the fundamentals of AWS databases and how to organize data in Amazon DynamoDB.

### Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Explore Amazon CloudFront<br>&emsp;+ Content delivery network (CDN)<br>&emsp;+ Distribution and origin<br>&emsp;+ Cache behavior<br>&emsp;+ Origin Access Control (OAC)<br>- Learn how to use CloudFront with Amazon S3 | 26/10/2026 | 26/10/2026 | [Amazon CloudFront](https://000094.awsfcaj.com/) |
| 3 | - Explore AWS WAF<br>&emsp;+ Web access control list (web ACL)<br>&emsp;+ AWS Managed Rules<br>&emsp;+ IP sets<br>&emsp;+ Rate-based rules<br>- Learn how to integrate AWS WAF with CloudFront | 27/10/2026 | 27/10/2026 | [AWS WAF](https://000026.awsfcaj.com/) |
| 4 | - Explore Module 7 – Databases<br>&emsp;+ Amazon RDS<br>&emsp;+ Amazon Aurora<br>&emsp;+ Amazon DynamoDB<br>&emsp;+ Amazon ElastiCache<br>- Compare SQL and NoSQL databases | 28/10/2026 | 28/10/2026 | [AWS Skill Builder](https://skillbuilder.aws/learn/94T2BEN85A/aws-cloud-practitioner-essentials) |
| 5 | - Explore Amazon DynamoDB<br>&emsp;+ Tables, items, and attributes<br>&emsp;+ Partition keys and sort keys<br>&emsp;+ Global secondary indexes (GSIs)<br>- Compare on-demand and provisioned capacity | 29/10/2026 | 29/10/2026 | [Amazon DynamoDB](https://000060.awsfcaj.com/) |
| 6 | - Review DynamoDB operations and features<br>&emsp;+ Create, read, update, and delete (CRUD)<br>&emsp;+ Query and Scan<br>&emsp;+ Conditional writes<br>&emsp;+ Time to Live (TTL)<br>- Learn how to connect Lambda to DynamoDB | 30/10/2026 | 30/10/2026 | [Amazon DynamoDB](https://000060.awsfcaj.com/)<br>[AWS Documentation](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Introduction.html) |

### Week 5 Achievements

* Learned how **Amazon CloudFront** delivers content through a content delivery network (CDN)
  * A user requests content from CloudFront.
  * CloudFront routes the request to an appropriate edge location.
  * A **cache hit** occurs when CloudFront can serve the requested content from the cache.
  * On a **cache miss**, CloudFront retrieves the content from another cache layer or the origin, caches it according to the configured policy, and returns it to the user.

* Learned how to use **Amazon CloudFront with Amazon S3** to deliver a static website
  * Store HTML, CSS, JavaScript, and image files in an S3 bucket.
  * Configure the S3 bucket as the origin for a CloudFront distribution.
  * Use Origin Access Control (OAC) to authenticate requests from CloudFront to S3.
  * Keep Block Public Access enabled and configure the bucket policy to restrict read access to the designated CloudFront distribution.

* Learned how **AWS WAF** protects web applications
  * A **web ACL** contains rules that control access to a web application.
  * **AWS Managed Rules** are rule groups that AWS maintains to help protect against common threats.
  * An **IP set** contains IP addresses that rules can use to allow or block requests.
  * **Rate-based rules** limit requests that exceed a configured rate threshold.
  * AWS WAF can inspect and filter requests at CloudFront before they reach the origin.

* Compared relational and nonrelational databases.

  | Criterion | SQL | NoSQL |
  | --- | --- | --- |
  | Data structure | Tables, rows, and columns | Key-value pairs, documents, graphs |
  | Schema | Usually predefined | Flexible |
  | Data relationships | Supports JOIN operations | Depends on the data model |
  | AWS services | Amazon RDS, Aurora | DynamoDB, DocumentDB |
  | Use cases | Order management, accounting | Messages, login sessions, event data |

* Identified the main use cases for AWS database and caching services
  * **Amazon RDS** is a managed relational database service that supports MySQL, PostgreSQL, SQL Server, and other database engines.
  * **Amazon Aurora** is a relational database compatible with MySQL and PostgreSQL.
  * **Amazon DynamoDB** is a fully managed, serverless NoSQL database.
  * **Amazon ElastiCache** caches data in memory to reduce retrieval time and the load on the primary database.

* Identified the core components of **Amazon DynamoDB**.

  | Component | Purpose |
  | --- | --- |
  | Table | A collection of items |
  | Item | An individual data record |
  | Attribute | A property of an item |
  | Partition key (PK) | Determines the data partition |
  | Sort key (SK) | Distinguishes and orders items with the same partition key |
  | Global secondary index (GSI) | Supports queries using a key that can differ from the table's primary key |

* Compared the two DynamoDB read and write capacity modes
  * **On-demand** charges for read and write requests and suits applications with unpredictable traffic.
  * **Provisioned** lets users configure read capacity units (RCUs) and write capacity units (WCUs) in advance and suits applications with relatively stable traffic.

* Learned how to retrieve and manage data in DynamoDB
  * **GetItem** retrieves one item by its primary key.
  * **PutItem** creates an item or replaces an existing item.
  * **UpdateItem** modifies the attributes of an item.
  * **DeleteItem** removes an item.
  * **Query** retrieves items by partition key and can narrow the results with a sort key condition.
  * **Scan** reads through a table or index.
  * A **conditional write** proceeds only when a specified condition is met, which can help prevent duplicate writes.
  * **Time to Live (TTL)** automatically removes expired items asynchronously.
