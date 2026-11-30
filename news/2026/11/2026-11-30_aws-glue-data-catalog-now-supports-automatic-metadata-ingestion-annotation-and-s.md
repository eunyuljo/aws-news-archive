---
title: "AWS Glue Data Catalog now supports automatic metadata ingestion, annotation, and semantic search for your datasets"
date: "2026-11-30"
service: "S3"
link: "https://aws.amazon.com/about-aws/whats-new/2026/11/aws-glue-data-catalog-semantic-search/"
tags: ["S3", "2026", "GA", "new-region"]
nav_exclude: true
---

# AWS Glue Data Catalog now supports automatic metadata ingestion, annotation, and semantic search for your datasets

**날짜:** 2026년 11월 30일
**서비스:** S3
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/11/aws-glue-data-catalog-semantic-search/

## 내용

Today, AWS announces that AWS Glue Data Catalog (GDC) can now ingest metadata for the datasets in your AWS Account, and then annotate and search for those datasets based on business context that you define. This gives agents the context that they need to efficiently find the right data to answer questions, and to produce high-quality analysis. GDC ingests metadata for unstructured and tabular data in Amazon S3, operational databases, streaming data, models and feature groups, vector indexes, and more. Additionally, all metadata and annotations are stored in fully-managed Apache Iceberg tables, making them available to agents and analysts via simple SQL operations. 
With a single click in the AWS Management Console, GDC now ingests metadata from a range of AWS services. Once these assets are in the catalog, new context APIs let you add business context to them, including glossaries, custom metadata fields, reference links to resources such as agent skills and sample queries, and more. Additionally, a new search API searches across these assets and their business context, returning a ranked list of results based on meaning rather than keyword matches. This context is also stored in read-only catalog system tables, so engineering and analytics teams across an organization can explore, audit, inventory, and report on datasets with Iceberg-compatible analytics engines such as DuckDB and Amazon Athena. 
GDC ingests metadata from the following AWS services: storage and analytics services (Amazon S3, AWS Glue, Amazon Redshift), databases (Amazon RDS, Amazon Aurora, Amazon DynamoDB, Amazon DocumentDB, Amazon Keyspaces, Amazon Neptune, Amazon ElastiCache, Amazon Timestream for InfluxDB (limited regions)), streaming services (Amazon MSK, Amazon Kinesis Data Streams, Amazon Data Firehose), Amazon OpenSearch Service, and Amazon SageMaker AI. For the full list of the supported services, supported regions, and schema, see Supported services. 
These new capabilities are now generally available in 32 commercial AWS Regions. You are charged based on search, read, and write requests, and on storage of any metadata you author. To learn more, see the AWS Glue User Guide.&nbsp;To get started, use the AWS Management Console, AWS CLI, or AWS SDKs.

## 핵심 요약

요약 미지원
