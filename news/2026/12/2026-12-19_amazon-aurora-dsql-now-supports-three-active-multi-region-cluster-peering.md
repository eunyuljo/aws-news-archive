---
title: "Amazon Aurora DSQL now supports three-active multi-Region cluster peering"
date: "2026-12-19"
service: "Aurora"
link: "https://aws.amazon.com/about-aws/whats-new/2026/12/aurora-dsql-three-active-multi-region-cluster-peering/"
tags: ["Aurora", "2026", "new-region"]
nav_exclude: true
---

# Amazon Aurora DSQL now supports three-active multi-Region cluster peering

**날짜:** 2026년 12월 19일
**서비스:** Aurora
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/12/aurora-dsql-three-active-multi-region-cluster-peering/

## 내용

Amazon Aurora DSQL now supports three-active multi-Region cluster peering. Each of the three peered Regions has its own endpoint and a full copy of your data, and applications in all three Regions read and write to one strongly consistent database. 
Until now, a multi-Region cluster had two peer Regions and a witness Region, which stores encrypted transaction logs but has no endpoint and no data access. A three-active cluster provides three Regional endpoints, so every Region in the cluster serves reads and writes. You choose the topology when you create a multi-Region cluster. 
Three-active multi-Region clusters are available in all AWS Regions where Aurora DSQL supports multi-Region clusters. To learn more, see Multi-Region cluster topologies in the Aurora DSQL User Guide.

## 핵심 요약

요약 미지원
