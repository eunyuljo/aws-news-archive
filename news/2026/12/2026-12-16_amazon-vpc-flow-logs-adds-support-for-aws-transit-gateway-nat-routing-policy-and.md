---
title: "Amazon VPC Flow Logs adds support for AWS Transit Gateway NAT, routing policy, and firewall context"
date: "2026-12-16"
service: "S3"
link: "https://aws.amazon.com/about-aws/whats-new/2026/12/vpc-flow-logs-tgw-nat-routing-firewall/"
tags: ["S3", "2026", "new-region", "performance", "security"]
nav_exclude: true
---

# Amazon VPC Flow Logs adds support for AWS Transit Gateway NAT, routing policy, and firewall context

**날짜:** 2026년 12월 16일
**서비스:** S3
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/12/vpc-flow-logs-tgw-nat-routing-firewall/

## 내용

Amazon VPC Flow Logs now makes it easier to operate and troubleshoot AWS Transit Gateway networks. To give you visibility into Transit Gateway's newest capabilities: 1:1 NAT, policy-based routing, and context sharing with firewalls, VPC Flow Logs adds four new fields. Two show NAT-translated addresses. One counts packets dropped because no policy rule matched. One records the source context sent to your firewall. With these fields, you can troubleshoot connectivity issues faster. 
Until now, flow logs didn't show how these Transit Gateway capabilities affected your traffic. Tracing a connection through Transit Gateway and your firewall meant stitching together NAT rules, policy tables, and firewall logs, which could take hours and put business continuity at risk. With 1:1 NAT, you can now see the NAT addresses for each flow, next to the original addresses, so you can trace translated traffic back to its source. With policy-based routing, you can see how many packets were dropped because no policy rule matched, so you can find traffic your policies don't cover. With context sharing, you can see the encoded source context, such as subnet and security groups, so your firewall vendor or AWS Support can verify what the firewall received. This makes it faster to troubleshoot overlapping networks, routing policies, and firewall decisions. 
To get started, create a flow log for your transit gateway or attachment and add the new fields to the log format. Logs go to the same destinations as before: Amazon CloudWatch Logs, Amazon S3, or Amazon Data Firehose. The new fields are available at no additional charge in all AWS Commercial, AWS GovCloud (US), and China Regions. Standard VPC Flow Logs charges for delivery and storage still apply. For more information, visit Amazon VPC Flow Logs.

## 핵심 요약

요약 미지원
