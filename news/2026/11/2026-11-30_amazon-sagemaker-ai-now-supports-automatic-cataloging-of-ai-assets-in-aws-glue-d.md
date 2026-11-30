---
title: "Amazon SageMaker AI now supports automatic cataloging of AI assets in AWS Glue Data Catalog"
date: "2026-11-30"
service: "S3"
link: "https://aws.amazon.com/about-aws/whats-new/2026/11/sagemaker-ai-asset-cataloging/"
tags: ["S3", "2026", "new-region", "ai-ml"]
nav_exclude: true
---

# Amazon SageMaker AI now supports automatic cataloging of AI assets in AWS Glue Data Catalog

**날짜:** 2026년 11월 30일
**서비스:** S3
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/11/sagemaker-ai-asset-cataloging/

## 내용

You can now discover, reuse, and trace your Amazon SageMaker AI models, feature groups, evaluators, and datasets alongside your data assets in AWS Glue Data Catalog. SageMaker AI automatically catalogs AI assets with lineage from source data through model training and deployment, so you and your AI agents can trace any model to its source data in minutes. You have full visibility into how every model is built, accelerating model customization and deployment workloads for machine learning (ML) and generative AI tasks. 
Administrators turn on cataloging once in the AWS Glue console, and SageMaker AI automatically registers existing and new models, feature groups, evaluators, and datasets with their metadata. AWS Glue Data Catalog builds end-to-end lineage by combining OpenLineage events from SageMaker AI training, fine-tuning, and model deployment with lineage from AWS Glue and Amazon EMR down to the column level. The catalog experience is available directly in Amazon SageMaker AI Studio, where data stewards annotate assets with shared business context, such as glossary terms and custom metadata forms. AI developers search the catalog for AI and data assets across teams by name or metadata, review lineage to see how each asset was built, and customize models with cataloged datasets and evaluators. AI developers and ML engineers can register customized models as new versions that other teams can discover and reuse. Platform and audit teams query assets and lineage in S3 tables with SQL, using Amazon Athena or any Apache Iceberg-compatible engine, to build audit reports. 
This capability is available in all AWS Regions where Amazon SageMaker AI Studio is available, excluding the China and AWS GovCloud (US) Regions. 
To get started, visit AWS Glue Data Catalog documentation and Amazon SageMaker AI documentation.

## 핵심 요약

요약 미지원
