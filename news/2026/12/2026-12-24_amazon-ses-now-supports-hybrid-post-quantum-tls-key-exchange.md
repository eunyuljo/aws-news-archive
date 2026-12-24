---
title: "Amazon SES now supports hybrid post-quantum TLS key exchange"
date: "2026-12-24"
service: "Config"
link: "https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-ses-supports-post-quantum-tls/"
tags: ["Config", "2026", "new-region"]
nav_exclude: true
---

# Amazon SES now supports hybrid post-quantum TLS key exchange

**날짜:** 2026년 12월 24일
**서비스:** Config
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-ses-supports-post-quantum-tls/

## 내용

Amazon Simple Email Service (SES) now supports hybrid post-quantum key exchange using ML-KEM for TLS 1.3 connections to SES endpoints. This helps protect your email and API traffic against "harvest now, decrypt later" attacks, where encrypted traffic is recorded today and decrypted later, once sufficiently capable quantum computers become available. 
SES now negotiates hybrid post-quantum key exchange on its SES API endpoints, its SMTP interface for sending email, its email receiving endpoints, its feedback endpoints and Mail Manager ingress endpoints. Clients that support ML-KEM and have it enabled use it automatically, with no code or Amazon SES configuration changes required. Clients that don't offer ML-KEM keep connecting with classical key exchange. 
To use post-quantum key exchange, use an AWS SDK or SMTP client whose TLS library offers ML-KEM over TLS 1.3. Recent AWS SDKs and OpenSSL 3.5 and later do this by default. 
Post-quantum key exchange is available in all AWS commercial Regions and AWS GovCloud (US) Regions where SES is offered, including FIPS endpoints. To learn more, see the AWS Post-Quantum Cryptography readiness page.

## 핵심 요약

요약 미지원
