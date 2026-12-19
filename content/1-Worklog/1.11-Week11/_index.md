---
title: "Week 11 Worklog"
date: 2026-12-07
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Week 11 Objectives

* Review access permissions and explore how AWS WAF protects OmniInbox through CloudFront.
* Prepare authentication test cases and compare the roles of CloudWatch and CloudTrail.

### Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Review AWS Lambda permissions<br>&emsp;+ Execution roles<br>&emsp;+ Trust policies<br>- Add permissions for the WebSocket API | 07/12/2026 | 07/12/2026 | [WebSocket IAM](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-websocket-control-access-iam.html) |
| 3 | - Explore how AWS WAF works with CloudFront<br>&emsp;+ Web ACLs<br>&emsp;+ Managed rules<br>&emsp;+ Rate-based rules<br>- Learn how to protect the origin | 08/12/2026 | 08/12/2026 | [AWS WAF](https://docs.aws.amazon.com/waf/latest/developerguide/web-acl-associating-aws-resource.html)<br>[CloudFront](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/add-origin-custom-headers.html) |
| 4 | - Explore AWS CloudTrail<br>&emsp;+ Management events<br>&emsp;+ Event history<br>- Compare CloudTrail and CloudWatch | 09/12/2026 | 09/12/2026 | [AWS CloudTrail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/view-cloudtrail-events.html) |
| 5 | - Prepare authentication test cases<br>&emsp;+ User sign-in<br>&emsp;+ Webhook authentication<br>&emsp;+ WebSocket connections<br>- Define the expected outcome for each case | 10/12/2026 | 10/12/2026 | [Amazon Cognito](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools.html)<br>[API Gateway](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-websocket-control-access-iam.html) |
| 6 | - Review the security architecture<br>&emsp;+ Resource access permissions<br>&emsp;+ Management of sensitive information<br>&emsp;+ Activity monitoring<br>- Compare the system configuration with the architecture diagram | 11/12/2026 | 11/12/2026 | [IAM Best Practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) |

### Week 11 Achievements

* Identified the permissions AWS Lambda needs to interact with the WebSocket API.
  * Use execute-api:ManageConnections to send data to WebSocket clients.
  * Limit access to the relevant API and deployment stage.
  * Identify which functions need to send real-time updates.

* Learned how **AWS WAF** works with Amazon CloudFront to protect web applications.
  * A web ACL groups rules that control access.
  * Managed rules help detect and block suspicious requests.
  * Rate-based rules help limit request rates.
  * Reviewed the differences between the Allow, Block, and Count actions.

* Learned how the backend can use a custom header that CloudFront sends to API Gateway to identify requests that pass through CloudFront and restrict direct access to the origin.

* Learned how to use **AWS CloudTrail** to track administrative activity on AWS resources.
  * Identify who performed an action.
  * Look up when an event occurred and which service recorded it.
  * Trace the creation, modification, and deletion of resources.
  * Investigate the causes of incidents.

* Compared the purposes of CloudWatch and CloudTrail.

  | Criterion | CloudWatch | CloudTrail |
  | --- | --- | --- |
  | Purpose | Monitor system operations | Track administrative activity |
  | Data | Metrics and logs | API events |
  | Use cases | Monitor performance and alert on errors | Audit access and review changes to resources |

* Identified test cases for authentication in OmniInbox.

  | Test case | Expected result |
  | --- | --- |
  | Call a protected API without signing in | 401 Unauthorized |
  | Send a webhook request with an invalid secret | 403 Forbidden |
  | Connect to the WebSocket API without a ticket | 401 Unauthorized |
  | Present an expired or previously used ticket | 401 Unauthorized |

* Planned how to verify AWS WAF in [week 12](../1.12-week12/) using CloudWatch metrics for blocked requests and CloudTrail events for configuration changes.
