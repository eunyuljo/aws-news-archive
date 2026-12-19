---
title: "AWS Control Tower AFT 1.25.0 adds AWS European Sovereign Cloud and security controls"
date: "2026-12-19"
service: "VPC"
link: "https://aws.amazon.com/about-aws/whats-new/2026/12/aws-control-tower-aft/"
tags: ["VPC", "2026", "GA", "new-region", "security"]
nav_exclude: true
---

# AWS Control Tower AFT 1.25.0 adds AWS European Sovereign Cloud and security controls

**날짜:** 2026년 12월 19일
**서비스:** VPC
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/12/aws-control-tower-aft/

## 내용

AWS Control Tower Account Factory for Terraform (AFT) is now available in the AWS European Sovereign Cloud. AFT is an AWS solution that automates account provisioning and customization in AWS Control Tower environments using Terraform. 
Version 1.25.0 adds two capabilities to the organizations vending method, where AFT creates accounts through AWS Organizations. First, AFT can create a VPC in each new account using the Regions, CIDR range, number of Availability Zones, and subnets you configure. New accounts come with networking already set up. Second, AFT can vend accounts into controls-only OUs, meaning OUs that have controls enabled but no baseline. To improve supply-chain security, AFT adds two opt-in options that are off by default. AFT can verify the Terraform CLI against a SHA256 or SHA512 checksum, and it can enforce Terraform dependency lock files to keep provider versions consistent across AFT's account request and customization builds. 
AFT 1.25.0 is available in all AWS Regions where AFT is supported, including the AWS European Sovereign Cloud. To learn more about what's included in this release, visit the AFT 1.25.0 release notes on GitHub.

## 핵심 요약

요약 미지원
