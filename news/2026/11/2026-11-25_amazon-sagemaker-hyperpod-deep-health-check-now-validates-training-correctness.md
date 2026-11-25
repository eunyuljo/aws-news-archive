---
title: "Amazon SageMaker HyperPod deep health check now validates training correctness"
date: "2026-11-25"
service: "EKS"
link: "https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-sagemaker-hyperpod-training-validation/"
tags: ["EKS", "2026", "new-region", "ai-ml"]
nav_exclude: true
---

# Amazon SageMaker HyperPod deep health check now validates training correctness

**날짜:** 2026년 11월 25일
**서비스:** EKS
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-sagemaker-hyperpod-training-validation/

## 내용

Amazon SageMaker HyperPod clusters orchestrated by Amazon EKS now support MultiNodeTrainingValidation, a deep health check that validates nodes train correctly before your jobs run. SageMaker HyperPod is purpose-built infrastructure for AI/ML model development, with built-in fault tolerance and automated cluster recovery. Previously, a GPU with a subtle fault could pass hardware stress and connectivity tests and still compute wrong results, and the first sign was often NaN or infinite loss in a production training run. 
Now, The new MultiNodeTraining Validation check trains a fixed Megatron-LM workload on each instance and then across instances over Elastic Fabric Adapter (EFA), and fails any instance whose training loss is NaN, infinite, or diverging, or whose training doesn't finish in time. For example, you can run the check before a multi-week pre-training run, and with automatic node recovery, HyperPod reboots or replaces any instance that fails, so a faulty GPU doesn't surface days later with numerical faults in your training. You can also configure HyperPod to run the check whenever it adds instances, so new and replaced instances are validated before any jobs are scheduled on them. 
MultiNodeTrainingValidation deep health check is available for HyperPod clusters orchestrated by Amazon EKS in all AWS Regions where SageMaker HyperPod is available. To learn more about MultiNodeTrainingValidation, see deep health checks in the user guide and the blog post.

## 핵심 요약

요약 미지원
