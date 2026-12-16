---
title: "Amazon EKS now publishes cluster lifecycle events to Amazon EventBridge"
date: "2026-12-16"
service: "EKS"
link: "https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-eks-event-notifications-eventbridge/"
tags: ["EKS", "2026", "price-reduction", "new-region", "security"]
nav_exclude: true
---

# Amazon EKS now publishes cluster lifecycle events to Amazon EventBridge

**날짜:** 2026년 12월 16일
**서비스:** EKS
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-eks-event-notifications-eventbridge/

## 내용

Amazon Elastic Kubernetes Service (Amazon EKS) now publishes events to Amazon EventBridge when you create, update, or delete a cluster, and when Amazon EKS updates your cluster’s platform version or automatically upgrades its Kubernetes version. These events help cluster administrators and platform teams monitor cluster changes, alert the right owners, and respond automatically, without polling Amazon EKS APIs. 
As part of managing your cluster’s control plane, Amazon EKS regularly rolls out new platform versions with security fixes and enhancements, and automatically upgrades clusters that reach the end of standard or extended support. With these events in EventBridge, you can now track these updates alongside the cluster changes you make. For example, when you troubleshoot an issue, this enables you to see platform version updates and other cluster changes next to your application changes, so you can quickly narrow down the cause. As another example, you can automatically notify your security team when a cluster update changes security settings, such as endpoint access or logging. 
These events are available in all commercial AWS Regions&nbsp;and the AWS GovCloud (US) Regions where Amazon EKS is available. Amazon EKS publishes these events automatically to Amazon EventBridge at no additional cost. To get started, create a rule in Amazon EventBridge that matches Amazon EKS events. To learn more, see Cluster lifecycle events and Managed update events in the Amazon EKS User Guide.

## 핵심 요약

요약 미지원
