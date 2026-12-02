---
title: "Amazon Bedrock AgentCore harness now supports Amazon Ergo"
date: "2026-12-02"
service: "Bedrock"
link: "https://aws.amazon.com/about-aws/whats-new/2026/12/agentcore-harness-amazon-ergo/"
tags: ["Bedrock", "2026", "price-reduction", "new-region", "ai-ml"]
nav_exclude: true
---

# Amazon Bedrock AgentCore harness now supports Amazon Ergo

**날짜:** 2026년 12월 02일
**서비스:** Bedrock
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/12/agentcore-harness-amazon-ergo/

## 내용

Today, the managed agent harness in AgentCore supports Ergo from Amazon, on Bedrock. Ergo is a fast, cost effective open weight reasoning model built for software engineering and agentic work. Developers can set amazon.ergo-1.0 as a harness default or switch to it for a single invocation, even mid-session, and the conversation keeps its context with no change to agent logic. 
The harness calls Ergo through the Amazon Bedrock Converse API, using a cross-Region inference profile. Set the model ID to the profile ID, us.amazon.ergo-1.0 for US Geo or global.amazon.ergo-1.0 for Global, in the Bedrock model configuration with the CreateHarness or InvokeHarness APIs, or with the AgentCore CLI or Console. 
With US Geo, run your harness in US East (N. Virginia) (us-east-1), US East (Ohio) (us-east-2) or US West (Oregon) (us-west-2). With Global, run your harness in any AWS Region that supports the global profile. To learn more, see Models and instructions and Supported AWS Regions in the Amazon Bedrock AgentCore Developer Guide

## 핵심 요약

요약 미지원
