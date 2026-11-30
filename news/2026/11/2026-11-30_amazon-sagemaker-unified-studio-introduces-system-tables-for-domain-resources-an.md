---
title: "Amazon SageMaker Unified Studio introduces system tables for domain resources and user profiles"
date: "2026-11-30"
service: "S3"
link: "https://aws.amazon.com/about-aws/whats-new/2026/11/sagemaker-unified-studio-system-tables/"
tags: ["S3", "2026", "new-region", "ai-ml"]
nav_exclude: true
---

# Amazon SageMaker Unified Studio introduces system tables for domain resources and user profiles

**날짜:** 2026년 11월 30일
**서비스:** S3
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/11/sagemaker-unified-studio-system-tables/

## 내용

Amazon SageMaker Unified Studio now offers system tables with daily snapshots of the projects, user profiles, and resources in each of your SageMaker Unified Studio domains, stored as Apache Iceberg tables in Amazon S3 Tables in your AWS account. Administrators use this history to see which domain units and projects are growing, which blueprints their environments use, and how notebooks, assets, and subscriptions change over time. AWS manages partitioning and compaction, and SageMaker Unified Studio keeps 365 days of history by default, which you can change. 
For each domain, SageMaker Unified Studio offers two system tables: one for domain resources and one for user profiles. Domain resources cover 13 categories, including project profiles, blueprints, environments, notebooks, assets, connections, and subscriptions. The admin portal includes pre-built interactive visualizations of project creation by domain unit, blueprint use, and growth in environments, notebooks, user profiles, assets, and subscriptions. You can also query the tables with Amazon Athena, Amazon Redshift, or any Iceberg-compatible engine, or use skills from the AWS Agent Toolkit with Kiro and other AI agents. 
Amazon SageMaker Unified Studio offers system tables in all AWS Regions where it is available. 
To get started, open Monitoring in the SageMaker Unified Studio Domain Management portal. To learn more, see Use Amazon SageMaker Unified Studio system tables in the Amazon SageMaker Unified Studio Administrator Guide.

## 핵심 요약

요약 미지원
