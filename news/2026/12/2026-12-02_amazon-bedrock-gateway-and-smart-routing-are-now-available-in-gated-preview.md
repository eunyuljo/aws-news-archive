---
title: "Amazon Bedrock Gateway and smart routing are now available in gated preview"
date: "2026-12-02"
service: "S3"
link: "https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-bedrock-gateway-smart-routing-gated-preview/"
tags: ["S3", "2026", "GA", "preview", "price-reduction", "security", "ai-ml"]
nav_exclude: true
---

# Amazon Bedrock Gateway and smart routing are now available in gated preview

**날짜:** 2026년 12월 02일
**서비스:** S3
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-bedrock-gateway-smart-routing-gated-preview/

## 내용

Amazon Bedrock Gateway is a fully managed capability that helps organizations control model access, enforce spending limits, and monitor inference across Amazon Bedrock and supported external model providers. Smart routing in Amazon Bedrock sends each request to the best-fit model, so you pay for the intelligence each task needs. 
With Amazon Bedrock Gateway, you connect your identity provider, such as Okta or Microsoft Entra ID, or use AWS Identity and Access Management (IAM), and point your applications and coding tools at a gateway. The gateway routes each request to Amazon Bedrock models or to supported external providers using your own credentials. It ties each request to the person or application that sent it, controls which models each user and group can access, and enforces daily, weekly, or monthly dollar limits. Administrators can also define fallback models for when a model is unavailable. Each request is recorded in your Amazon S3 bucket with the caller, model, and cost. You can also use Amazon CloudWatch, OpenTelemetry, and AWS CloudTrail for observability. AWS manages the gateway's infrastructure, scaling, and availability. For Amazon Bedrock models, your prompts stay within AWS. 
Always using the most capable model is simple but expensive. With smart routing, complex tasks go to frontier models, and simpler ones to lower-cost models. There are no routing rules to build or maintain. Early results show smart routing delivers comparable quality at 40 to 50% lower inference cost than always using the most capable model in the family. Create a router with the models you choose, then run it in shadow mode on live traffic to see its choices and projected savings before you switch. 
Amazon Bedrock Gateway and smart routing are available in preview for select customers. For more details and to request enrollment for the preview, visit the Bedrock Gateway and the smart routing product pages.

## 핵심 요약

요약 미지원
