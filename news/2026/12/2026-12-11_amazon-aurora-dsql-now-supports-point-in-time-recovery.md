---
title: "Amazon Aurora DSQL now supports point-in-time recovery"
date: "2026-12-11"
service: "Config"
link: "https://aws.amazon.com/about-aws/whats-new/2026/12/aurora-dsql-point-in-time-recovery/"
tags: ["Config", "2026", "new-region"]
nav_exclude: true
---

# Amazon Aurora DSQL now supports point-in-time recovery

**날짜:** 2026년 12월 11일
**서비스:** Config
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/12/aurora-dsql-point-in-time-recovery/

## 내용

Amazon Aurora DSQL is a serverless, distributed SQL database built for the highest levels of availability and virtually unlimited scale. With point-in-time recovery (PITR), you can now restore your Aurora DSQL cluster to any nanosecond within a configurable retention window of up to 35 days. PITR provides continuous backups with sub-second granularity. Previously, periodic snapshots meant data written between backups could not be recovered, leaving gaps in recovery coverage. Now, customers can recover from unwanted data changes caused by human or application errors by specifying a date and time, and Aurora DSQL creates a new cluster with the data as it existed at that exact moment.
Customers configure a retention window of 1 to 35 days using the Aurora DSQL console, AWS CLI, or AWS SDKs.
PITR is available in all AWS Regions where Aurora DSQL is available. PITR incurs charges for storage based on average cluster size plus journal writes retained within the configured retention window, and charges for restore operations. For pricing information, see Aurora DSQL pricing. To learn more, see point-in-time recovery in the Aurora DSQL User Guide.

## 핵심 요약

요약 미지원
