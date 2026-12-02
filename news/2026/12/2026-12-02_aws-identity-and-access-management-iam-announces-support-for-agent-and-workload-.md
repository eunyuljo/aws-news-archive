---
title: "AWS Identity and Access Management (IAM) announces support for agent and workload identity (preview)"
date: "2026-12-02"
service: "EKS"
link: "https://aws.amazon.com/about-aws/whats-new/2026/12/aws-iam-agent-workload-identity/"
tags: ["EKS", "2026", "preview", "new-region", "security", "ai-ml"]
nav_exclude: true
---

# AWS Identity and Access Management (IAM) announces support for agent and workload identity (preview)

**날짜:** 2026년 12월 02일
**서비스:** EKS
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/12/aws-iam-agent-workload-identity/

## 내용

Today, AWS Identity and Access Management (IAM) announces support for verifiable AI agent and workload identities, now in preview. Each agent or workload (a non-human caller, such as an application, service, or automated workflow) gets its own identity that builds on your existing IAM roles. The role defines what it can do. The identity shows exactly which agent made each request. You can reference the identity in IAM policies and audit it in AWS CloudTrail.
With this, you can define identities in the context of your own business, using names you choose. Identities are Secure Production Identity Framework for Everyone (SPIFFE) compliant. AWS issues each identity only after the service running the workload proves what it is. Short-lived credentials, including JSON Web Tokens and X.509 certificates, renew automatically and work with AWS, your APIs, and third-party services. Set up once per account or organization and scale to millions of agents and workloads.
IAM for agents is a set of capabilities that help you identify, authenticate, and authorize AI agents. Alongside agent and workload identity, it includes AWS IAM Credential Broker (preview), which gets agents credentials for external services, and Enterprise-Managed Authorization for AWS Sign-In, which simplifies agent access to the AWS MCP Server.
Agent and workload identities work with Amazon Elastic Kubernetes Service (Amazon EKS), Amazon Bedrock AgentCore Runtime, and Amazon Bedrock AgentCore Gateway in all commercial AWS Regions.
Visit the IAM for agents page and the IAM User Guide to learn more.

## 핵심 요약

요약 미지원
