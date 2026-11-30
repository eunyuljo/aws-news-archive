---
title: "AWS announces the public preview of AWS IAM Credential Broker"
date: "2026-11-30"
service: "IAM"
link: "https://aws.amazon.com/about-aws/whats-new/2026/11/aws-iam-credential-broker-preview/"
tags: ["IAM", "2026", "preview", "price-reduction", "new-region", "security"]
nav_exclude: true
---

# AWS announces the public preview of AWS IAM Credential Broker

**날짜:** 2026년 11월 30일
**서비스:** IAM
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/11/aws-iam-credential-broker-preview/

## 내용

Today, AWS announces the public preview of AWS IAM Credential Broker. Your applications and agents can now reach systems such as Snowflake, Databricks, Salesforce, and services in Azure and GCP without your teams rebuilding OAuth and credential handling in every app. Credential Broker gets credentials through the identity provider you already use, such as Okta, Microsoft Entra ID, or Auth0. It works alongside IAM, so your workloads use one identity to access resources both in AWS and in external systems.
Credential Broker provides OAuth access tokens and API keys through one set of APIs and supports three OAuth flows: machine-to-machine access (client credentials), user-delegated access (authorization code), and on-behalf-of access (token exchange). You can start from provider templates that account for each vendor's OAuth requirements, or add any OAuth provider with a custom configuration. Credentials are securely stored in Credential Broker, and for OAuth your code receives only short-lived access tokens, so long-lived secrets stay out of code, configuration, and environment variables.
Access follows the policies you already set at your identity provider, with no extra trust setup in each external system. Users approve access once, and Credential Broker refreshes tokens in the background so agents can complete tasks without asking again. When an agent acts for a user, it uses only that user's access. External systems can then enforce and audit that user's permissions, just as IAM does for the same user's access to AWS resources.
AWS IAM Credential Broker is available in public preview in all commercial AWS Regions at no additional cost during the preview. To learn more, visit the AWS IAM Credential Broker documentation or get started in the IAM console.

## 핵심 요약

요약 미지원
