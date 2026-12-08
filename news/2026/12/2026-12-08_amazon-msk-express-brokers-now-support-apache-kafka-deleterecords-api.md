---
title: "Amazon MSK Express brokers now support Apache Kafka DeleteRecords API"
date: "2026-12-08"
service: "RDS"
link: "https://aws.amazon.com/about-aws/whats-new/2026/12/msk-express-deleterecords-api/"
tags: ["RDS", "2026", "GA", "price-reduction", "new-region", "performance"]
nav_exclude: true
---

# Amazon MSK Express brokers now support Apache Kafka DeleteRecords API

**날짜:** 2026년 12월 08일
**서비스:** RDS
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/12/msk-express-deleterecords-api/

## 내용

Amazon Managed Streaming for Apache Kafka (Amazon MSK) now supports the DeleteRecords API on Express brokers. DeleteRecords API allows applications to delete records before a specified offset in a topic partition. This allows customers to reduce storage costs by removing data that has been consumed by downstream applications. 
MSK Express Brokers are designed to deliver up to 3x more throughput per broker, scale up to 20x faster, and reduce recovery time by 90% compared to Standard Brokers running Apache Kafka. With this launch, customers can now use Kafka Streams applications on Express to purge processed data from repartition topics. These applications can clean up that data as required, preventing unnecessary data accumulation and storage charges. 
DeleteRecords API support is available for new and existing clusters in all AWS Regions where Express brokers are available, at no additional cost. You can use the API through existing Kafka tools, including kafka-delete-records.sh. To learn more, see the Amazon MSK Developer Guide.

## 핵심 요약

요약 미지원
