---
title: "Amazon EMR introduces system tables for observability, auditing, and usage analytics"
date: "2026-11-30"
service: "S3"
link: "https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-emr-system-tables/"
tags: ["S3", "2026", "GA", "new-region"]
nav_exclude: true
---

# Amazon EMR introduces system tables for observability, auditing, and usage analytics

**날짜:** 2026년 11월 30일
**서비스:** S3
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-emr-system-tables/

## 내용

Amazon EMR now offers system tables, which automatically capture usage data for your Apache Spark jobs and interactive sessions and make it available for observability, usage analysis, and audit use cases. When you enable system tables, usage data from Amazon EMR on EC2, Amazon EMR on EKS, and Amazon EMR Serverless is available within minutes and stored as service-managed, read-only Iceberg tables on Amazon S3 Tables. AWS manages the tables for you, including schema definition, partitioning, compaction, and snapshot maintenance, removing all operational burden. 
Amazon EMR provides usage data for each cluster, application, and virtual cluster through the EMR console, APIs, and logs. With this launch, usage data across all your EMR platforms is available in one place as Iceberg tables that you can search, filter, aggregate, and join directly without building or maintaining custom pipelines. Platform teams can query the job_runs and job_lifecycle tables to track job outcomes and state changes, identify failed or long-running jobs, and attribute vCPU and memory usage by application or principal using simple SQL statements, without custom ETL. Because the data is stored in the open Apache Iceberg format, you can query it through Amazon EMR, Amazon Athena, Amazon Redshift, DuckDB, or any other Iceberg-compatible engine. 
This feature is available for Spark workloads on Amazon EMR 8.2 or later in the following AWS Regions: US East (N. Virginia), US East (Ohio), and Asia Pacific (Tokyo). To get started, enable system tables from the Amazon EMR console or API. To learn more, visit the Amazon EMR documentation.

## 핵심 요약

요약 미지원
