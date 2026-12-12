---
title: "AWS Network Load Balancer now supports QUIC Connection ID Encryption"
date: "2026-12-12"
service: "EKS"
link: "https://aws.amazon.com/about-aws/whats-new/2026/12/nlb-supports-quic-cid-encryption/"
tags: ["EKS", "2026", "new-region", "security"]
nav_exclude: true
---

# AWS Network Load Balancer now supports QUIC Connection ID Encryption

**날짜:** 2026년 12월 12일
**서비스:** EKS
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/12/nlb-supports-quic-cid-encryption/

## 내용

AWS Network Load Balancer (NLB) now supports QUIC Connection ID (CID) Encryption, which protects session privacy by encrypting the routing information carried in QUIC Connection IDs. This capability builds on NLB's QUIC passthrough support and prevents external observers from tracking connections or mapping your backend infrastructure. 
When you enable CID Encryption, NLB generates encryption keys, and stores them in an ELB-managed secret in AWS Secrets Manager. Your targets use these keys to encrypt the Connection ID following the IETF QUIC-LB specification, so only NLB can decode the routing information it needs to maintain session stickiness. Observers on the network see only opaque CID values. 
Keys rotate automatically every 7 days by default, and you can adjust the schedule in Secrets Manager or rotate on demand. Up to six keys can be active at once, and the oldest key is retired automatically at each rotation. Targets can retrieve keys through Secrets Manager APIs, the Secrets Manager Agent, the Amazon EKS Secrets Store CSI Driver, or Secrets Manager caching libraries.You enable CID Encryption when you create a target group. 
QUIC CID Encryption is available at no additional charge in all AWS commercial, AWS GovCloud (US) and China Regions where NLB supports QUIC. Standard Secrets Manager pricing applies. To learn more, see the NLB User Guide.

## 핵심 요약

요약 미지원
