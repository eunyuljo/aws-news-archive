---
title: "Amazon CloudFront VPC origins now support NLBs with TLS listeners"
date: "2026-12-11"
service: "CloudFront"
link: "https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-cloudfront-vpc-origins-nlb-tls/"
tags: ["CloudFront", "2026", "price-reduction", "new-region", "security"]
nav_exclude: true
---

# Amazon CloudFront VPC origins now support NLBs with TLS listeners

**날짜:** 2026년 12월 11일
**서비스:** CloudFront
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-cloudfront-vpc-origins-nlb-tls/

## 내용

Amazon CloudFront now supports Network Load Balancers (NLBs) with TLS listeners as Amazon Virtual Private Cloud (Amazon VPC) origins. You can keep TLS-terminating NLBs in private subnets and connect them to CloudFront without exposing them to the internet. This extends VPC origins to applications that terminate TLS at Layer 4, so your NLB handles certificate management and decryption instead of your backend targets. 
Previously, VPC origins supported only NLBs with TCP listeners. To terminate TLS at your NLB, you had to place it in a public subnet and restrict access with security groups, access control lists, and other controls that you had to maintain over time. Now you can place NLBs with TLS listeners in private subnets and make CloudFront the only entry point to your application. This reduces your attack surface and simplifies security management. 
To get started, add your NLB with a TLS listener as a VPC origin, the same way you add any NLB as a VPC origin. NLBs with TLS listeners as VPC origins are available in all AWS Commercial Regions where VPC origins is supported. There is no additional cost for using NLBs with TLS listeners as VPC origin. To learn more, visit CloudFront VPC origins.

## 핵심 요약

요약 미지원
