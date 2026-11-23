---
title: "AWS Systems Manager Automation now automates operational tasks in Azure and Google Cloud"
date: "2026-11-23"
service: "Inspector"
link: "https://aws.amazon.com/about-aws/whats-new/2026/11/systems-manager-multicloud-automation/"
tags: ["Inspector", "2026", "new-region", "security"]
nav_exclude: true
---

# AWS Systems Manager Automation now automates operational tasks in Azure and Google Cloud

**날짜:** 2026년 11월 23일
**서비스:** Inspector
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/11/systems-manager-multicloud-automation/

## 내용

AWS Systems Manager Automation now lets you create custom workflows (runbooks) that can automate operational tasks across Microsoft Azure, Google Cloud, and AWS resources. Automation helps you make changes safely at scale, such as remediating misconfigurations or cleaning up idle resources. Runbooks can roll out in controlled batches, pause for approval, and stop if errors pass a threshold. Instead of maintaining separate tools and credentials for each cloud, teams can now author and execute runbooks from a single place.
Six new runbook actions call Azure and Google Cloud APIs, check a resource's state, and wait for operations to finish without custom code. You can target Azure resources by subscription, region, resource group, resource type, and tag. Google Cloud resources can be targeted by project, zone, asset type, and label. For more complex logic, aws:executeScript now includes Azure and Google Cloud Python SDKs and gets short-lived credentials from your Systems Manager Cloud Connector, so you don't store secrets in runbooks. For example, you can stop tagged development virtual machines outside business hours or fix storage buckets that don't meet your security policy. To get started, use the AWS-provided runbooks that install the SSM Agent or the Amazon Inspector agent on your Azure or Google Cloud virtual machines, or create your own custom workflow.
This capability is available in all AWS Regions where you can create a Systems Manager Cloud Connector. To learn more, see Run automations on multicloud resources in the AWS Systems Manager User Guide, or visit the AWS Systems Manager product page.

## 핵심 요약

요약 미지원
