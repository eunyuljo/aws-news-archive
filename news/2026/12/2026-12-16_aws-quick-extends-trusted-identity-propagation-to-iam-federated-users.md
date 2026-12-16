---
title: "AWS Quick extends trusted identity propagation to IAM-federated users"
date: "2026-12-16"
service: "RDS"
link: "https://aws.amazon.com/about-aws/whats-new/2026/12/aws-quick-extends-trusted-identity-propagation-iam-federated-users/"
tags: ["RDS", "2026", "new-region", "security", "ai-ml"]
nav_exclude: true
---

# AWS Quick extends trusted identity propagation to IAM-federated users

**날짜:** 2026년 12월 16일
**서비스:** RDS
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/12/aws-quick-extends-trusted-identity-propagation-iam-federated-users/

## 내용

AWS Quick now supports trusted identity propagation for IAM-federated users. When users query data through the Amazon Redshift and Amazon Athena connectors, or retrieve content from Amazon Bedrock managed knowledge bases, Quick passes each user's identity with the request, and AWS CloudTrail records which user made it. For data governed by AWS Lake Formation, permissions defined in Lake Formation, including table- and column-level access, are enforced for that user rather than relying only on a shared execution role. Customers can extend their existing data governance to analytics and AI experiences while retaining their IAM federation setup. This expands the existing support in Quick through IAM Identity Center to IAM-federated accounts. 
To get started, administrators configure trusted identity propagation on their IAM SAML provider, then turn it on in Quick for each data source or knowledge base that needs per-user access.&nbsp;For Athena and Redshift, administrators also grant Quick access to those services and assign users the required permissions in Lake Formation. For Athena, they configure a customer-managed engine version 3 workgroup for trusted identity propagation. For provisioned Redshift, they configure a Lake Formation external schema or catalog mount to use the user's session identity, and grant the required SQL permissions separately. This configuration covers same-account data access.  Trusted identity propagation for IAM-federated users is available for customers with AWS Quick Essential, Professional, and Enterprise plans using IAM and IdC, in all AWS Regions where AWS Quick is available. 
For steps to get started, see Trusted identity propagation in AWS Quick. To learn more about knowledge bases, see Bring your own Amazon Bedrock managed knowledge base.

## 핵심 요약

요약 미지원
