---
title: "Amazon OpenSearch Service supports intelligent ingestion of structured data from Amazon S3"
date: "2026-12-11"
service: "S3"
link: "https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-opensearch-intelligent-ingestion-domain-structured-data-s3"
tags: ["S3", "2026", "new-region"]
nav_exclude: true
---

# Amazon OpenSearch Service supports intelligent ingestion of structured data from Amazon S3

**날짜:** 2026년 12월 11일
**서비스:** S3
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-opensearch-intelligent-ingestion-domain-structured-data-s3

## 내용

Amazon OpenSearch Service managed domains now support intelligent ingestion for structured data in Amazon S3. Intelligent ingestion is a native capability that makes data searchable in your domain without building or running an ingestion pipeline. In the AWS Management Console, choose your domain, point to your S3 bucket, and start ingestion in one click, or start it with a single API call. 
Intelligent ingestion reads records from JSON, NDJSON, and JSON array objects in S3, and applies the transformations you select and indexes the results into your domain. You can also generate sparse vector embeddings during ingestion through automatic semantic enrichment, so the same records support semantic search alongside keyword queries and aggregations. Use an ingestion job to migrate or backfill existing data, or an ingestion stream to keep an index in sync as new logs, events, and records arrive in S3. Source buckets can be in the same AWS account as the domain or in a different one. Because intelligent ingestion is native to the domain, access is governed by the domain's fine-grained access control and customers don't need to manage network configurations. Processing scales with your workload within the compute capacity of your domain instances, and stop consuming processing when ingestion completes. 
Intelligent ingestion for managed domains is available in seven AWS Regions: US East (N. Virginia), US East (Ohio), US West (Oregon), Europe (Ireland), Europe (Frankfurt), Europe (Stockholm), and Asia Pacific (Tokyo). To get started, open your domain in the Amazon OpenSearch Service console and choose the Ingestion tab. To learn more, see Intelligent ingestion in the Amazon OpenSearch Service Developer Guide and the Amazon OpenSearch Service product page.

## 핵심 요약

요약 미지원
