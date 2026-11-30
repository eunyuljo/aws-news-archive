---
title: "AWS expands system tables to 20 AWS services and adds analytics visualizations"
date: "2026-11-30"
service: "S3"
link: "https://aws.amazon.com/about-aws/whats-new/2026/11/aws-expands-system-tables-20-services/"
tags: ["S3", "2026", "new-region", "ai-ml"]
nav_exclude: true
---

# AWS expands system tables to 20 AWS services and adds analytics visualizations

**날짜:** 2026년 11월 30일
**서비스:** S3
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/11/aws-expands-system-tables-20-services/

## 내용

AWS now publishes metadata from 20 AWS services as more than 100 system tables that you can query as open Apache Iceberg tables. The tables include data from storage, database, streaming, analytics, and machine learning services and stay up to date in Amazon S3 Tables in your account. Query them with Amazon Athena, Amazon Redshift, or any Iceberg-compatible engine, or with AWS Agent Toolkit skills in Kiro or any other agent that supports skills. 
The tables hold two kinds of data. Resource tables list your resources and their settings, such as database clusters, streams, buckets, and machine learning models. Operational tables record activity over time, such as queries, job runs, and requests to your buckets. Use them to find resources, review configuration, troubleshoot failed jobs, and track storage usage. Join tables across services, for example, to list AWS Glue tables that no Athena query has read in 90 days. 
For analytics observability, Amazon EMR and AWS Glue now offer job and session history, building on the query history in Redshift and Athena. New pre-built interactive visualizations in Amazon SageMaker Unified Studio show, for all four services, which queries got slower, which jobs failed and why, and who scans the most data. 
EMR system tables are available in US East (N. Virginia), US East (Ohio), and Asia Pacific (Tokyo). AWS Glue system tables are available in US East (Ohio). The visualizations are available in all Regions where SageMaker Unified Studio is available. Region availability for other system tables varies by service. 
To get started, see Working with system tables, which explains how to turn them on. For the analytics visualizations, open them from each service's console or the Monitoring tab in a SageMaker Unified Studio project. For details, see Monitoring in Amazon SageMaker Unified Studio.

## 핵심 요약

요약 미지원
