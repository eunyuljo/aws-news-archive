---
title: "AWS Continuum for penetration testing now includes post-quantum TLS checks"
date: "2026-12-24"
service: "APIGateway"
link: "https://aws.amazon.com/about-aws/whats-new/2026/12/continuum-pq-tls-checks/"
tags: ["APIGateway", "2026", "new-region", "security"]
nav_exclude: true
---

# AWS Continuum for penetration testing now includes post-quantum TLS checks

**날짜:** 2026년 12월 24일
**서비스:** APIGateway
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/12/continuum-pq-tls-checks/

## 내용

AWS Continuum for penetration testing now checks whether the HTTPS endpoints in your web application accept post-quantum key exchange over TLS 1.3. Post-quantum algorithms used for key exchange help protect data in transit from decryption attempts using quantum computers. The check runs as part of your on-demand penetration tests, so security teams can see which endpoints still need updates. 
If an&nbsp;endpoint Continuum scans doesn’t&nbsp;accept post-quantum key exchange, the Continuum for penetration test run adds one informational finding that lists those endpoints. The finding names the security policy to switch to for an Application Load Balancer or Network Load Balancer listener, or a Regional custom domain in Amazon API Gateway. The check covers key exchange only, not certificates, and you can see the finding by turning on "Show lower-confidence" and "Informational findings". 
In AWS Continuum for penetration testing, you can use this check in the following AWS Regions: US East (N. Virginia) and US West (Oregon). Penetration tests in AWS Security Agent include the same check in all 15 AWS Regions where AWS Security Agent is available. 
To get started, see AWS Continuum and Viewing penetration test findings in the AWS Continuum User Guide.

## 핵심 요약

요약 미지원
