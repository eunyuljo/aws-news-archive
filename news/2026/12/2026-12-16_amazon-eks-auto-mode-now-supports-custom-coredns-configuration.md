---
title: "Amazon EKS Auto Mode now supports custom CoreDNS configuration"
date: "2026-12-16"
service: "EKS"
link: "https://aws.amazon.com/about-aws/whats-new/2026/12/eks-auto-mode-custom-coredns/"
tags: ["EKS", "2026", "GA", "new-region"]
nav_exclude: true
---

# Amazon EKS Auto Mode now supports custom CoreDNS configuration

**날짜:** 2026년 12월 16일
**서비스:** EKS
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/12/eks-auto-mode-custom-coredns/

## 내용

Amazon EKS Auto Mode now supports custom CoreDNS configuration, giving customers control over how cluster DNS resolves names for their applications. Customers can provide their own Corefile in a ConfigMap and reference it from a NodeClass, and EKS Auto Mode applies it to CoreDNS on every node that uses that NodeClass. With this launch, customers who need DNS settings beyond the default, such as forwarding a domain to an on-premises DNS server, can run those workloads on EKS Auto Mode.
Capabilities include conditional forwarding, custom response cache time to live (TTL), inline host entries, and the other CoreDNS plugins that EKS Auto Mode supports. Each node validates the Corefile before applying it, and later changes reach running nodes without replacing them. If a Corefile is rejected, the node keeps serving its current configuration, so DNS resolution isn't interrupted.
Nodes that don't reference a custom Corefile continue to use the default configuration. Custom CoreDNS configuration is included as part of EKS Auto Mode and is available in all AWS Regions where EKS Auto Mode is supported. To learn more, see Customize the CoreDNS Corefile on EKS Auto Mode nodes.

## 핵심 요약

요약 미지원
