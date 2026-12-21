---
title: "AWS IAM Identity Center now supports disabling and enabling users through the Identity Store API"
date: "2026-12-21"
service: "IAM"
link: "https://aws.amazon.com/about-aws/whats-new/2026/12/iam-identity-store-disable-enable-users/"
tags: ["IAM", "2026", "GA", "price-reduction", "new-region", "security"]
nav_exclude: true
---

# AWS IAM Identity Center now supports disabling and enabling users through the Identity Store API

**날짜:** 2026년 12월 21일
**서비스:** IAM
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/12/iam-identity-store-disable-enable-users/

## 내용

AWS IAM Identity Center helps you configure the single sign-on experience of your workforce to AWS accounts and applications. You can now disable and enable users in your Identity Center directory through the Identity Store UpdateUser API. Previously, you could disable or enable a user only in the IAM Identity Center console. With this launch, you can also manage user status programmatically through the AWS SDKs and AWS CLI.
Disabling a user prevents them from accessing the AWS access portal, so you can temporarily remove their access and restore it when needed. For example, you can automate offboarding workflows or suspend access during extended leave. To disable or enable a user, set the userStatus attribute to DISABLED or ENABLED in an UpdateUser request.
This capability is available in all AWS Regions where IAM Identity Center is available, at no additional cost. For further details on IAM Identity Center, check out the product detail page. To get started, see UpdateUser in the Identity Store API Reference and Disable user access in the AWS IAM Identity Center User Guide.

## 핵심 요약

요약 미지원
