---
title: "AWS Compute Optimizer automation rules now support organizational units"
date: "2026-11-23"
service: "EBS"
link: "https://aws.amazon.com/about-aws/whats-new/2026/11/aws-compute-optimizer/"
tags: ["EBS", "2026", "price-reduction", "new-region", "performance"]
nav_exclude: true
---

# AWS Compute Optimizer automation rules now support organizational units

**날짜:** 2026년 11월 23일
**서비스:** EBS
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/11/aws-compute-optimizer/

## 내용

AWS Compute Optimizer automation rules can now target the organizational units (OUs) you manage with AWS Organizations, making it easier for large organizations to scale optimization across their accounts. Previously, management accounts could target up to 50 member accounts per rule. Now, a single rule can cover every account in an OU, including accounts added later. You also have the flexibility to exclude specific child OUs or member accounts as needed.  Automation rules help you save cost and improve performance by applying recommended actions on a daily, weekly, or monthly schedule when they match your criteria. These actions include cleaning up unattached Amazon Elastic Block Store (Amazon EBS) volumes and upgrading volumes to the latest-generation volume types. For example, from your management account, you can create an automation rule to clean up unattached volumes across your entire organization, while allowing resource owners to tag and exclude volumes they want to keep.  To get started, turn on Automation for your selected OUs. Then, create rules that target them. Support for OUs is available in all AWS Regions where Compute Optimizer automation rules are available. To learn more, see Enabling Automation for your organization in the AWS Compute Optimizer User Guide, or visit the AWS Compute Optimizer product page.

## 핵심 요약

요약 미지원
