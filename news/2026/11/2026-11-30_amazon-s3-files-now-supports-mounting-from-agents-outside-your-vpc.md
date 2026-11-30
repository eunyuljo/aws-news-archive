---
title: "Amazon S3 Files now supports mounting from agents outside your VPC"
date: "2026-11-30"
service: "Lambda"
link: "https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-s3-files-mount-agents-outside-vpc/"
tags: ["Lambda", "2026", "new-region", "performance", "security"]
nav_exclude: true
---

# Amazon S3 Files now supports mounting from agents outside your VPC

**날짜:** 2026년 11월 30일
**서비스:** Lambda
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-s3-files-mount-agents-outside-vpc/

## 내용

You can now mount your Amazon S3 Files file systems from your agents that run outside your virtual private cloud (VPC), so your agents can work directly with your data in Amazon S3 as files. 
Many agents run in containers on Amazon Bedrock AgentCore Runtime or AWS Lambda MicroVMs, which have no connection to your VPC by default. Previously, to mount your file systems from these agents, you configured AgentCore Runtime and Lambda MicroVM for VPC access. Now, your agents mount your file systems with no VPC configuration, making shared file storage for agents simpler than ever to set up, faster to start using, and easier to scale. 
Access to your file systems from outside your VPC is off by default and limited to the IAM roles and users you grant permission to. Your agents must be in the same AWS Region as your file system. You can also mount Amazon EFS file systems from agents outside your VPC, and both&nbsp;services support this capability at no additional charge in all AWS Regions where they are available. To learn more, visit the S3 Files user guide and the Amazon EFS user guide.

## 핵심 요약

요약 미지원
