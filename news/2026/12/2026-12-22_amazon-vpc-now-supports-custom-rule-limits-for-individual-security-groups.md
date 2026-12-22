---
title: "Amazon VPC now supports custom rule limits for individual security groups"
date: "2026-12-22"
service: "EC2"
link: "https://aws.amazon.com/about-aws/whats-new/2026/12/custom-rule-limits/"
tags: ["EC2", "2026", "GA", "security"]
nav_exclude: true
---

# Amazon VPC now supports custom rule limits for individual security groups

**날짜:** 2026년 12월 22일
**서비스:** EC2
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/12/custom-rule-limits/

## 내용

Amazon Virtual Private Cloud (Amazon VPC) now lets you configure the maximum number of inbound or outbound rules for each security group. This way, you can set up different rule limits on different security groups. 
A security group acts as a virtual firewall for your EC2 instances and other AWS resources inside your VPC to control incoming and outgoing traffic. Inbound rules control the incoming traffic to a resource, and outbound rules control the outgoing traffic from the resource. Until this launch, customers had to set up security group rule limit at the account level. The account level limit applied to every security group and counted against the quota for security group rules per network interface. Customers who needed a larger rule count for any of the security groups would set higher rule limit at account level. This meant fewer number of security groups per network interface. With this launch, you can size each security group for the rules it needs and attach up to 16 security groups to each network interface. You can set the limit when you create a security group or change it later using the AWS CLI or AWS SDKs. 
&nbsp;

## 핵심 요약

요약 미지원
