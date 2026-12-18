---
title: "Apache Iceberg materialized views now build entire data lake pipelines in SQL and run queries up to 9x faster"
date: "2026-12-18"
service: "Glue"
link: "https://aws.amazon.com/about-aws/whats-new/2026/12/iceberg-materialized-views-for-data-pipelines/"
tags: ["Glue", "2026", "price-reduction", "new-region", "performance"]
nav_exclude: true
---

# Apache Iceberg materialized views now build entire data lake pipelines in SQL and run queries up to 9x faster

**날짜:** 2026년 12월 18일
**서비스:** Glue
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/12/iceberg-materialized-views-for-data-pipelines/

## 내용

AWS announces the ability to build an entire data lake pipeline in SQL with Apache Iceberg materialized views. A materialized view precomputes a query and stores the result as an Apache Iceberg table in the AWS Glue Data Catalog, so repeated, complex queries run faster. In AWS testing, a Glue Iceberg materialized view ran a representative analytics suite more than 9x faster than querying the underlying tables directly. Data teams that once stitched pipeline stages together with orchestration code and full table rebuilds can now define each stage, from raw to cleaned to served, as a governed materialized view that stays incrementally current. With Iceberg materialized views, you declare what each table in your pipeline should contain, and the service handles the dependencies, refresh and compute. Incremental refresh now covers projections, filters and inner joins, not only aggregations. Each stage refreshes by merging only the rows that changed, so the cost of keeping your pipeline current tracks the size of the change, not the size of your data. 
 You can also build materialized views on tables governed by AWS Lake Formation. The materialized view contains only the rows and columns its creator is allowed to read, and you can add access policies on the materialized view itself to control who reads it. To change a materialized view, restate its definition in place with CREATE OR REPLACE MATERIALIZED VIEW, without dropping it or interrupting readers. If you use Spark Declarative Pipelines, you can route its materialized views to Iceberg materialized views so they refresh incrementally with the same pipeline code. 
 Iceberg materialized views are available in AWS Glue 6.1 and Amazon EMR 8.2 in all regions where these versions are supported. To get started, see Using materialized views with AWS Glue&nbsp;and Using materialized views with Amazon EMR. 
&nbsp;

## 핵심 요약

요약 미지원
