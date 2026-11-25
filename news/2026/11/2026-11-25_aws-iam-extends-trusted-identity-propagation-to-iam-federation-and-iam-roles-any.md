---
title: "AWS IAM extends trusted identity propagation to IAM federation and IAM Roles Anywhere, and simplifies it in IAM Identity Center"
date: "2026-11-25"
service: "IAM"
link: "https://aws.amazon.com/about-aws/whats-new/2026/11/aws-iam/"
tags: ["IAM", "2026", "GA", "new-region", "security"]
nav_exclude: true
---

# AWS IAM extends trusted identity propagation to IAM federation and IAM Roles Anywhere, and simplifies it in IAM Identity Center

**날짜:** 2026년 11월 25일
**서비스:** IAM
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/11/aws-iam/

## 내용

Trusted identity propagation (TIP) carries the identity of a human user or workload with requests to supported AWS Services. Customers can use that identity in IAM policy conditions for access control and to identify the originating human user or workload in AWS CloudTrail. AWS is expanding TIP to AWS Identity and Access Management (IAM) federation and IAM Roles Anywhere, while simplifying the existing TIP experience in AWS IAM Identity Center. In addition, IAM outbound identity federation now enables customers to request an AWS-signed JSON Web Token (JWT) that includes identity information from TIP sessions, allowing external services to identify the human user or workload that originated the request. 
With TIP for IAM federation, customers can map the human or workload identity, along with optional runtime claims such as a risk score or a CI/CD workflow name, from the SAML assertion or OIDC token used for federation to the role session. IAM Roles Anywhere extends TIP to identities sourced from X.509 certificates. For IAM Identity Center, which supports workforce identities, the simplified experience adds the username, an identifier provided by your identity source, alongside the user ID that IAM Identity Center generates, and carries this information uniformly whether users access applications or AWS accounts. Across all supported paths, TIP preserves identity information as requests move between IAM roles and AWS services without requiring per-role trust policy updates.&nbsp; 
TIP for IAM federation, IAM Roles Anywhere, IAM outbound identity federation, and the simplified IAM Identity Center experience are available in all commercial AWS Regions, the AWS GovCloud (US) Regions, and the AWS European Sovereign Cloud (Germany) Region. To get started, see the Trusted Identity Propagation for IAM documentation, Trusted Identity Propagation in IAM Identity Center documentation, and the&nbsp;TIP launch blog. 
&nbsp;

## 핵심 요약

요약 미지원
