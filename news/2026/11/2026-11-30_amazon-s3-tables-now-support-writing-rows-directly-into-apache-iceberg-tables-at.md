---
title: "Amazon S3 Tables now support writing rows directly into Apache Iceberg tables at up to 80% lower cost"
date: "2026-11-30"
service: "S3"
link: "https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-s3-tables-direct-streaming-ingestion/"
tags: ["S3", "2026", "price-reduction"]
nav_exclude: true
---

# Amazon S3 Tables now support writing rows directly into Apache Iceberg tables at up to 80% lower cost

**날짜:** 2026년 11월 30일
**서비스:** S3
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-s3-tables-direct-streaming-ingestion/

## 내용

Amazon S3 Tables now support direct streaming ingestion, so you can write rows directly to Apache Iceberg tables with a single API call. With the new PutRows API, your applications, devices, and services can stream rows directly into Iceberg tables without running ingestion infrastructure. For workloads that require near real-time data freshness, PutRows can lower costs by up to 80% compared to building and managing your own streaming ingestion. Previously, streaming data into Iceberg required provisioning streaming compute for micro-batching, running compaction systems to rewrite small files, and building format conversion logic. Now, S3 Tables handle this for you. Rows become queryable in about a minute after PutRows accepts them, so you can analyze clickstream data, application logs, IoT events, and more in near real time. 
Using the PutRows API, you can send rows in JSON or Avro OCF format directly from your producers, and any number of producers can call PutRows on the same table at once. S3 Tables combine their rows and add them to your table, so producers don't need to coordinate with each other. S3 Tables validate every row against your table schema, write your rows into Parquet format, and compact files automatically. Data is queryable by any Iceberg-compatible engine, including Amazon Athena, Amazon Redshift, Apache Spark, and DuckDB. 
To see where PutRows is available, visit the S3 Tables PutRows documentation. You can get started using the AWS CLI, AWS SDKs, or the S3 Tables API. For pricing details, visit the Amazon S3 pricing page. To learn more, visit the Amazon S3 Tables overview page&nbsp;and documentation.

## 핵심 요약

요약 미지원
