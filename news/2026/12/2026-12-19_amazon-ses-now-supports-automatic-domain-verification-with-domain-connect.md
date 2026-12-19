---
title: "Amazon SES now supports automatic domain verification with Domain Connect"
date: "2026-12-19"
service: "RDS"
link: "https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-ses-supports-domain-connect/"
tags: ["RDS", "2026", "new-region"]
nav_exclude: true
---

# Amazon SES now supports automatic domain verification with Domain Connect

**날짜:** 2026년 12월 19일
**서비스:** RDS
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-ses-supports-domain-connect/

## 내용

Amazon Simple Email Service (SES) now supports domain verification using Domain Connect, an open protocol being adopted by the top DNS providers that enables providers to apply DNS records on a customer’s behalf. 
Previously, verifying a sending domain required customers to manually create DKIM, custom MAIL FROM, DMARC, and other DNS records at their DNS provider and wait for them to propagate. With Domain Connect, you choose to verify your domain in the SES console, sign in to your DNS provider, and approve the records SES needs. The records are then added to your domain automatically. This can help reduce the manual steps and the chance of typos or misplaced records that may cause a domain verification to fail. 
To get started, open the Amazon SES console, create a new domain identity, and select the option to verify with your DNS provider. This capability is available in all AWS commercial and AWS GovCloud Regions where Amazon SES is available. 
To learn more, refer to the documentation in the Amazon SES Developer Guide.

## 핵심 요약

요약 미지원
