---
title: "Amazon ECS Service Connect now supports FIPS mode for service-to-service communication"
date: "2026-12-24"
service: "EC2"
link: "https://aws.amazon.com/about-aws/whats-new/2026/12/ecs-service-connect-fipsmode/"
tags: ["EC2", "2026", "new-region", "security"]
nav_exclude: true
---

# Amazon ECS Service Connect now supports FIPS mode for service-to-service communication

**날짜:** 2026년 12월 24일
**서비스:** EC2
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/12/ecs-service-connect-fipsmode/

## 내용

Amazon Elastic Container Service (Amazon ECS) Service Connect now supports Federal Information Processing Standard (FIPS) mode on AWS Fargate, Amazon EC2, and Amazon ECS Managed Instances. If you have FIPS requirements, such as workloads subject to the Federal Risk and Authorization Management Program (FedRAMP), you can now use Service Connect to connect your services and encrypt the traffic between them using only FIPS-approved cipher suites.  FIPS is a U.S. and Canadian government standard that specifies the security requirements for cryptographic modules that protect sensitive information. When your tasks use Service Connect TLS and run on FIPS-enabled compute, Amazon ECS automatically configures Service Connect to accept only FIPS-approved AES-GCM cipher suites. On Fargate, you turn on FIPS mode with the fargateFIPSMode account setting. On Managed Instances, you turn it on with the fipsEnabled setting when you create your capacity provider. On EC2, you turn on FIPS mode in the operating system of your container instances that use the latest Amazon ECS-optimized AMI. Tasks pick up FIPS mode when they start, so redeploy existing services after you turn it on. There are no new APIs, and you don't need to change your application code. If you don't use Service Connect TLS yet, turn it on for your services to encrypt the traffic between them.  Service Connect FIPS mode is available on EC2 in all AWS Regions where Service Connect is available, and on Fargate and Managed Instances in the AWS GovCloud (US) Regions. There is no additional charge for Service Connect FIPS mode. Standard pricing applies for AWS Private Certificate Authority, which Service Connect TLS uses. To learn more, see Service Connect TLS in the Amazon ECS Developer Guide and FIPS on AWS.

## 핵심 요약

요약 미지원
