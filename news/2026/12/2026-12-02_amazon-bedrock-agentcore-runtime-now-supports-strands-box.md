---
title: "Amazon Bedrock AgentCore runtime now supports Strands Box"
date: "2026-12-02"
service: "RDS"
link: "https://aws.amazon.com/about-aws/whats-new/2026/12/agentcore-runtime-strands-box/"
tags: ["RDS", "2026", "new-region", "ai-ml"]
nav_exclude: true
---

# Amazon Bedrock AgentCore runtime now supports Strands Box

**날짜:** 2026년 12월 02일
**서비스:** RDS
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/12/agentcore-runtime-strands-box/

## 내용

Today, Amazon Bedrock AgentCore runtime announces support for Strands Box, the open source sandbox that confines AI agents and governs their actions with policies written in Dogwood, an open source policy language for agents. Until now, running Strands Box in the cloud meant packaging it yourself and setting up the AWS resources by hand. With the AgentCore CLI, you can create an agent project that runs in a Box from the start, test it locally under the same policy it will use in production, and deploy it to AgentCore&nbsp;runtime in a few commands. 
Agents get layered isolation. Each session runs in its own microVM, and inside it Strands Box checks every file path, command, HTTP request and MCP tool call against your policy, taking into account what the agent has already done. Allowed requests leave through AgentCore&nbsp;gateway, which adds tool credentials from AgentCore&nbsp;identity, so the agent never holds them. For production agents, you can also place the runtime in a VPC with no internet route. Box records every allow and deny decision in Amazon CloudWatch Logs. 
Strands Box on AgentCore runtime is available in the AWS Regions listed in Supported AWS Regions.&nbsp;To learn more, see the AgentCore Runtime documentation&nbsp;and the Strands Box quickstart. For pricing, visit AgentCore pricing.

## 핵심 요약

요약 미지원
