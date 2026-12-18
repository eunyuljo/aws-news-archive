---
title: "AWS WAF now detects Agentic Offensive Framework infrastructure"
date: "2026-12-18"
service: "WAF"
link: "https://aws.amazon.com/about-aws/whats-new/2026/12/aws-waf-detects-agentic-frameworks/"
tags: ["WAF", "2026", "new-region", "performance", "ai-ml"]
nav_exclude: true
---

# AWS WAF now detects Agentic Offensive Framework infrastructure

**날짜:** 2026년 12월 18일
**서비스:** WAF
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/12/aws-waf-detects-agentic-frameworks/

## 내용

Today AWS WAF updated the IP reputation list managed rule group to help customers detect IP addresses associated with Agentic Offensive Frameworks (AOFs), including ARTEX, Cairn, CyberStrike, CyberStrike AI, HexStrike, PentAGI, RedAmon, RedCell, ScopeWeaver, Strix, and Xalgorix. This rule group is built from Amazon threat intelligence, including MadPot. AWS updates these IP addresses as threat activity changes and helps protect customers from AI powered attacks. 
Threat actors use AOFs to automate reconnaissance, find vulnerabilities in web applications and APIs, and run attacks faster and at larger scale. With this update, AWSManagedIPReputationList rule now blocks requests from infrastructure tied to these frameworks, with no customer action needed. Because these frameworks switch source addresses when blocked, we recommend using the rule group together with the Anonymous IP list managed rule group, rate-based rules, and AWS WAF Bot Control. 
This update complements AWS Network Firewall active threat defense, which added indicators for the same frameworks in December 2026, so you can block AOF infrastructure at both the network and application layers. 
The Amazon IP reputation list is available at no additional charge beyond standard AWS WAF pricing. To get started, add the rule group to your protection pack (web ACL) in the AWS WAF console, or refer to the documentation. This feature is available in all AWS Regions where AWS WAF is available.

## 핵심 요약

요약 미지원
