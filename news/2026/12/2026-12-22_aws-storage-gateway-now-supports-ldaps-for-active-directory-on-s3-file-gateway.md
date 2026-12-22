---
title: "AWS Storage Gateway now supports LDAPS for Active Directory on S3 File Gateway"
date: "2026-12-22"
service: "S3"
link: "https://aws.amazon.com/about-aws/whats-new/2026/12/storage-gateway-ldaps-s3-file-gateway/"
tags: ["S3", "2026", "new-region", "security"]
nav_exclude: true
---

# AWS Storage Gateway now supports LDAPS for Active Directory on S3 File Gateway

**날짜:** 2026년 12월 22일
**서비스:** S3
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/12/storage-gateway-ldaps-s3-file-gateway/

## 내용

AWS Storage Gateway now supports LDAP over TLS (LDAPS) between Amazon S3 File Gateway and Microsoft Active Directory for SMB file shares. This encrypts directory traffic between your gateway and your domain controllers. 
Many organizations require LDAPS for all Active Directory connections as part of their security standards. S3 File Gateway trusts only domain controllers whose certificates are signed by a certificate authority (CA) you provide, and you can enforce LDAPS for all future domain joins. The gateway also sends a health notification 30 days before a CA certificate expires, so you can rotate certificates before connections are affected. 
To get started, provide your CA certificate bundle using the UpdateSMBLdapsSettings API. LDAPS requires domain controllers that serve LDAPS certificates and gateway software version 2.1.16 or later. LDAPS is available in all AWS Regions where S3 File Gateway is available. To learn more, see Using LDAPS in the Amazon S3 File Gateway User Guide, or visit the AWS Storage Gateway product page.

## 핵심 요약

요약 미지원
