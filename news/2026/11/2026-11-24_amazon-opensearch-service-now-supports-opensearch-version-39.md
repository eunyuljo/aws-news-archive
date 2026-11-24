---
title: "Amazon OpenSearch Service now supports OpenSearch version 3.9"
date: "2026-11-24"
service: "Bedrock"
link: "https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-opensearch-opensearch-3-9"
tags: ["Bedrock", "2026", "new-region", "performance", "ai-ml"]
nav_exclude: true
---

# Amazon OpenSearch Service now supports OpenSearch version 3.9

**날짜:** 2026년 11월 24일
**서비스:** Bedrock
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-opensearch-opensearch-3-9

## 내용

You can now run OpenSearch version 3.9 on Amazon OpenSearch Service. OpenSearch 3.9 helps you reduce vector memory and storage, evaluate search quality with more large language model (LLM) providers, build more responsive AI agents, and control access to shared resources. 
This release adds a new half-float vector type and a bf16 encoder, which store each vector dimension in 16 bits to reduce the memory and storage your vector indexes need. New 2-bit and 4-bit scalar quantization lets you choose the right balance of compression and recall for each workload. Base64-encoded vector ingestion makes request payloads smaller, which speeds up bulk loading. In addition, radial search now uses a redesigned graph traversal to improve both recall and throughput. In Search Relevance Workbench, LLM-as-a-Judge now works with Amazon Bedrock and other LLM providers through ML Commons connectors. You can also retry failed documents, edit ratings, and reuse earlier judgments to reduce repeated LLM calls. 
OpenSearch 3.9 also adds gRPC streaming for model predictions and agent execution. Responses come back token by token, so your agentic applications can show answers as they’re generated. Finally, the new resource sharing and access control framework allows you to share resources such as anomaly detectors and machine learning models with specific users and roles without granting broad access. 
OpenSearch 3.9 is available in all AWS Regions where Amazon OpenSearch Service is offered. To learn how to upgrade, see Upgrading Amazon OpenSearch Service domains in the Amazon OpenSearch Service Developer Guide.

## 핵심 요약

요약 미지원
