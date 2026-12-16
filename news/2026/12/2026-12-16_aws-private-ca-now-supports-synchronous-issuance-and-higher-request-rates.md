---
title: "AWS Private CA now supports synchronous issuance and higher request rates"
date: "2026-12-16"
service: "General"
link: "https://aws.amazon.com/about-aws/whats-new/2026/12/private-ca-synchronous-issuance/"
tags: ["General", "2026", "new-region"]
nav_exclude: true
---

# AWS Private CA now supports synchronous issuance and higher request rates

**날짜:** 2026년 12월 16일
**서비스:** General
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/12/private-ca-synchronous-issuance/

## 내용

AWS Private Certificate Authority (AWS Private CA) now supports synchronous certificate issuance and higher request rates for issuing certificates. Applications, workloads, and devices can get certificates when they need them, including during demand spikes from employee sign-ins, workload scale-outs, and device rollouts. With synchronous issuance, IssueCertificate returns the issued certificate and its certificate chain in the same response, so you request and receive a certificate in one API call. To use it, set ReturnValues to CERTIFICATE in your IssueCertificate request.
Previously, IssueCertificate returned a certificate ARN, so you had to build polling and retry logic around GetCertificate. To stay within request rate quotas during demand spikes, teams also spread issuance over time or issued certificates ahead of demand. Synchronous issuance removes the need to poll GetCertificate. Default quotas don't change. With a quota increase, AWS Private CA now supports higher IssueCertificate request rates, so you can issue certificates during demand spikes.
If you don't set ReturnValues, IssueCertificate returns a certificate ARN, and existing integrations that call GetCertificate keep working without changes. Synchronous issuance and higher request rates are available at no additional charge. Standard AWS Private CA pricing applies to the certificates you issue.
These features are available in all AWS Regions where AWS Private CA is available. To learn more, see the AWS Private CA User Guide.

## 핵심 요약

요약 미지원
