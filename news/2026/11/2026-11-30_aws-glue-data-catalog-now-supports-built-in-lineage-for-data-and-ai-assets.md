---
title: "AWS Glue Data Catalog now supports built-in lineage for data and AI assets"
date: "2026-11-30"
service: "RDS"
link: "https://aws.amazon.com/about-aws/whats-new/2026/11/aws-glue-data-catalog-lineage/"
tags: ["RDS", "2026", "new-region", "ai-ml"]
nav_exclude: true
---

# AWS Glue Data Catalog now supports built-in lineage for data and AI assets

**날짜:** 2026년 11월 30일
**서비스:** RDS
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/11/aws-glue-data-catalog-lineage/

## 내용

AWS Glue Data Catalog (GDC) now captures lineage for your data and AI assets automatically, helping you to see how data moves through your pipelines and understand how datasets and models depend on each other. With this capability, you can evaluate data dependencies to make changes without disrupting production applications, troubleshoot pipeline issues, and trace models back to their training data. 
Lineage is now built into the catalog and on by default for Amazon SageMaker AI and supported versions of Amazon EMR and AWS Glue. When a job runs, GDC records what the job read and produced, down to the column, as OpenLineage events in the catalog. The catalog combines these records into a dependency graph for your account, which you can explore in the AWS Glue console or retrieve through the GDC APIs. This means you can check what a change affects before making it and trace any result back to its source. You can also enable read-only catalog system tables for lineage to analyze pipeline history and trace data provenance using SQL with Iceberg-compatible analytics engines such as DuckDB and Amazon Athena. 
This capability is available in all AWS Regions where AWS Glue Data Catalog is available. To learn more, see the AWS Glue User Guide. To get started, use the AWS Management Console, AWS CLI, or AWS SDKs.&nbsp;

## 핵심 요약

요약 미지원
