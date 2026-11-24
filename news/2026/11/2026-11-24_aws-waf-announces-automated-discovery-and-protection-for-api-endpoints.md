---
title: "AWS WAF announces automated discovery and protection for API endpoints"
date: "2026-11-24"
service: "RDS"
link: "https://aws.amazon.com/about-aws/whats-new/2026/11/api-security-with-waf/"
tags: ["RDS", "2026", "GA", "new-region", "security", "ai-ml"]
nav_exclude: true
---

# AWS WAF announces automated discovery and protection for API endpoints

**날짜:** 2026년 11월 24일
**서비스:** RDS
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/11/api-security-with-waf/

## 내용

Automated API discovery and protection are now generally available, enabling you to discover every API behind Amazon API Gateway, Application Load Balancers, and Amazon CloudFront across your AWS Organization and protect them using AWS WAF. 
Discovery is available through the new API Gateway API Portal, which identifies the APIs automatically from traffic logs and service configuration records, with no agents to deploy or logs to forward. The API Portal classifies the APIs it finds, identifies zombie and shadow APIs, evaluates each API's security posture, and reports findings, including the ones that are missing WAF protections. For unprotected APIs, customers can enable protection using WAF. 
Protection is available through the new AWS WAF API Security managed rule group, which protects your APIs against the most exploited API attack categories: Broken Object Level Authorization (BOLA), where the attackers change record IDs in requests to read other users' data, Broken Authentication and Credential Stuffing, where the attackers forge tokens or try stolen passwords at scale, and API Reconnaissance and Enumeration, where the attackers map an API by guessing hidden routes and probing for exposed docs. The events detected by WAF are consolidated into the API Portal findings to provide a complete security picture of your APIs. You can use API Security alongside other AWS Managed Rules or your own custom rules to protect your applications. 
Together, API Portal and API Security provide you a complete solution from discovery of all APIs in your AWS environment to protecting them, without having to write any custom rules. 
API Portal is available in 32 AWS Regions. See the Amazon API Gateway FAQ for the list. API Security is available in all AWS Regions where AWS WAF is available, except the AWS GovCloud (US) Regions, the China Regions, and the AWS European Sovereign Cloud. 
To get started, see the following resources: 
AWS WAF product page 
AWS WAF API Security in the AWS WAF Developer Guide 
API Portal Developer Guide 
Introducing API and AI security on AWS, from discovery to protection blog post

## 핵심 요약

요약 미지원
