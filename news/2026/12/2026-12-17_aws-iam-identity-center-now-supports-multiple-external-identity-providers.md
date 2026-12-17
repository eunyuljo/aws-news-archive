---
title: "AWS IAM Identity Center now supports multiple external identity providers"
date: "2026-12-17"
service: "IAM"
link: "https://aws.amazon.com/about-aws/whats-new/2026/12/iam-identity-center-multiple-idps/"
tags: ["IAM", "2026", "price-reduction", "new-region", "security"]
nav_exclude: true
---

# AWS IAM Identity Center now supports multiple external identity providers

**날짜:** 2026년 12월 17일
**서비스:** IAM
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/12/iam-identity-center-multiple-idps/

## 내용

AWS IAM Identity Center now lets you connect up to three external identity providers (IdPs) to a single IAM Identity Center instance. You can connect SAML 2.0 IdPs, such as Okta, Microsoft Entra ID, or Ping Identity, and each IdP provisions its own users and groups. Your users sign in with their existing credentials to access their assigned AWS accounts and applications. 
Previously, IAM Identity Center supported one external IdP per instance. Organizations with users in more than one IdP had to consolidate them into a single IdP, use a third-party IdP broker, or create a separate IAM Identity Center instance for each IdP. Each of these options added cost and management overhead. 
Now, you can connect the IdPs of your subsidiaries, business units, or acquired companies to one IAM Identity Center instance. You can manage access to AWS accounts and applications for users from all connected IdPs in one IAM Identity Center instance. You can also give external partners access to your AWS accounts and applications through their own IdP. You control sign-in for each connected IdP, and adding an IdP doesn't affect how users from your existing IdP sign in. 
This feature is available at no additional cost for IAM Identity Center instances that use an external IdP with SCIM provisioning as their identity source, in the 17 enabled-by-default commercial AWS Regions. For Regional availability, visit the AWS Capabilities by Region. To learn more, see Connect multiple external identity providers in the IAM Identity Center User Guide.

## 핵심 요약

요약 미지원
