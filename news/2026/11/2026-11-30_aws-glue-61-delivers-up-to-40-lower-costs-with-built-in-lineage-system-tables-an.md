---
title: "AWS Glue 6.1 delivers up to 40% lower costs with built-in lineage, system tables, and improved Iceberg materialized views"
date: "2026-11-30"
service: "S3"
link: "https://aws.amazon.com/about-aws/whats-new/2026/11/aws-glue-61-lower-costs-lineage-iceberg/"
tags: ["S3", "2026", "GA", "price-reduction", "new-region", "performance", "ai-ml"]
nav_exclude: true
---

# AWS Glue 6.1 delivers up to 40% lower costs with built-in lineage, system tables, and improved Iceberg materialized views

**날짜:** 2026년 11월 30일
**서비스:** S3
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/11/aws-glue-61-lower-costs-lineage-iceberg/

## 내용

AWS Glue 6.1 is now generally available. It runs your Spark pipelines faster and at lower cost, and adds built-in data lineage, usage tracking with system tables, and improves coverage of incremental refresh for Apache Iceberg materialized views. By default, jobs now run on Graviton-based workers with optimized auto-scaling. Compared with Glue 6.0 on its default x86 workers of the same size, existing pipelines finish up to 35% faster at up to 40% lower cost on Glue 6.1, with no changes to job logic. Glue 6.1 also upgrades the runtime to Apache Spark 4.1.3 and Python 3.14. 
Every Glue 6.1 job automatically sends OpenLineage-based lineage events to the AWS Glue Data Catalog for each table write. When a dashboard breaks, data engineers can trace the affected column back to its source, and they can see every downstream consumer before shipping a schema change. You can also publish lineage and job run metadata as read-only system tables in Apache Iceberg format on Amazon S3 Tables, and query them with Amazon Athena, Amazon Redshift, or any Iceberg-compatible engine. Platform administrators can use system tables to audit activity, monitor job health, and find the jobs that drive spend. Data engineers can now build each pipeline stage in SQL as an Iceberg materialized view. Glue 6.1 refreshes these views incrementally across projections, filters, inner joins, and aggregations such as SUM and COUNT, processing only the data that changed instead of recomputing the full result. For regulated teams, Glue 6.1 lets you register governance-approved user defined functions, custom catalogs, and credential providers, so approved code runs inside fine-grained access control jobs under AWS Lake Formation permissions. 
AWS Glue 6.1 is available in all AWS Commercial Regions, AWS GovCloud (US) Regions, and AWS China Regions. 
To get started, choose Glue 6.1 when you create a job in the AWS Glue console, Amazon SageMaker Unified Studio, the AWS CLI, API, or SDKs. To move existing jobs, use the generative AI upgrade agent for Apache Spark in AWS Glue. To learn more, see the AWS Glue documentation and AWS Glue pricing.

## 핵심 요약

요약 미지원
