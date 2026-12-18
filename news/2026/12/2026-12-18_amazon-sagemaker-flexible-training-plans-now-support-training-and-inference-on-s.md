---
title: "Amazon SageMaker Flexible Training Plans now support training and inference on same capacity"
date: "2026-12-18"
service: "SageMaker"
link: "https://aws.amazon.com/about-aws/whats-new/2026/12/sagemaker-training-plans-fungibility/"
tags: ["SageMaker", "2026", "new-region", "ai-ml"]
nav_exclude: true
---

# Amazon SageMaker Flexible Training Plans now support training and inference on same capacity

**날짜:** 2026년 12월 18일
**서비스:** SageMaker
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/12/sagemaker-training-plans-fungibility/

## 내용

Amazon SageMaker AI Flexible Training Plans can now be associated with more than one SageMaker AI resource type. You can run SageMaker training jobs, SageMaker HyperPod clusters, SageMaker Inference endpoints and SageMaker Studio apps, on the same plan's reserved capacity.
This means that one reservation can cover the full model development lifecycle. For example, you can train a model with training jobs, then evaluate and serve it on inference endpoints using the same capacity. You keep reserved capacity busy and avoid buying separate capacity for each stage.
You still choose a target resource type when you create a training plan. After the plan is created, you can add or remove eligible resource types at any time from the SageMaker AI console or the AWS CLI. To do this, pass the full list of resource types you want the plan to support.
This capability is available in all AWS Regions where SageMaker Flexible Training Plans are available. To learn more, see Using a training plan with more than one resource type in the Amazon SageMaker AI Developer Guide.

## 핵심 요약

요약 미지원
