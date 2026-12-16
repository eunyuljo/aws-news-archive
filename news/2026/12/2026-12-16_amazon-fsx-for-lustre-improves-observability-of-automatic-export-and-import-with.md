---
title: "Amazon FSx for Lustre improves observability of automatic export and import with new Amazon CloudWatch metrics"
date: "2026-12-16"
service: "CloudWatch"
link: "https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-fsx-lustre-cloudwatch-metrics/"
tags: ["CloudWatch", "2026", "price-reduction", "new-region", "performance"]
nav_exclude: true
---

# Amazon FSx for Lustre improves observability of automatic export and import with new Amazon CloudWatch metrics

**날짜:** 2026년 12월 16일
**서비스:** CloudWatch
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-fsx-lustre-cloudwatch-metrics/

## 내용

Amazon FSx for Lustre now provides four additional Amazon CloudWatch metrics for automatic export and import on data repository associations (DRAs). With these metrics, you gain visibility into how many exports and imports have completed successfully, and how many failed. 
Amazon FSx for Lustre provides fully managed file systems built on Lustre, the world's most popular open-source high-performance file system. You can use the CompletedOperations and FailedOperations metrics alongside the existing AgeOfOldestQueuedMessage and RepositoryRenameOperations metrics to improve the observability of automatic export and import. For example, if AgeOfOldestQueuedMessage is rising for automatic export, you can check the corresponding CompletedOperations metric to confirm whether exports are actively progressing. You can also use FailedOperations to monitor the rate of errors in automatic export and import, and set up Amazon CloudWatch alarms to be notified when they occur. 
These metrics are available at no additional cost for all FSx for Lustre file systems with automatic export or import enabled, in all AWS Regions where Amazon FSx for Lustre is available, excluding the Amazon Web Services China Regions. For complete regional availability, see the AWS Region Table. To learn more, see Monitoring automatic export and Monitoring automatic import in the Amazon FSx for Lustre User Guide.

## 핵심 요약

요약 미지원
