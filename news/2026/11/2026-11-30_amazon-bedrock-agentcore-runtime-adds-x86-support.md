---
title: "Amazon Bedrock AgentCore Runtime adds x86 support"
date: "2026-11-30"
service: "S3"
link: "https://aws.amazon.com/about-aws/whats-new/2026/11/agentcore-runtime-x86-support/"
tags: ["S3", "2026", "new-region", "security"]
nav_exclude: true
---

# Amazon Bedrock AgentCore Runtime adds x86 support

**날짜:** 2026년 11월 30일
**서비스:** S3
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/11/agentcore-runtime-x86-support/

## 내용

Today, Amazon Bedrock AgentCore Runtime v2 supports agents built for x86 (x86_64). Until now, agents on Runtime had to run on ARM64, so teams whose agents depend on x86-native code (such as compiled libraries, vendor binaries, or tools with no ARM64 build) had to cross-compile and re-validate their images before deploying. Those agents now run unchanged, with the same hardware-isolated microVM sessions and consistent cold-start times as other Runtime v2 agents. 
Runtime v2 also gives agents more room to run. A build warmup hook lets agents load what every session needs ahead of time, so sessions start warm. Agents can use up to 8 vCPUs and 32 GB of memory per session, and container images of up to 10 GB. For storage you own, agents can mount an Amazon S3 bucket with Mountpoint for Amazon S3 or mount Amazon S3 Files file systems without VPC configuration, so they can work directly with your data in Amazon S3 as files. S3 Files access from outside your VPC is off by default and limited to the IAM roles and users you grant permission to. Agents must be in the same AWS Region as the file system. 
Developers can choose x86 when they create or update an agent with the CreateAgentRuntime and UpdateAgentRuntime APIs, the AgentCore CLI, or the AWS Management Console. Support for x86 is available on AgentCore Runtime v2 in the supported AWS Regions. To learn more, see the AgentCore Runtime documentation. For pricing, visit AgentCore pricing.

## 핵심 요약

요약 미지원
