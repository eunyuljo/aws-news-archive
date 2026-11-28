---
title: "Amazon CloudWatch announces basic OpenTelemetry enrichment at no additional cost"
date: "2026-11-28"
service: "EC2"
link: "https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-cloudwatch-opentelemetry-enrichment/"
tags: ["EC2", "2026", "price-reduction", "new-region"]
nav_exclude: true
---

# Amazon CloudWatch announces basic OpenTelemetry enrichment at no additional cost

**날짜:** 2026년 11월 28일
**서비스:** EC2
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-cloudwatch-opentelemetry-enrichment/

## 내용

Amazon CloudWatch now offers basic OpenTelemetry enrichment for AWS service metrics at no additional cost. Basic enrichment turns the metrics that AWS services publish to CloudWatch into OpenTelemetry data points you can query with PromQL. It covers metrics that identify a resource, such as Amazon EC2 CPUUtilization with an InstanceId dimension. Enriched metrics get resource attributes for the Amazon Resource Name, cloud provider, Region, and account ID, plus an instrumentation scope naming the source service. Your original CloudWatch dimensions become data point attributes. 
To query AWS resource tags as PromQL labels, choose resource tag enrichment instead. It is charged as OTel Vended Metric Enrichment, and you can switch levels at any time. Your AWS service metrics stay available through existing CloudWatch APIs. 
When you set up CloudWatch Omni, basic enrichment is enabled by default, so you can query your AWS service metrics with PromQL right away. Any account can also enable it directly in the CloudWatch console, AWS Command Line Interface, or the AWS SDKs. Basic enrichment is available in all AWS Regions where CloudWatch OpenTelemetry metrics are supported. To learn more, see AWS vended metrics in OpenTelemetry format. For pricing, see Amazon CloudWatch pricing.

## 핵심 요약

요약 미지원
