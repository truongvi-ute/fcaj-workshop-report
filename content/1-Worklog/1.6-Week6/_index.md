---
title: "Week 6 Worklog"
date: 2026-11-02
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Week 6 Objectives

* Explore data security and encryption on AWS.
* Learn how to manage sensitive information, authenticate users, and track activity in an AWS account.

### Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Explore Module 9 – Security<br>&emsp;+ Data protection<br>&emsp;+ Encryption at rest<br>&emsp;+ Encryption in transit<br>- Explore AWS Key Management Service (KMS) | 02/11/2026 | 02/11/2026 | [AWS Skill Builder](https://skillbuilder.aws/learn/94T2BEN85A/aws-cloud-practitioner-essentials)<br>[AWS KMS](https://000033.awsfcaj.com/) |
| 3 | - Explore AWS Systems Manager Parameter Store<br>&emsp;+ String, StringList, and SecureString<br>&emsp;+ Standard and advanced parameters<br>&emsp;+ Parameter access permissions<br>- Compare Parameter Store and AWS Secrets Manager | 03/11/2026 | 03/11/2026 | [Parameter Store](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-parameter-store.html) |
| 4 | - Explore Amazon Cognito<br>&emsp;+ User pools and identity pools<br>&emsp;+ App clients<br>&emsp;+ Password policies<br>&emsp;+ Multi-factor authentication (MFA)<br>- Learn how to manage user accounts | 04/11/2026 | 04/11/2026 | [Amazon Cognito](https://000141.awsfcaj.com/) |
| 5 | - Explore JSON Web Tokens (JWTs)<br>&emsp;+ Header, payload, and signature<br>&emsp;+ ID and access tokens<br>&emsp;+ Refresh tokens<br>- Learn how Cognito handles sign-in and maintains user sessions | 05/11/2026 | 05/11/2026 | [Cognito Tokens](https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-tokens-with-identity-providers.html) |
| 6 | - Explore AWS CloudTrail<br>&emsp;+ Event history<br>&emsp;+ Management events<br>&emsp;+ Data events<br>&emsp;+ Trails<br>- Learn how to look up activity in an AWS account | 06/11/2026 | 06/11/2026 | [AWS CloudTrail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html) |

### Week 6 Achievements

* Distinguished two ways to protect data with encryption on AWS
  * **Encryption at rest** protects data stored in Amazon S3, Amazon EBS, and Amazon DynamoDB.
  * **Encryption in transit** protects data as it travels over a network using protocols such as HTTPS and TLS.

* Learned how **AWS Key Management Service (KMS)** supports key creation, management, and access control.
  * **AWS owned keys** are owned and managed by AWS.
  * **AWS managed keys** are created and managed by AWS services in the customer's account.
  * **Customer managed keys** are created and configured by customers, who also control access to them.

* Identified the parameter types in **AWS Systems Manager Parameter Store**.

  | Parameter type | Purpose |
  | --- | --- |
  | String | Stores a plain text value |
  | StringList | Stores a comma-separated list of values |
  | SecureString | Stores a value encrypted with AWS KMS |

* Compared **Parameter Store and AWS Secrets Manager**.

  | Criterion | Parameter Store | Secrets Manager |
  | --- | --- | --- |
  | Purpose | Manage configuration parameters | Manage secrets |
  | Encryption | AWS KMS for SecureString values | AWS KMS |
  | Automatic secret rotation | No built-in rotation | Supported |
  | Cost | No storage charge for standard parameters | Charges per secret and API call |

* Identified the main components and features of **Amazon Cognito**
  * A **user pool** manages accounts and authenticates users.
  * An **identity pool** provides temporary AWS credentials for access to authorized resources.
  * An **app client** defines how an application interacts with a user pool.
  * A **password policy** defines password length and complexity requirements.
  * **Multi-factor authentication (MFA)** adds an extra verification step to protect accounts.

* Learned the three parts of a **JSON Web Token (JWT)** signed by Cognito
  * The **header** identifies the token type and signing algorithm.
  * The **payload** contains claims such as user identity, access scopes, and expiration time, depending on the token type.
  * The **signature** helps verify the integrity and origin of the token.

* Distinguished the three token types in Amazon Cognito.

  | Token type | Purpose |
  | --- | --- |
  | ID token | Contains claims about the user's identity |
  | Access token | Authorizes access to permitted resources |
  | Refresh token | Obtains new ID and access tokens |

* Learned how Amazon Cognito authenticates users
  * The user enters sign-in credentials in the application.
  * Cognito verifies the credentials and authenticates the user.
  * After successful authentication, Cognito returns tokens to the application.
  * The application sends the access token with requests to a protected API.
  * When tokens expire, the application can use a valid refresh token to maintain the session.

* Identified the main features of **AWS CloudTrail**
  * **Event history** provides access to the last 90 days of management events in each Region.
  * **Management events** record operations that manage AWS resources.
  * **Data events** record operations on data when configured.
  * A **trail** delivers activity logs to Amazon S3 for long-term storage.
