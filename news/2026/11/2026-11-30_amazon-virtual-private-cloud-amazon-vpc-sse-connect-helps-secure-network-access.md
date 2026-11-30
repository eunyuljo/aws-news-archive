---
title: "Amazon Virtual Private Cloud (Amazon VPC) SSE connect helps secure network access"
date: "2026-11-30"
service: "VPC"
link: "https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-vpc-sse-connect-ga/"
tags: ["VPC", "2026", "GA", "preview", "new-region", "security"]
nav_exclude: true
---

# Amazon Virtual Private Cloud (Amazon VPC) SSE connect helps secure network access

**날짜:** 2026년 11월 30일
**서비스:** VPC
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-vpc-sse-connect-ga/

## 내용

Today, AWS announces Amazon VPC SSE connect, a new capability that simplifies secure access to applications on your AWS network, starting with networks built on AWS Transit Gateway and AWS Cloud WAN. In a few clicks, SSE connect provides built-in network access and security with services from your preferred Security Service Edge (SSE) provider. Transit Gateway and Cloud WAN already help you create a network fabric that connects your sites, offices, AWS environments, on-premises data centers, and other clouds. With access management built into that fabric, you no longer need to redesign your network or manage additional infrastructure. 
SSE services give your workforce secure access to private, public, and SaaS applications. They inspect traffic for threats to protect users, devices, and your network, and scan outgoing traffic to prevent sensitive data loss. Until now, connecting SSE services to your AWS environment required redesigning your network and managing additional components, which added to the complexity of your network operations. You had to send user traffic to the SSE provider’s cloud first, and then route authorized traffic from there back into your AWS environment. You also had to deploy additional appliances, commonly called connectors, to receive that traffic in your AWS environment, which becomes cumbersome across hundreds or thousands of VPCs. Now, with SSE connect, services from your preferred SSE provider are built into your AWS network instead of running as a separate cloud. You no longer send traffic to a separate cloud and route it back to AWS. With SSE built into your Transit Gateway or Cloud WAN network, you also no longer need to manage multiple connector appliances for each VPC. 
With a network already unified by Transit Gateway or Cloud WAN, SSE connect gives you a single way to manage access wherever your applications run. AWS Site-to-Site VPN, AWS Direct Connect, AWS Interconnect – multicloud, and AWS Interconnect – last mile extend your Transit Gateway or Cloud WAN network fabric to on-premises data centers, other clouds, and branch offices. After your SSE provider authenticates a user, Transit Gateway or Cloud WAN routes authorized traffic to non-AWS destinations over that fabric. For traffic to public and SaaS applications, your SSE provider uses AWS direct peering with major SaaS and content providers. 
With SSE connect, you can use a single corporate network built on AWS for your users and applications, secured by your preferred SSE provider. Launch partners include Cisco, Fortinet (Preview), Netskope, Palo Alto Networks (Preview), and Versa Networks. To simplify procurement, SSE connect lets you subscribe to services from SSE providers through AWS Marketplace. 
SSE connect is a managed feature available in 29 AWS Regions. To learn more, visit the Amazon VPC SSE connect product page and User Guide. For pricing, see Amazon VPC pricing.

## 핵심 요약

요약 미지원
