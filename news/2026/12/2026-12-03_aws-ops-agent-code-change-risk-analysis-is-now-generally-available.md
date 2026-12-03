---
title: "AWS Ops Agent code change risk analysis is now generally available"
date: "2026-12-03"
service: "IAM"
link: "https://aws.amazon.com/about-aws/whats-new/2026/12/ops-agent-code-change-analysis/"
tags: ["IAM", "2026", "GA", "preview", "price-reduction", "new-region", "performance", "security"]
nav_exclude: true
---

# AWS Ops Agent code change risk analysis is now generally available

**날짜:** 2026년 12월 03일
**서비스:** IAM
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/12/ops-agent-code-change-analysis/

## 내용

AWS Ops Agent (formerly DevOps Agent) code change risk analysis is now generally available. It reviews code changes for production risks before they are deployed, using the code dependencies and application topology that AWS Ops Agent learns from your connected repositories and environments. You can request an analysis through custom agents, chat, or webhooks, or turn on automatic pull request analysis for your developers' code repositories. 
Code change risk analysis uses production intelligence to check whether a code change will break your observability metrics and alarms. It also checks whether AWS Identity and Access Management (IAM) or resource policies in your production environments will stop the code change from working as expected, and whether data flows will fail in a target production environment. 
You can now set review depth for each branch in a repository. Static code analysis delivers faster, more cost-efficient reviews. Verification testing provides deeper validation, confirming findings for more accurate results. For example, reviews requested by a coding agent can run static analysis, while merges to the main branch run verification testing. You configure branch settings in the .aws-code-review.yaml file, and you can choose review depth in chat or through MCP. Verification testing environments support customer managed keys in AWS Key Management Service (AWS KMS). 
For preview customers, release readiness review is now code change risk analysis. Release testing will no longer be available as of December 2, 2026. 
Code change risk analysis is available in all commercial AWS Regions where AWS Ops Agent is available. It is available at no additional cost through February 2, 2027.&nbsp;After that, static analysis and verification testing will be billed as separate line items at different rates. To learn more, visit the pricing page and the User Guide. To get started, connect your code repositories in your Agent Space. 
&nbsp;

## 핵심 요약

요약 미지원
