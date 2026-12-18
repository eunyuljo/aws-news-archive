---
title: "Amazon SageMaker AI Flexible Training Plans now support cross-account sharing with AWS RAM"
date: "2026-12-18"
service: "SageMaker"
link: "https://aws.amazon.com/about-aws/whats-new/2026/12/sagemaker-training-plans-ram-sharing/"
tags: ["SageMaker", "2026", "new-region", "ai-ml"]
nav_exclude: true
---

# Amazon SageMaker AI Flexible Training Plans now support cross-account sharing with AWS RAM

**날짜:** 2026년 12월 18일
**서비스:** SageMaker
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/12/sagemaker-training-plans-ram-sharing/

## 내용

Amazon SageMaker AI Flexible Training Plans now integrate with AWS Resource Access Manager (AWS RAM), so you can share a training plan you own with other AWS accounts in your organization. Teams in those accounts can run workloads on the plan's reserved GPU capacity without buying capacity of their own.
Many organizations run machine learning across multiple AWS accounts, with separate accounts for each team, project, or environment. With cross-account sharing, a central team can buy training plans once and give them to the teams that need it. This raises utilization of reserved capacity while keeping each team's workloads in its own account.
To share a training plan, add it to an AWS RAM resource share and choose who can use it: specific AWS accounts, organizational units (OUs), or your entire organization in AWS Organizations. You can share a plan from the AWS RAM console or the AWS CLI.
Cross-account sharing is available in all AWS Regions where SageMaker Flexible Training Plans are available. Training plans are shared in the AWS Region where they were created. To get started, see Setting up cross-account sharing for SageMaker training plans in the Amazon SageMaker AI Developer Guide.

## 핵심 요약

요약 미지원
