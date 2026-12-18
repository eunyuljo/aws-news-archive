---
title: "Amazon CloudWatch now supports AWS Config configuration items"
date: "2026-12-18"
service: "RDS"
link: "https://aws.amazon.com/about-aws/whats-new/2026/12/cloudwatch-aws-config-items/"
tags: ["RDS", "2026", "new-region", "security"]
nav_exclude: true
---

# Amazon CloudWatch now supports AWS Config configuration items

**날짜:** 2026년 12월 18일
**서비스:** RDS
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/12/cloudwatch-aws-config-items/

## 내용

Amazon CloudWatch now supports ingestion of AWS Config configuration items (CIs), so you can analyze changes to AWS resource configurations alongside operational telemetry in CloudWatch and Amazon CloudWatch Omni. AWS Config records a CI each time a resource changes, giving security, compliance, and operations teams a complete history of how resources are configured.
AWS Config delivers CIs to a CloudWatch Logs log group after it records the change, so you can query changes with CloudWatch Omni, Logs Insights, or set up alarms on specific changes, such as an opened security group rule. In CloudWatch Omni, CIs sit alongside your logs, metrics, and traces, so you can ask the Omni agent what changed before an incident started. Central security teams can use CloudWatch telemetry enablement rules to consistently collect CIs and centralization rules to aggregate data across their AWS Organization into a single account and region.
Delivery of AWS Config CIs to CloudWatch Logs is available in all AWS commercial Regions except Middle East (Bahrain). Delivery works with customer managed configuration recorders, and CIs are charged at standard CloudWatch Logs vended log rates.
To learn more, see Delivering configuration items to Amazon CloudWatch Logs in the AWS Config Developer Guide and Telemetry enablement rules in the Amazon CloudWatch User Guide. For pricing, see the Amazon CloudWatch pricing page.

## 핵심 요약

요약 미지원
