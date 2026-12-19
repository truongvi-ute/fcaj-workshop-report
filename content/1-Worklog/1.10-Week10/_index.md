---
title: "Week 10 Worklog"
date: 2026-11-30
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Week 10 Objectives

* Implement authentication, sensitive data management, and access control for OmniInbox.
* Apply AWS security principles to a real project.

### Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Set up Amazon Cognito<br>&emsp;+ User pool<br>&emsp;+ App client<br>&emsp;+ Authentication methods | 30/11/2026 | 30/11/2026 | [Amazon Cognito](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools.html) |
| 3 | - Manage user accounts<br>&emsp;+ Create support agent accounts<br>&emsp;+ Configure the password policy<br>- Test sign-in | 01/12/2026 | 01/12/2026 | [Cognito User Management](https://docs.aws.amazon.com/cognito/latest/developerguide/how-to-create-user-accounts.html) |
| 4 | - Set up SSM Parameter Store<br>&emsp;+ Manage sensitive information<br>&emsp;+ Encrypt data with AWS KMS<br>- Check parameter access permissions | 02/12/2026 | 02/12/2026 | [SSM Parameter Store](https://docs.aws.amazon.com/systems-manager/latest/userguide/secure-string-parameter-kms-encryption.html) |
| 5 | - Create IAM roles for AWS services<br>&emsp;+ AWS Lambda<br>&emsp;+ Amazon API Gateway<br>- Configure IAM policies for each function | 03/12/2026 | 03/12/2026 | [AWS IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_create_for-service.html) |
| 6 | - Review the security configuration<br>&emsp;+ Trust policies<br>&emsp;+ Permissions policies<br>&emsp;+ Scope of access to resources<br>- Compare the deployed resources with the architecture diagram | 04/12/2026 | 04/12/2026 | [IAM Best Practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) |

### Week 10 Achievements

* Deployed authentication and access control components for OmniInbox in the **Asia Pacific (Sydney)** Region.

* Used **Amazon Cognito** to manage and authenticate support agents.
  * Configured sign-in with email and password.
  * Restricted account creation to administrators.
  * Created two support agent accounts for testing.
  * Tested sign-in and checked the users' account confirmation status.

* Learned how three types of tokens support authentication and session management.
  * An **ID token** contains information about the user's identity.
  * An **access token** authorizes access to protected resources.
  * A **refresh token** lets the application obtain new tokens to renew the session.

* Used **SSM Parameter Store** to manage the webhook verification secret, origin verification secret, and Telegram bot token in one place.
  * Encrypted sensitive values using SecureString parameters and AWS KMS.
  * Reduced the risk of exposing credentials in source code.
  * Controlled access through IAM policies.

* Configured access permissions for AWS services.

  | Service | Number of IAM roles | Purpose |
  | --- | ---: | --- |
  | AWS Lambda | 5 | Grant each function the permissions it needs for its specific task |
  | Amazon API Gateway | 1 | Allow API Gateway to write logs to CloudWatch |

* Applied the **principle of least privilege** when writing IAM policies.
  * Granted only the permissions each function required.
  * Restricted access to specific resources.
  * Distinguished between trust policies and permissions policies.
  * Limited the use of policies that grant full access.

* Learned how to combine Amazon Cognito, IAM, SSM Parameter Store, and AWS KMS to secure a serverless application.
