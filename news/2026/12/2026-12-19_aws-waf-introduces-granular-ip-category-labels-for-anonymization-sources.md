---
title: "AWS WAF introduces granular IP category labels for anonymization sources"
date: "2026-12-19"
service: "WAF"
link: "https://aws.amazon.com/about-aws/whats-new/2026/12/aws-waf-ip-category-labels/"
tags: ["WAF", "2026", "new-region"]
nav_exclude: true
---

# AWS WAF introduces granular IP category labels for anonymization sources

**날짜:** 2026년 12월 19일
**서비스:** WAF
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/12/aws-waf-ip-category-labels/

## 내용

AWS WAF now automatically labels requests from anonymizing sources with granular IP categories, such as residential proxies, open proxies, VPNs, and Tor network nodes. When the provider of the anonymizing source can be identified, AWS WAF also labels the request with the provider name. Compared with the Anonymous IP list managed rule group, IP category labels are more granular and cover a broader set of IP addresses. You don't need to use the managed rule group to get them. 
You can use these labels in custom rules to tailor protections to your application. For example, you can rate limit residential proxy traffic on sign-in or checkout paths, challenge VPN traffic, or block anonymization network traffic from sensitive endpoints. The labels are available independently of the Anonymous IP managed rule group, and they don't change how requests are handled. 
IP category labels are available in all AWS Regions where AWS WAF is available, except the Middle East (Bahrain) Region. There is no additional charge for label generation. To get started, see IP category labels in AWS WAF.

## 핵심 요약

요약 미지원
