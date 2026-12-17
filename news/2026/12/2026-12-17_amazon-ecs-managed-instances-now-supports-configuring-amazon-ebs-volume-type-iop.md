---
title: "Amazon ECS Managed Instances now supports configuring Amazon EBS volume type, IOPS, and throughput"
date: "2026-12-17"
service: "ECS"
link: "https://aws.amazon.com/about-aws/whats-new/2026/12/ecs-managed-instance-ebs-configuration/"
tags: ["ECS", "2026", "GA", "new-region", "performance"]
nav_exclude: true
---

# Amazon ECS Managed Instances now supports configuring Amazon EBS volume type, IOPS, and throughput

**날짜:** 2026년 12월 17일
**서비스:** ECS
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/12/ecs-managed-instance-ebs-configuration/

## 내용

Amazon Elastic Container Service (Amazon ECS) Managed Instances now lets you configure the volume type, IOPS, and throughput of the Amazon Elastic Block Store (Amazon EBS) data volume attached to each instance. You can give I/O-intensive workloads, such as those that pull large container images or write heavily to bind mounts, the storage performance they need, and avoid paying for performance your workloads don't use. 
With configurable data volumes, you can tune storage for each capacity provider without changing the instance types you run. You choose an SSD volume type of gp2, gp3, io1, or io2. For gp3, io1, and io2, you can set provisioned IOPS, and for gp3, you can also set throughput. Amazon ECS then provisions every Managed Instance launched by that capacity provider with the data volume you defined. The data volume stores your container images, container writable layers, and bind mounts, and is separate from the root volume that Amazon ECS manages for platform components. Amazon ECS validates your configuration when you create or update the capacity provider, before any instance launches. Capacity providers that don't specify these configurations continue to use a gp3 volume as the default. 
To get started, use the AWS Management Console, AWS CLI, AWS SDKs, AWS CloudFormation, or AWS CDK to create or update an Amazon ECS Managed Instances capacity provider and set the volume type, IOPS, and throughput in its storage configuration. Standard Amazon EBS pricing applies to the volumes you configure. This capability is available in all AWS commercial and AWS GovCloud (US) Regions. To learn more, visit the Amazon ECS Managed Instances documentation.

## 핵심 요약

요약 미지원
