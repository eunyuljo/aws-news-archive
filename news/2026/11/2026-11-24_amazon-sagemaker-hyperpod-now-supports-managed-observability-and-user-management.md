---
title: "Amazon SageMaker HyperPod now supports managed observability and user management extensions for Slurm clusters"
date: "2026-11-24"
service: "RDS"
link: "https://aws.amazon.com/about-aws/whats-new/2026/11/sagemaker-hyperpod-extensions/"
tags: ["RDS", "2026", "GA", "new-region", "ai-ml"]
nav_exclude: true
---

# Amazon SageMaker HyperPod now supports managed observability and user management extensions for Slurm clusters

**날짜:** 2026년 11월 24일
**서비스:** RDS
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/11/sagemaker-hyperpod-extensions/

## 내용

Amazon SageMaker HyperPod now supports managed cluster extensions for Slurm clusters. You can install, configure, update, and remove managed features through the SageMaker AI console or API. The first two extensions cover observability and user management. Earlier, every observability or user management change for HyperPod Slurm clusters meant editing lifecycle scripts and then replacing or rerunning nodes. Now, HyperPod manages these features for you, and you keep lifecycle scripts and custom AMIs for your organization's own software. 
For each extension, you declare a configuration. HyperPod validates it and applies it to every node, including nodes you add later. It then reports the extension's status and the health of each node. The observability extension collects node, GPU, Elastic Fabric Adapter (EFA), Slurm job, and Slurm cluster metrics. It sends them to Amazon CloudWatch or Amazon Managed Service for Prometheus, and you can add Amazon Managed Grafana dashboards. The user management extension creates users and groups with the same IDs on every node. It also controls who can sign in with SSH and use sudo on each node type, with local users, Active Directory, or both. 
Cluster extensions are available at no additional charge in all AWS Regions where Amazon SageMaker HyperPod is available. You pay only for the AWS resources you use. To learn more, see Cluster extensions in the Amazon SageMaker AI Developer Guide, read the launch blog, or visit the Amazon SageMaker HyperPod product page.

## 핵심 요약

요약 미지원
