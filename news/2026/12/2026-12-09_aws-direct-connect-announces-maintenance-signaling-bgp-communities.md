---
title: "AWS Direct Connect announces maintenance signaling BGP communities"
date: "2026-12-09"
service: "Config"
link: "https://aws.amazon.com/about-aws/whats-new/2026/12/direct-connect-maintenance-bgp/"
tags: ["Config", "2026"]
nav_exclude: true
---

# AWS Direct Connect announces maintenance signaling BGP communities

**날짜:** 2026년 12월 09일
**서비스:** Config
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/12/direct-connect-maintenance-bgp/

## 내용

AWS Direct Connect now signals planned maintenance events using BGP communities, giving customers an explicit trigger to fail over traffic before routes are withdrawn. Previously, Direct Connect prepended the AS path before maintenance, but this wasn't always sufficient to shift traffic — particularly when customers use AS path prepending at varying lengths in their own networks. The existing prepend continues, and Direct Connect now also attaches two BGP communities to routes from endpoints under maintenance: 7224:2200 and the RFC 8326 GRACEFUL_SHUTDOWN well-known community (65535:0). 
Customers can configure their routers to match these communities and reroute traffic according to their own routing policy while routes are still being advertised on the maintenance path. For example, an import policy can lower local preference or prepend the customer's own ASN when 7224:2200 is present. Routers that implement RFC 8326 can also act on the GRACEFUL_SHUTDOWN community natively. Once configured, the policy applies to all future maintenance events automatically — no per-event action required. 
This feature is available on private virtual interfaces and transit virtual interfaces across all AWS Direct Connect locations. 
To learn more, see the Direct Connect maintenance documentation.

## 핵심 요약

요약 미지원
