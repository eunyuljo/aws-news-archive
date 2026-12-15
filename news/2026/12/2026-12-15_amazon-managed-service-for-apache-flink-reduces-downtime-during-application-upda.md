---
title: "Amazon Managed Service for Apache Flink reduces downtime during application updates, maintenance, and scaling by 70%"
date: "2026-12-15"
service: "Config"
link: "https://aws.amazon.com/about-aws/whats-new/2026/12/managed-flink-reduces-downtime/"
tags: ["Config", "2026", "new-region"]
nav_exclude: true
---

# Amazon Managed Service for Apache Flink reduces downtime during application updates, maintenance, and scaling by 70%

**날짜:** 2026년 12월 15일
**서비스:** Config
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/12/managed-flink-reduces-downtime/

## 내용

Applications running Apache Flink 2.2 and later on Amazon Managed Service for Apache Flink now have at least 70% less downtime during updates, maintenance, and scaling, compared with open-source Apache Flink. As a result, downstream systems see less processing lag. Each of these operations now runs as a blue/green deployment in Amazon Managed Service for Apache Flink. A new job is prepared on new infrastructure while your current job keeps processing data. Your current job then stops and hands its state to the new job, which picks up where the current job left off with the same processing semantics, including exactly-once. 
The reduced downtime applies automatically to applications running Flink version 2.2 and later on Amazon Managed Service for Apache Flink, and requires no changes to your application code or configuration. It is available in all AWS Regions where Amazon Managed Service for Apache Flink is available. 
To learn more, see the Amazon Managed Service for Apache Flink Developer Guide.

## 핵심 요약

요약 미지원
