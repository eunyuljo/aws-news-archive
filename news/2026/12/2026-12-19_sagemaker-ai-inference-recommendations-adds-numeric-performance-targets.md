---
title: "SageMaker AI Inference Recommendations adds numeric performance targets"
date: "2026-12-19"
service: "SageMaker"
link: "https://aws.amazon.com/about-aws/whats-new/2026/12/sagemaker-ai-performance-targets/"
tags: ["SageMaker", "2026", "GA", "price-reduction", "performance", "ai-ml"]
nav_exclude: true
---

# SageMaker AI Inference Recommendations adds numeric performance targets

**날짜:** 2026년 12월 19일
**서비스:** SageMaker
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/12/sagemaker-ai-performance-targets/

## 내용

Amazon SageMaker AI Generative AI Inference Recommendations now lets customers set numeric performance targets. Customers enter targets such as p90 end-to-end latency of 8,500 milliseconds or less, at least 20 requests per second, or at most $1.00 per million output tokens. SageMaker AI shows which benchmarked configurations meet the target and their costs. 
Teams deploying models to production have performance requirements, such as 90% of responses within 8.5 seconds. Previously, jobs optimized for cost, latency, or throughput without specific targets, so customers checked results manually 
With this launch, customers add one of these target to a recommendation job: time to first token, end-to-end latency, requests per second, or cost per million output tokens. For latency targets, customers choose p50 (median response) or p90 (90% of responses). SageMaker AI benchmarks the model on up to three instance types, selecting the instance count that runs customer concurrency within GPU budget. Each recommendation reports the measured value, a MET or NOT_MET result, and estimated cost. Recommendations meeting the target come first, ordered by increasing cost. If no configuration meets the target, the job lists options that miss by the least. 
Customers set PerformanceTarget in CreateAIRecommendationJob and describe the load as concurrency in the AI workload configuration. Each recommendation includes the serving image, instance type and count, and routing configuration needed to deploy to a SageMaker AI real-time endpoint. This capability is available in US East (N. Virginia), US West (Oregon), US East (Ohio), Europe (Ireland), Europe (Frankfurt), Asia Pacific (Singapore), and Asia Pacific (Tokyo). There is no additional charge for numeric targets. Standard compute costs apply for benchmark instances.&nbsp;To learn more, visit the blog post or the documentation.

## 핵심 요약

요약 미지원
