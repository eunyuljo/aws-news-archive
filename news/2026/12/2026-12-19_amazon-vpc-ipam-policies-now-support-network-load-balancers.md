---
title: "Amazon VPC IPAM policies now support Network Load Balancers"
date: "2026-12-19"
service: "VPC"
link: "https://aws.amazon.com/about-aws/whats-new/2026/12/vpc-ipam-policies-support-nlb/"
tags: ["VPC", "2026", "new-region", "security"]
nav_exclude: true
---

# Amazon VPC IPAM policies now support Network Load Balancers

**날짜:** 2026년 12월 19일
**서비스:** VPC
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/12/vpc-ipam-policies-support-nlb/

## 내용

Amazon Virtual Private Cloud (VPC) IP Address Manager (IPAM) policies now let you control which public IPv4 addresses your internet-facing Network Load Balancers (NLBs) use. You can now centrally configure and enforce IP allocation strategies for NLBs across AWS accounts and AWS Regions, improving operational posture and simplifying network and security management.
Using IPAM policies, network administrators can centrally define public IP allocation rules for AWS resources that use public IPv4 addresses, such as load balancers, databases, NAT gateways, and Elastic IP addresses. Before this feature, keeping internet-facing NLBs on approved addresses meant each application team had to allocate and map an Elastic IP address for every subnet. Now, you can add IP-based filters for NLB traffic in your networking and security constructs like access control lists, route tables, security groups, and firewalls, with confidence that NLB public IPv4 addresses come from specific IPAM pools, such as Bring Your Own IP (BYOIP) addresses or Amazon-provided contiguous IPv4 blocks. If a pool runs out of addresses, NLBs fall back to Amazon-provided addresses.
The feature is available within Amazon VPC IPAM in all commercial AWS Regions and the AWS GovCloud (US) Regions, in both the Free Tier and the Advanced Tier. To get started, see the IPAM policies documentation page. To learn more about IPAM, see the IPAM documentation. For pricing details, see the IPAM tab on the Amazon VPC Pricing page.

## 핵심 요약

요약 미지원
