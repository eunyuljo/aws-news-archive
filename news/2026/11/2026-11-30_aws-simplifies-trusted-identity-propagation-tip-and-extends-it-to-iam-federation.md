---
title: "AWS simplifies trusted identity propagation (TIP) and extends it to IAM federation across analytics and storage"
date: "2026-11-30"
service: "S3"
link: "https://aws.amazon.com/about-aws/whats-new/2026/11/aws-simplifies-tip-iam-analytics-and-storage/"
tags: ["S3", "2026", "price-reduction", "new-region", "security"]
nav_exclude: true
---

# AWS simplifies trusted identity propagation (TIP) and extends it to IAM federation across analytics and storage

**날짜:** 2026년 11월 30일
**서비스:** S3
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/11/aws-simplifies-tip-iam-analytics-and-storage/

## 내용

Amazon SageMaker, AWS Lake Formation, AWS Glue, Amazon EMR, Amazon Redshift, Amazon Managed Workflows for Apache Airflow Serverless (MWAA Serverless), and Amazon S3 Access Grants now support trusted identity propagation for IAM federation, in addition to AWS IAM Identity Center. AWS is also simplifying how you set up trusted identity propagation with IAM Identity Center. If your workforce signs in through an identity provider such as Okta, Microsoft Entra ID, or Ping Identity using IAM federation, you can now grant data access to individual users and audit every request against the actual person, even when many users share the same IAM role. 
When users sign in through your identity provider, AWS attaches their identity to the IAM role session, along with attributes you choose, such as department. That identity can't be changed during the session, and it carries through role and service hops within your AWS account or organization. Glue, EMR, SageMaker, and MWAA Serverless deliver the user's identity downstream, so Lake Formation and S3 Access Grants authorize each request against that person's permissions. In Redshift, analysts sign in with their corporate identity, and administrators grant access, masking, and row filtering to each person or team, enforced across the warehouses in your account. Depending on the service, you can grant access to a user, a group, or an attribute, so new team members are covered without permission changes. AWS CloudTrail records the individual user behind each request, not just the role. Your existing IAM and IAM Identity Center permissions keep working unchanged. 
Trusted identity propagation is available at no additional cost. Regional availability varies by service. To get started with trusted identity propagation in each service, see SageMaker Unified Studio, Lake Formation, Glue, EMR on EC2, EMR on EKS, EMR Serverless, Redshift, MWAA Serverless, and Amazon S3 Access Grants.&nbsp;

## 핵심 요약

요약 미지원
