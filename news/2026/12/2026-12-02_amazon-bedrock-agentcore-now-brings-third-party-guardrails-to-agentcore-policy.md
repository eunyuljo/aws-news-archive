---
title: "Amazon Bedrock AgentCore now brings third-party guardrails to AgentCore policy"
date: "2026-12-02"
service: "CloudWatch"
link: "https://aws.amazon.com/about-aws/whats-new/2026/12/agentcore-policy-3-p-guardrails/"
tags: ["CloudWatch", "2026", "new-region", "performance", "security", "ai-ml"]
nav_exclude: true
---

# Amazon Bedrock AgentCore now brings third-party guardrails to AgentCore policy

**날짜:** 2026년 12월 02일
**서비스:** CloudWatch
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/12/agentcore-policy-3-p-guardrails/

## 내용

Today, AWS announces third-party guardrails for Amazon Bedrock AgentCore, a new capability in AgentCore policy, in general availability. It lets organizations building AI agents apply security checks from providers they already use. AgentCore then makes consistent allow or deny decisions before selected agent actions proceed. Customers can use guardrails from Check Point Lakera Guard, Netskope AI Guardrails, Rubrik Agent Cloud, SentinelOne Prompt Security, and Zscaler AI Guard, with CrowdStrike coming soon. Security and application teams can protect prompts, model responses, and tool interactions without building a separate enforcement integration into every agent. 
Customers bring their existing provider license and credentials, add the provider in AgentCore, and choose individual detectors or an existing provider profile. The provider returns a detection result, and AgentCore policy applies the customer's policy to make the final decision. Enforcement happens outside the agent's code, so teams don't rebuild controls for every application and agents can't bypass them. Customers can combine partner results with Amazon Bedrock Guardrails and other AgentCore policy controls. Evaluation results, provider latency, errors and final decisions are available through AgentCore observability and Amazon CloudWatch. 
Third-party guardrails are available in all AWS Regions where AgentCore policy is supported, except for AWS GovCloud. To learn more and get started, visit the AgentCore policy documentation.

## 핵심 요약

요약 미지원
