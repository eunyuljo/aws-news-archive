---
title: "AWS Elastic Disaster Recovery now supports Amazon EBS multi-AZ volumes"
date: "2026-12-02"
service: "EBS"
link: "https://aws.amazon.com/about-aws/whats-new/2026/11/aws-drs-supports-ebs-multi-az/"
tags: ["EBS", "2026", "new-region"]
nav_exclude: true
---

# AWS Elastic Disaster Recovery now supports Amazon EBS multi-AZ volumes

**날짜:** 2026년 12월 02일
**서비스:** EBS
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/11/aws-drs-supports-ebs-multi-az/

## 내용

AWS Elastic Disaster Recovery (AWS DRS) now supports Amazon EBS multi-AZ volumes, which synchronously replicate every write across two Availability Zones in the same Region. EBS multi-AZ protects your workload across Availability Zones, and AWS DRS protects it across AWS Regions. After an EBS multi-AZ volume failover, AWS DRS automatically continues replicating the same source server from the standby instance. You don’t need to reinstall anything or onboard the server again, and your recovery points and settings stay the same. Customers running mission-critical applications can now combine Availability Zone resilience and Region-level disaster recovery without gaps in protection. 
This feature is available in all commercial AWS Regions where both AWS DRS and Amazon EBS Multi-AZ volumes are available. To get started, see the AWS DRS User Guide.

## 핵심 요약

요약 미지원
