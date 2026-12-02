---
title: "AWS Agent Registry now includes fleet view for centralized agent governance"
date: "2026-12-02"
service: "EKS"
link: "https://aws.amazon.com/about-aws/whats-new/2026/12/aws-agent-registry-fleet-view-governance/"
tags: ["EKS", "2026", "GA", "preview", "price-reduction", "new-region", "security"]
nav_exclude: true
---

# AWS Agent Registry now includes fleet view for centralized agent governance

**날짜:** 2026년 12월 02일
**서비스:** EKS
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/12/aws-agent-registry-fleet-view-governance/

## 내용

AWS Agent Registry now includes new capabilities for fleet view, which gives platform administrators one view of every agent running across their AWS organization, with risk signals, one-click quarantine and discovery policies. Registry already finds agents automatically on AgentCore runtime, as well as AgentCore gateway. Fleet view adds agents on Amazon Quick, Amazon EKS and AWS DevOps Agent. To declare an EKS agent, teams add a reserved label to its deployment. Through an integration with AWS Continuum, Registry can also show shadow agents on Amazon EKS, which are workloads that act like agents but were never registered (preview). Each agent’s record also shows the workload identity it runs with, from AWS IAM Workload Identity (preview); Registry also shows each agent’s cost and usage across (preview).&nbsp; 
Administrators can also manage the whole agent fleet from the same view. They can add their organization’s own risk data to each agent’s record and use it in approval workflows to decide which agents move to production. They can quarantine a misbehaving AgentCore Runtime agent with one click or an API call, which ends its running sessions and blocks new ones until the agent is reinstated. Discovery policies let them control which teams can find which agents. 
Fleet view is generally available in all AWS Regions where AWS Agent Registry is available. To learn more, see the AWS Agent Registry documentation and AgentCore documentation. To learn about pricing, visit AgentCore pricing.

## 핵심 요약

요약 미지원
