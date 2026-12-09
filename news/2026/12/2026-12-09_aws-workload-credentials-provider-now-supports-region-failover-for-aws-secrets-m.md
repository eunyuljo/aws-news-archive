---
title: "AWS Workload Credentials Provider now supports Region failover for AWS Secrets Manager"
date: "2026-12-09"
service: "SecretsManager"
link: "https://aws.amazon.com/about-aws/whats-new/2026/12/aws-workload-credentials-provider-failover/"
tags: ["SecretsManager", "2026", "new-region"]
nav_exclude: true
---

# AWS Workload Credentials Provider now supports Region failover for AWS Secrets Manager

**날짜:** 2026년 12월 09일
**서비스:** SecretsManager
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/12/aws-workload-credentials-provider-failover/

## 내용

The AWS Workload Credentials Provider now supports Region failover, improving availability for applications that use AWS Secrets Manager during Regional disruptions or throttling.&nbsp;If your primary Region becomes unavailable, the provider automatically retrieves secrets from a failover Region that you configure, so your applications can continue to retrieve secrets during a Regional disruption. &nbsp; 
The provider always tries your primary Region first and fails over only when it encounters errors that might succeed in another Region, such as service errors, timeouts, or throttling. For role-based access, the provider also fails over AWS STS credential requests. 
To use this feature, configure a default failover Region or specify different failover Regions for individual secrets. Your secrets need to exist in both Regions with the same name and value. Secrets Manager multi-Region secrets handle this automatically. &nbsp; 
Region failover is available in all AWS Regions where AWS Secrets Manager is available. To get started, see the documentation and the GitHub repository.

## 핵심 요약

요약 미지원
