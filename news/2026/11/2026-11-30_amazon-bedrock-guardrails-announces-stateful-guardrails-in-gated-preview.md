---
title: "Amazon Bedrock Guardrails announces stateful guardrails in gated preview"
date: "2026-11-30"
service: "Bedrock"
link: "https://aws.amazon.com/about-aws/whats-new/2026/11/bedrock-guardrails-stateful-guardrails-preview/"
tags: ["Bedrock", "2026", "preview", "new-region", "security", "ai-ml"]
nav_exclude: true
---

# Amazon Bedrock Guardrails announces stateful guardrails in gated preview

**날짜:** 2026년 11월 30일
**서비스:** Bedrock
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/11/bedrock-guardrails-stateful-guardrails-preview/

## 내용

Amazon Bedrock Guardrails now offers stateful guardrails in gated preview for multi-turn chat assistants and AI agents. Stateful guardrails evaluate each request with the application’s system prompt and the relevant session history, not only the current message. Your application sends its system prompt and the earlier turns. Amazon Bedrock Guardrails selects the context that matters for each turn.&nbsp; The preview includes two checks on the InvokeGuardrailChecks API. Stateful Prompt attack helps reduce false positives on normal instructions that resemble attacks, such as a coding agent that is told to ignore generated files. It also helps detect attacks spread across turns or hidden in tool results. The security threat check reviews user prompts and agent tool calls. It flags connections to domains and IP addresses that AWS threat intelligence marks as malicious, commands that expose credentials or escalate privileges, and tool calls that break a security principle given the session so far.&nbsp; When your application calls the security threat check before a tool runs, it can stop the call, ask the user to confirm it or log it.&nbsp; The gated preview is available to allowlisted customers in US East (N. Virginia) and US West (Oregon) Regions. To request access, contact your AWS account team or request access here. 
&nbsp;

## 핵심 요약

요약 미지원
