---
title: "AWS Systems Manager Cloud Extensions is now generally available"
date: "2026-11-30"
service: "Lambda"
link: "https://aws.amazon.com/about-aws/whats-new/2026/11/systems-manager-cloud-extensions-ga/"
tags: ["Lambda", "2026", "GA", "new-region", "ai-ml"]
nav_exclude: true
---

# AWS Systems Manager Cloud Extensions is now generally available

**날짜:** 2026년 11월 30일
**서비스:** Lambda
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/11/systems-manager-cloud-extensions-ga/

## 내용

AWS Systems Manager Cloud Extensions is now generally available, a capability of AWS Systems Manager that runs AWS-authored logic directly in your compute environments. Cloud Extensions are lightweight components that run alongside your applications on AWS Lambda functions and any OCI-compliant container workload. Your application sends its calls for an AWS service to a local extension, which answers many of them from a local cache in microseconds instead of making a network round trip. 
The AWS service team that owns each AWS service builds and maintains its extension, applying best practices for caching, handling request limits, and maintaining static stability when the network is congested or unavailable. Use cases include local caching for AWS Parameter Store and fleet-wide secrets management with no downtime. You manage all extensions through one runtime: group extensions into profiles, approve capabilities, and choose whether extensions update automatically or stay pinned to a specific version. 
You can set up Cloud Extensions in the Systems Manager console, with the AWS CLI, CloudFormation, Cloud Development Kit (CDK), or with an AI agent. There is no additional charge for Cloud Extensions; you pay only for the AWS services that your extensions call. 
Cloud Extensions is supported in all AWS commercial regions. To get started, see the AWS Systems Manager Cloud Extensions User Guide.

## 핵심 요약

요약 미지원
