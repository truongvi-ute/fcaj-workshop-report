---
title: "Week 12 Worklog"
date: 2026-12-14
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

### Week 12 Objectives

* Apply what I learned in [week 11](../1.11-week11/) to test AWS WAF on CloudFront and trace configuration changes in OmniInbox.
* Analyze estimated AWS WAF costs, evaluate the CloudFront Free pricing plan for cost optimization, and review the resource cleanup procedure.

### Tasks for the week

| Day | Task | Scheduled date | Completion date | References |
| --- | --- | --- | --- | --- |
| Mon | Review how CloudFront routes requests to S3 and the REST API. | 14/12/2026 | 14/12/2026 | [CloudFront](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/add-origin-custom-headers.html) |
| Tue | Test AWS WAF, check the results in CloudWatch, and look up events in CloudTrail. | 15/12/2026 | 15/12/2026 | [AWS WAF](https://docs.aws.amazon.com/waf/latest/developerguide/web-acl-associating-aws-resource.html)<br>[AWS CloudTrail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/view-cloudtrail-events.html) |
| Wed | Calculate the share of estimated costs attributable to AWS WAF and compare the total with the monthly budget. | 16/12/2026 | 16/12/2026 | [Project proposal](../../2-proposal/)<br>[AWS Pricing Calculator](https://calculator.aws/#/estimate?id=2ec318ee48e87a4d9bcf951d3d545e9e7c58b79f) |
| Thu | Check CloudFront Free plan allowances and compare projected monthly costs against pay-as-you-go. | 17/12/2026 | 17/12/2026 | [CloudFront Pricing](https://aws.amazon.com/cloudfront/pricing/)<br>[AWS Pricing Calculator](https://calculator.aws/#/estimate?id=b619df39bfe60958c523bab4a49ce7bba362bd23) |
| Fri | Review the cleanup sequence after the demo and identify shared resources to retain. | 18/12/2026 | 18/12/2026 | [AWS resource management](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/checklistforunwantedcharges.html) |

### Week 12 Achievements

* Verified that CloudFront routes requests for the web interface to S3 and API requests to API Gateway.
* Compared HTTP responses with CloudWatch metrics to identify the AWS WAF rule group that blocked a request.
* Looked up the web ACL creation time in CloudTrail and confirmed that logs reached S3.
* AWS WAF accounted for **USD 7.01 of the USD 8.45 monthly total** in the [week 9 estimate](../1.9-week9/), or about 83.0%. The estimate was **USD 1.55** below the USD 10 monthly budget, excluding Amazon Bedrock and taxes.
* Checked the **CloudFront Free** plan for the distribution (**Within allowance**) and evaluated its trade-offs (1 million requests/100 GB per month, up to 5 WAF rules, no CAPTCHA or per-request logs). Switching from pay-as-you-go in the next phase could reduce the projected monthly total from **USD 8.45** to **USD 1.27**, saving **USD 7.18/month (85%)** (plan switch not applied yet; see [section 5.5](../../5-workshop/5-cost-optimization/)).
* Reviewed the cleanup sequence for the end of the demo. The first steps are to save necessary data, stop incoming messages, and check the queues for outstanding messages. Shared resources such as the log bucket and SNS topics should be retained.
