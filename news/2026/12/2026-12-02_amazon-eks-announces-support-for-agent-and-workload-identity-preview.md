---
title: "Amazon EKS announces support for agent and workload identity (Preview)"
date: "2026-12-02"
service: "EKS"
link: "https://aws.amazon.com/about-aws/whats-new/2026/12/eks-supports-iam-for-agents-preview/"
tags: ["EKS", "2026", "preview", "new-region", "security"]
nav_exclude: true
---

# Amazon EKS announces support for agent and workload identity (Preview)

**날짜:** 2026년 12월 02일
**서비스:** EKS
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/12/eks-supports-iam-for-agents-preview/

## 내용

Today, Amazon Elastic Kubernetes Service (Amazon EKS) announces support for agent and workload identity from AWS Identity and Access Management (IAM), in preview. An IAM role controls what a pod can access in AWS. Now Amazon EKS Pod Identity also gives each agent or workload its own verifiable identity. That identity stays with the workload regardless of which role it uses. So you can grant access to a specific workload and audit its activity against a single identity, both inside and outside AWS.
With agent and workload identity, you define identities in the context of your own business, using names you choose. Identities are compliant with the Secure Production Identity Framework for Everyone (SPIFFE) standard. AWS issues each identity only after Amazon EKS verifies the pod that requests it. Workloads receive short-lived credentials, including JSON Web Tokens (JWTs) and X.509 certificates, that renew automatically. Workloads use them for identity-based access control in AWS, mutual authentication with other workloads, and authentication to your APIs and third-party services without stored secrets.
To get started, set up agent and workload identity in IAM, then enable it in Amazon EKS Pod Identity through the Amazon EKS console, AWS CLI, Amazon EKS API, or AWS CloudFormation.
Agent and workload identity on Amazon EKS is available at no additional charge in all commercial AWS Regions except Middle East (Bahrain) and Middle East (UAE). To learn more, see the Amazon EKS User Guide and the IAM for agents documentation.

## 핵심 요약

요약 미지원
