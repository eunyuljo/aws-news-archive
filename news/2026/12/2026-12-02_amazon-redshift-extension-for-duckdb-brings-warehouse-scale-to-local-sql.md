---
title: "Amazon Redshift extension for DuckDB brings warehouse scale to local SQL"
date: "2026-12-02"
service: "S3"
link: "https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-redshift-duckdb-extension/"
tags: ["S3", "2026", "new-region"]
nav_exclude: true
---

# Amazon Redshift extension for DuckDB brings warehouse scale to local SQL

**날짜:** 2026년 12월 02일
**서비스:** S3
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-redshift-duckdb-extension/

## 내용

Amazon Redshift now offers the Redshift extension for DuckDB, an open source extension that lets you run Amazon Redshift SQL from a local DuckDB session. Query results come back as DuckDB relations, so you can join them with local Parquet and CSV files in the same statement. The extension works with Amazon Redshift provisioned clusters and Amazon Redshift Serverless. 
AI agents, applications, and analysts that use DuckDB can now run a query on Amazon Redshift when it outgrows a single machine, without moving data or leaving the DuckDB session. Amazon Redshift queries data where it already lives, including Redshift Managed Storage, Amazon S3 Tables, and Amazon S3 data in open formats such as Apache Iceberg. &nbsp;If you export data from Amazon Redshift to Amazon S3 today to read it in DuckDB, you can now query those tables directly and work with the latest data. In addition, Redshift Serverless now offers a new experience with express configuration that lets you run SQL within seconds with no compute or networking setup, so you don't need to create a data warehouse first. 
The extension is available under the Apache License 2.0 for DuckDB v2.0.1 on macOS (Apple silicon and Intel), Linux (x86_64 and ARM), and Windows (x86_64), and works with Amazon Redshift in all AWS commercial Regions where Amazon Redshift is available. To get started, register the&nbsp;aws.amazon.com extension repository in DuckDB and run LOAD redshift FROM aws.amazon.com. To learn more, visit our documentation or the GitHub repository.

## 핵심 요약

요약 미지원
