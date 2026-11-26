---
title: "Amazon SageMaker HyperPod now supports NCCL profiling for training jobs"
date: "2026-11-26"
service: "EKS"
link: "https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-sagemaker-hyperpod-nccl-profiler/"
tags: ["EKS", "2026", "new-region", "performance", "ai-ml"]
nav_exclude: true
---

# Amazon SageMaker HyperPod now supports NCCL profiling for training jobs

**날짜:** 2026년 11월 26일
**서비스:** EKS
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-sagemaker-hyperpod-nccl-profiler/

## 내용

Amazon SageMaker HyperPod now supports NVIDIA Collective Communications Library (NCCL) profiling with the HyperPod NCCL Profiler, giving you visibility into communication performance across the nodes and GPUs in a distributed training job. SageMaker HyperPod helps you scale generative AI model development across hundreds or thousands of AI accelerators. Previously, one throttled GPU or degraded link could slow the whole job without an error, and finding it meant stopping the job to run NCCL tests. 
Now, the HyperPod NCCL profiler loads as a plugin in your training job and sends per-rank bandwidth and timing to Amazon CloudWatch or Amazon Managed Service for Prometheus, with no changes to your training code. For example, if training throughput drops with no errors, the NCCL profiler dashboard on Amazon Managed Grafana flags the node whose GPUs fall behind their peers and shows whether they are throttled, so you find it without stopping the job. If cross-node bandwidth drops on every node at once, the dashboard shows that too, so you can tell a network problem from a faulty GPU. 
This profiler is available for clusters orchestrated by Amazon EKS or Slurm in all AWS Regions where SageMaker HyperPod is available. To learn more, see Observability for clusters orchestrated with Amazon EKS and Observability extension configuration for Slurm in the user guide.

## 핵심 요약

요약 미지원
