---
title: "Amazon DynamoDB global tables with multi-Region strong consistency now support converting single-Region tables with data"
date: "2026-12-15"
service: "DynamoDB"
link: "https://aws.amazon.com/about-aws/whats-new/2026/12/dynamodb-mrsc-convert-tables-data/"
tags: ["DynamoDB", "2026", "new-region", "performance"]
nav_exclude: true
---

# Amazon DynamoDB global tables with multi-Region strong consistency now support converting single-Region tables with data

**날짜:** 2026년 12월 15일
**서비스:** DynamoDB
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/12/dynamodb-mrsc-convert-tables-data/

## 내용

Amazon DynamoDB now supports converting an existing single-Region table that contains data into a global table with multi-Region strong consistency (MRSC). DynamoDB copies the existing data to the new replicas while the original table continues serving reads and writes, so you can adopt MRSC for an existing application without creating a replacement table, building a data migration pipeline, or moving application traffic. 
After the conversion completes, MRSC provides strongly consistent reads across Regions and a recovery point objective (RPO) of zero for acknowledged writes. This supports applications such as user profile management, inventory tracking, and order state management that require strong consistency and high availability across Regions. When a conversion begins, the table starts operating with the higher write and strongly consistent read latency of an MRSC global table, so you can validate your application against the MRSC latency profile before conversion completes. 
This capability is available in all 15 commercial AWS Regions where MRSC is supported, including US East (N. Virginia, Ohio), US West (Oregon), Canada (Central), Europe (Ireland, London, Paris, Frankfurt, Stockholm, Spain), and Asia Pacific (Tokyo, Seoul, Osaka, Mumbai, Singapore). 
To get started, use the AWS Management Console, AWS CLI, or DynamoDB API. For prerequisites, conversion steps, and latency considerations, see Converting a single-Region table to MRSC in the Amazon DynamoDB Developer Guide.

## 핵심 요약

요약 미지원
