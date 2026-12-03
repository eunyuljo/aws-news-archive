---
title: "Aurora PostgreSQL now supports integration with Amazon S3 Tables (Preview)"
date: "2026-12-03"
service: "S3"
link: "https://aws.amazon.com/about-aws/whats-new/2026/12/aurora-postgresql-s3-tables-preview/"
tags: ["S3", "2026", "GA", "preview", "new-region", "ai-ml"]
nav_exclude: true
---

# Aurora PostgreSQL now supports integration with Amazon S3 Tables (Preview)

**날짜:** 2026년 12월 03일
**서비스:** S3
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/12/aurora-postgresql-s3-tables-preview/

## 내용

Amazon Aurora PostgreSQL integration with Amazon S3 Tables is now available in preview. The integration is fully managed and continuously replicates operational data from Aurora PostgreSQL into S3 Tables as Apache Iceberg tables within minutes. You simply select an Aurora PostgreSQL cluster, a target S3 Tables bucket, and the tables to replicate, and Aurora handles the rest, with no pipelines to build or maintain. 
With this integration, you and your AI agents can analyze operational data within minutes of a change, alongside the rest of the data in your data lake. For example, you can run dashboards and reports on data that is minutes old. You define the replication scope at the database, schema, or table level, and apply column-level filters at the source to exclude sensitive data such as personally identifiable information (PII). After the initial sync, Aurora automatically replicates inserts, updates, deletes, and schema changes from your source tables to Amazon S3 Tables. You can then query the replicated tables with Amazon Athena, Amazon EMR, or other Iceberg-compatible engines.&nbsp; 
This integration is available in preview for Aurora PostgreSQL versions 16.4 and higher, 17.4 and higher, and 18.3 and higher, in all AWS commercial Regions where both services are available. 
You can configure an integration through the Amazon RDS console, AWS CLI, AWS SDK, or AWS CloudFormation on provisioned and Aurora Serverless clusters. To learn more, see the Aurora Integrations documentation.

## 핵심 요약

요약 미지원
