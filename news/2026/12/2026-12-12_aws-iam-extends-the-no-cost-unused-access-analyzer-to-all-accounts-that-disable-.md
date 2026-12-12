---
title: "AWS IAM extends the no-cost unused access analyzer to all accounts that disable role manager"
date: "2026-12-12"
service: "IAM"
link: "https://aws.amazon.com/about-aws/whats-new/2026/12/iam-extends-no-cost-analyzer/"
tags: ["IAM", "2026", "GA", "price-reduction", "new-region", "security"]
nav_exclude: true
---

# AWS IAM extends the no-cost unused access analyzer to all accounts that disable role manager

**날짜:** 2026년 12월 12일
**서비스:** IAM
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/12/iam-extends-no-cost-analyzer/

## 내용

Starting today, AWS Identity and Access Management (IAM) provides every account that disables role manager with a no-cost unused access analyzer in IAM Access Analyzer for 120 days, once per account. Previously, the no-cost period was 90 days, and only accounts created using the new AWS experience, where role manager is enabled by default, received the no-cost analyzer. The analyzer reports unused permissions without changing any roles or permissions, so you can scope down your roles toward least privilege. 
If your account already has a no-cost analyzer, its no-cost period extends from 90 days to 120 days, counted from the date AWS created the analyzer. If your account disabled role manager before this launch and has not received a no-cost analyzer, AWS provides one the next time you disable role manager. 
After the no-cost period ends, AWS removes the no-cost analyzer and its findings. The removal does not change your roles, permissions, or charges. If your account has no other unused access analyzer and you want to keep getting findings, you can create one at standard IAM Access Analyzer pricing. 
This capability is available in all commercial AWS Regions. To learn more, see the IAM User Guide.

## 핵심 요약

요약 미지원
