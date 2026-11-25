---
title: "Amazon SageMaker HyperPod now detects and recovers hung training jobs on Slurm clusters"
date: "2026-11-25"
service: "CloudWatch"
link: "https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-sagemaker-hyperpod-slurm-hung-jobs/"
tags: ["CloudWatch", "2026", "new-region", "ai-ml"]
nav_exclude: true
---

# Amazon SageMaker HyperPod now detects and recovers hung training jobs on Slurm clusters

**날짜:** 2026년 11월 25일
**서비스:** CloudWatch
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-sagemaker-hyperpod-slurm-hung-jobs/

## 내용

Amazon SageMaker HyperPod now supports hung job detection for Slurm-orchestrated clusters, which finds training jobs that have stopped making progress and returns them to the job queue. SageMaker HyperPod helps you provision resilient clusters for training and deploying AI/ML models. Previously, a job that hung on an NCCL timeout, a stalled data pipeline, or a deadlock kept its GPUs while Slurm reported it as running, until you noticed that the job is not making progress. 
Now, if a training run hangs, HyperPod detects it within minutes from the job's output and GPU activity, or from log patterns that you define, such as your training step message or an NCCL error, and writes an event to Amazon CloudWatch. You can also have HyperPod cancel the hung job and let Slurm requeue it, so the job can restart from its last checkpoint instead of holding its GPUs idle. You turn on detection per job with an environment variable that points to a rules file, and it works with any framework, including PyTorch, TensorFlow, and JAX, without changes to your code or containers. 
Hung job detection is available for HyperPod clusters orchestrated by Slurm in all AWS Regions where SageMaker HyperPod is available.To learn more, see hung job detection in the user guide and the blog post.

## 핵심 요약

요약 미지원
