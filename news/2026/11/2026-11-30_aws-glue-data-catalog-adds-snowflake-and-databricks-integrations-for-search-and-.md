---
title: "AWS Glue Data Catalog adds Snowflake and Databricks integrations for search and query"
date: "2026-11-30"
service: "Glue"
link: "https://aws.amazon.com/about-aws/whats-new/2026/11/aws-glue-data-catalog-third-party-catalog-integrations/"
tags: ["Glue", "2026", "new-region", "ai-ml"]
nav_exclude: true
---

# AWS Glue Data Catalog adds Snowflake and Databricks integrations for search and query

**날짜:** 2026년 11월 30일
**서비스:** Glue
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/11/aws-glue-data-catalog-third-party-catalog-integrations/

## 내용

AWS Glue Data Catalog (GDC) now integrates with Snowflake Horizon Catalog and Databricks Unity Catalog, making the datasets in these catalogs queryable using AWS analytics engines and bringing in any metadata that describes them. You can then annotate these datasets in GDC with additional business context that you define and search them by their meaning, giving your teams and AI agents one understanding of your data, whichever catalog you use. 
With a few clicks in the AWS Management Console, you can instantiate your Snowflake Horizon Catalog or Databricks Unity Catalog as a new catalog in GDC. Once you provide read credentials and establish the connection, GDC populates it with tables, machine learning models, semantic views, and other objects from the source catalog, along with metadata such as descriptions, tags, and owners. This catalog is automatically updated on a schedule you choose, reflecting any changes made to the datasets or their metadata in the source. The integration also ingests lineage events recorded at these sources, combining them with the lineage captured from AWS services into one dependency graph across catalogs. Additionally, information about these datasets, their metedata, and the context you annotate them with in GDC is available in read-only catalog system tables, which you can query with SQL using Iceberg-compatible engines. 
This capability is available in all AWS Regions where AWS Glue Data Catalog is available. To learn more, see the AWS Glue User Guide&nbsp;and AWS Glue pricing.&nbsp;To get started, use the AWS Management Console, AWS CLI, or AWS SDKs.

## 핵심 요약

요약 미지원
