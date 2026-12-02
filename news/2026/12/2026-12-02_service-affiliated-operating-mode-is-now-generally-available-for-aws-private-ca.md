---
title: "Service-affiliated operating mode is now generally available for AWS Private CA"
date: "2026-12-02"
service: "IAM"
link: "https://aws.amazon.com/about-aws/whats-new/2026/12/private-ca-service-affiliated-mode/"
tags: ["IAM", "2026", "GA", "preview", "new-region", "security"]
nav_exclude: true
---

# Service-affiliated operating mode is now generally available for AWS Private CA

**날짜:** 2026년 12월 02일
**서비스:** IAM
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/12/private-ca-service-affiliated-mode/

## 내용

AWS Private Certificate Authority (AWS Private CA) announces the general availability of a service-affiliated operating mode for certificate authorities (CAs). A service-affiliated CA is a private CA in your account that only a single AWS service can request certificates from, and only for the resources that the CA is associated with. At launch, you can use a service-affiliated CA with AWS IAM for agents, now in preview, to issue short-lived X.509 credentials to your workloads from a CA that you own. 
Previously, to let an AWS service issue certificates from a CA you own, you granted the service broad permission to issue from that CA, often limited only by certificate template, and it was up to you to configure the CA correctly. Now, a service-affiliated CA is secure by construction rather than by configuration: AWS Private CA sets and enforces the right controls for the affiliated service, so the CA issues only the certificate types that service's use case requires. For example, a CA affiliated with AWS IAM for agents and workloads can't issue code-signing or document-signing certificates. AWS Private CA also validates the CA against the service's requirements when you create it, and prevents the CA from being deleted while it's associated with a resource, which helps avoid accidental outages. 
You keep ownership of the CA and visibility into every certificate the service issues on your behalf, recorded in AWS CloudTrail. You can run the CA as a root CA or as a subordinate CA under your existing root of trust.&nbsp; 
You can use service-affiliated CAs with AWS IAM for agents in all commercial Regions where AWS Private CA is available. To learn more, see the AWS Private CA User Guide and AWS Private CA pricing.

## 핵심 요약

요약 미지원
