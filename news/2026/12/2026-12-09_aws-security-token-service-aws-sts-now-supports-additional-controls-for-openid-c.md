---
title: "AWS Security Token Service (AWS STS) now supports additional controls for OpenID Connect (OIDC) federation via the AssumeRoleWithWebIdentity API"
date: "2026-12-09"
service: "IAM"
link: "https://aws.amazon.com/about-aws/whats-new/2026/12/sts-oidc-federation-controls/"
tags: ["IAM", "2026", "new-region", "security"]
nav_exclude: true
---

# AWS Security Token Service (AWS STS) now supports additional controls for OpenID Connect (OIDC) federation via the AssumeRoleWithWebIdentity API

**날짜:** 2026년 12월 09일
**서비스:** IAM
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/12/sts-oidc-federation-controls/

## 내용

AWS Security Token Service (AWS STS) now supports additional controls for OpenID Connect (OIDC) federation via the AssumeRoleWithWebIdentity API. With these controls, your identity provider (IdP) can control which IAM roles a federated principal can assume, and set the name and maximum duration of the resulting role session. 
Your IdP applies these controls by including new AWS namespaced claims in the OIDC tokens it issues. AWS STS evaluates these claims during AssumeRoleWithWebIdentity API calls to ensure that the requested IAM role is authorized by your IdP and that the resulting role session uses the name and maximum duration your IdP specifies. These claims are optional, and existing integrations continue to work without changes. 
This capability is available in all AWS commercial Regions, the AWS GovCloud (US) Regions, the China Regions, and the AWS European Sovereign Cloud (Germany) Region. To learn more, see AssumeRoleWithWebIdentity API Reference and Available keys for AWS STS in the IAM User Guide.

## 핵심 요약

요약 미지원
