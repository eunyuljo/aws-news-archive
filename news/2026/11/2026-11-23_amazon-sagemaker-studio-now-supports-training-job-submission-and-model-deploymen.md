---
title: "Amazon SageMaker Studio now supports training job submission and model deployment for SageMaker HyperPod clusters"
date: "2026-11-23"
service: "S3"
link: "https://aws.amazon.com/about-aws/whats-new/2026/11/sagemaker-studio-hyperpod/"
tags: ["S3", "2026", "GA", "preview", "new-region", "ai-ml"]
nav_exclude: true
---

# Amazon SageMaker Studio now supports training job submission and model deployment for SageMaker HyperPod clusters

**날짜:** 2026년 11월 23일
**서비스:** S3
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/11/sagemaker-studio-hyperpod/

## 내용

Amazon SageMaker Studio now provides a native developer experience for Amazon SageMaker HyperPod, enabling data scientists to submit distributed training jobs, deploy models, and monitor workloads through a visual interface on HyperPod clusters orchestrated with Amazon Elastic Kubernetes Service (Amazon EKS). SageMaker HyperPod is a purpose-built infrastructure for distributed training and fine-tuning of foundation models at scale, designed to reduce infrastructure management overhead. Submitting training jobs and deploying custom models on HyperPod at scale requires familiarity with kubectl and authoring Kubernetes manifests, creating operational burden for data scientists who prefer to work in an interactive development environment. 
With this launch, data scientists can now submit distributed PyTorch and Ray training jobs and deploy models from Amazon SageMaker JumpStart, Amazon S3, or Amazon FSx, through single-page forms with a live YAML preview in SageMaker Studio. Compute configurations in the forms provide reusable resource presets that data scientists select when submitting training jobs or deploying models, eliminating manual compute entry. Metrics and logs are embedded directly in the detail pages, powered by HyperPod Observability and Amazon Managed Service for Prometheus, surfacing Kubernetes conditions and events, CloudWatch logs, and embedded metrics so data scientists can diagnose workloads without leaving their environment. For teams managing multiple workloads and using HyperPod task governance, Studio provides a unified queue view where users can see all pending tasks across training jobs and inference services, and adjust a task's priority class directly to optimize cluster utilization. 
These updates are available for HyperPod clusters orchestrated by Amazon EKS, in all AWS Regions where Amazon SageMaker HyperPod and Amazon SageMaker Studio are currently supported. 
To learn more, visit the Amazon SageMaker HyperPod in Studio documentation.

## 핵심 요약

요약 미지원
