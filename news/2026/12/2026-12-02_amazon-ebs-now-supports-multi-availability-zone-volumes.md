---
title: "Amazon EBS now supports multi-Availability Zone volumes"
date: "2026-12-02"
service: "EBS"
link: "https://aws.amazon.com/about-aws/whats-new/2026/11/ebs-multi-az-volumes"
tags: ["EBS", "2026", "new-region"]
nav_exclude: true
---

# Amazon EBS now supports multi-Availability Zone volumes

**날짜:** 2026년 12월 02일
**서비스:** EBS
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/11/ebs-multi-az-volumes

## 내용

Amazon EBS now supports multi-Availability Zone volumes for increased resilience within a Region. EBS has always replicated your data within a single-Availability Zone (AZ) and now with multi-AZ volumes your data is synchronously written across two independent Availability Zones, increasing availability and durability. For gp3 and io2, your data stays available through planned application downtime and unexpected events without you having to build and manage your own cross-AZ replication. 
You can now keep the data for your business-critical workloads in sync across two AZs. With multi-AZ volumes, you choose a standby AZ and EBS synchronously replicates your data to it. You keep using the EBS APIs you already know, and you initiate failover with a single API call when you are ready. You now have a recovery point objective of zero and 10-nines (99.99999999%) of durability for io2 volumes and 6-nines (99.9999%) of durability for gp3. 
EBS multi-AZ volumes are available in the majority of AWS regions. For the full list of supported regions, visit the AWS Capabilities tool in Builder Center&nbsp;or see the user guide. To learn more, visit the product page, pricing page, and documentation.

## 핵심 요약

요약 미지원
