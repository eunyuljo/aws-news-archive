---
title: "Amazon MSK Express brokers, including data delivery to streaming tables for Apache Iceberg, are now available in the AWS European Sovereign Cloud (Germany) region"
date: "2026-12-15"
service: "S3"
link: "https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-msk-express-streaming-tables-for-apache-iceberg-additional-regions"
tags: ["S3", "2026", "GA", "price-reduction", "new-region", "performance"]
nav_exclude: true
---

# Amazon MSK Express brokers, including data delivery to streaming tables for Apache Iceberg, are now available in the AWS European Sovereign Cloud (Germany) region

**날짜:** 2026년 12월 15일
**서비스:** S3
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-msk-express-streaming-tables-for-apache-iceberg-additional-regions

## 내용

You can now create provisioned Amazon Managed Streaming for Apache Kafka (Amazon MSK) clusters with Express brokers in the AWS European Sovereign Cloud (Germany) region, on both M7g and AWS Graviton4-based M8g instances. You can also use Express brokers to deliver data to streaming tables for Apache Iceberg on Amazon S3 Tables. 
Express brokers are a broker type for Amazon MSK Provisioned designed to deliver up to 3x more throughput per broker, scale up to 20x faster, and reduce recovery time by 90% compared to Standard brokers running Apache Kafka. Express brokers come pre-configured with Kafka best practices by default, support all Kafka APIs, and provide the same low-latency performance that Amazon MSK customers expect, so you can continue using existing client applications without any changes. Express brokers on AWS Graviton4-based M8g deliver 15% lower compute costs, up to 45% lower P99 produce latency, and 2x faster catch-up for consumers that fall behind, compared to Express brokers on M7g instances. 
With data delivery to streaming tables, Express brokers continuously materialize Apache Kafka topics as Apache Iceberg tables on Amazon S3 Tables, so you can unify real-time data with your analytics without operating custom pipelines. Intelligent inline compaction keeps query performance predictable without sacrificing data freshness, and you can query or transform the data with the engine of your choice, including Apache Spark, Trino, or Apache Flink. Compared to self-managed deployments, this capability can reduce the cost of ingesting and delivering Kafka data into Amazon S3 Tables by up to 60% and reduce downstream query costs by up to 30%. 
To get started, create a new cluster with Express brokers through the AWS Management Console or the AWS CLI, then enable data delivery to streaming tables on your Express cluster in the Amazon MSK console or with the MSK APIs. To learn more, see the Amazon MSK Developer Guide.

## 핵심 요약

요약 미지원
