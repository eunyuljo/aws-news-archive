---
title: "AWS Private CA now supports X.509 IAM condition keys"
date: "2026-11-23"
service: "IAM"
link: "https://aws.amazon.com/about-aws/whats-new/2026/11/aws-private-ca-x509-iam-keys/"
tags: ["IAM", "2026", "new-region", "security"]
nav_exclude: true
---

# AWS Private CA now supports X.509 IAM condition keys

**날짜:** 2026년 11월 23일
**서비스:** IAM
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/11/aws-private-ca-x509-iam-keys/

## 내용

AWS Private Certificate Authority (AWS Private CA) now supports IAM condition keys that describe the certificate being issued. You can write IAM policies that allow or deny a certificate request based on its subject, subject alternative names (SANs), public key, signature algorithm, validity period, key usage, extended key usage, and basic constraints. You can share one private CA across teams and accounts, and each team can issue only the certificates your policies allow. 
Previously, IAM policies could control who requests certificates from which CA, and with which certificate template, but not what the certificate contains. To keep each team to its own domain names, customers ran a separate CA for each team or built their own authorization layer in front of AWS Private CA. Now, AWS Private CA evaluates your policies against the certificate as it would be issued, before anything is signed, and denies requests that don't comply. For example, you can limit each account to DNS names in its own subdomain, cap certificate lifetimes, require specified key algorithms and key sizes across your organization, and reserve CA certificates for your PKI team. 
You can use the condition keys in identity-based policies, service control policies (SCPs), resource control policies (RCPs), VPC endpoint policies, and customer managed permissions in AWS Resource Access Manager (AWS RAM). Each key takes its value from the final certificate, whether the attribute comes from the certificate signing request (CSR), the certificate template, or API passthrough, so moving an attribute to a different input doesn't get it past a policy. 
X.509 IAM condition keys are available at no additional charge in all AWS Regions where AWS Private CA is available. AWS Private CA charges still apply. To get started, see X.509 certificate condition keys in the AWS Private CA User Guide.

## 핵심 요약

요약 미지원
