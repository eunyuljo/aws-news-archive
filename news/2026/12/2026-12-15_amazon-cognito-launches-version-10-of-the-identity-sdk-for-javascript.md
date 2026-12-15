---
title: "Amazon Cognito launches version 10 of the Identity SDK for JavaScript"
date: "2026-12-15"
service: "RDS"
link: "https://aws.amazon.com/about-aws/whats-new/2026/12/cognito-js-sdk-v10/"
tags: ["RDS", "2026", "GA", "new-region", "ai-ml"]
nav_exclude: true
---

# Amazon Cognito launches version 10 of the Identity SDK for JavaScript

**날짜:** 2026년 12월 15일
**서비스:** RDS
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/12/cognito-js-sdk-v10/

## 내용

Amazon Cognito now provides version 10 of the Amazon Cognito Identity SDK for JavaScript. With it, you can add sign-up, sign-in, and session management to browser, server, and edge applications with a single library. Amazon Cognito helps you implement secure sign-in and access control for users, AI agents, and microservices. Previously, you had to choose between an older version of the SDK, which doesn't support recent Amazon Cognito features, the AWS SDK, which requires you to call each API operation and manage tokens yourself, or AWS Amplify, which requires the Amplify framework. 
Version 10 supports passkeys, choice-based authentication, email one-time passwords, multi-factor authentication with authenticator apps, and failover between multi-Region replicas. It also runs on servers with app clients that use a client secret, so a server-rendered web app can sign users in and keep their sessions in secure cookies. 
When you upgrade from version 6, your users stay signed in because the new SDK reads the sessions that version 6 stored. The new SDK has no dependency on the AWS SDK or Amplify, and its method names follow Amplify JavaScript v6, which makes it easier to move code written for Amplify. You can install the SDK from npm and use it with user pools in all AWS Regions where Amazon Cognito is available. To learn more, see Amazon Cognito Identity SDK for JavaScript on GitHub.

## 핵심 요약

요약 미지원
