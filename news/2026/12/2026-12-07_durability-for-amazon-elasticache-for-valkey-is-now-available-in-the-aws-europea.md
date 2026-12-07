---
title: "Durability for Amazon ElastiCache for Valkey is now available in the AWS European Sovereign Cloud"
date: "2026-12-07"
service: "ElastiCache"
link: "https://aws.amazon.com/about-aws/whats-new/2026/12/elasticache-durability-european-sovereign-cloud/"
tags: ["ElastiCache", "2026", "GA", "price-reduction", "new-region", "performance", "ai-ml"]
nav_exclude: true
---

# Durability for Amazon ElastiCache for Valkey is now available in the AWS European Sovereign Cloud

**날짜:** 2026년 12월 07일
**서비스:** ElastiCache
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/12/elasticache-durability-european-sovereign-cloud/

## 내용

Durability for Amazon ElastiCache for Valkey is&nbsp;now available in the AWS European Sovereign Cloud (Germany) Region. With durability, you can use ElastiCache for workloads that need microsecond read latency and can't tolerate data loss, while meeting the data residency, operational autonomy, and resiliency needs of the AWS European Sovereign Cloud. 
ElastiCache durability stores your data in a Multi-AZ transactional log, which supports fast failover, recovery, and node restarts. You can choose from two write options. Synchronous writes persist data across at least two Availability Zones before responding to the client, providing zero data loss with single-digit millisecond write latency. Asynchronous writes persist data after responding to the client, keeping microsecond write latency at no additional cost. With asynchronous writes, up to 10 seconds of uncommitted data could be lost in a rare failure. Both options keep microsecond read latency. Customers can use durability for workloads such as long-term memory for AI agents, agent workflow state, retrieval-augmented generation (RAG) knowledge bases, payment tokenization, and real-time inventory management. 
Durability is supported for Valkey 9.0 and newer. You can enable it when you create a new cluster through the AWS Management Console, AWS SDK, or AWS CLI. To learn more, see the &nbsp;ElastiCache durability documentation&nbsp; and &nbsp;Amazon ElastiCache pricing&nbsp;.

## 핵심 요약

요약 미지원
