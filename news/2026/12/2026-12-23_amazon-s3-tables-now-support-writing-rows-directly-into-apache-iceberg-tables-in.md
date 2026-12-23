---
title: "Amazon S3 Tables now support writing rows directly into Apache Iceberg tables in 9 additional AWS Regions"
date: "2026-12-23"
service: "S3"
link: "https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-s3-tables-direct-streaming-ingestion-additional-regions/"
tags: ["S3", "2026", "price-reduction", "new-region"]
nav_exclude: true
---

# Amazon S3 Tables now support writing rows directly into Apache Iceberg tables in 9 additional AWS Regions

**날짜:** 2026년 12월 23일
**서비스:** S3
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-s3-tables-direct-streaming-ingestion-additional-regions/

## 내용

You can now stream rows directly into Apache Iceberg tables in Amazon S3 Tables in 9 additional AWS Regions: US West (N. California), Canada (Central), Asia Pacific (Hong Kong, Hyderabad, Malaysia, Osaka, Thailand), and Europe (Milan, Spain). 
With direct streaming ingestion, your applications, devices, and services can write rows to Iceberg tables with a single API call, without running ingestion infrastructure. For workloads that require near real-time data freshness, the PutRows API can lower costs by up to 80% compared to building and managing your own streaming ingestion. You can send rows in JSON or Avro OCF format, and any number of producers can write to the same table at once. S3 Tables validate every row against your table schema, write your rows into Parquet format, and compact files automatically. Rows become queryable in about a minute by any Iceberg-compatible engine, including Amazon Athena, Amazon Redshift, Apache Spark, and DuckDB. 
To see where direct streaming ingestion is available, visit the S3 Tables documentation. You can get started using the AWS CLI, AWS SDKs, or the S3 Tables API. For pricing details, visit the S3 pricing page. To learn more, visit the S3 Tables overview page and documentation.

## 핵심 요약

요약 미지원
