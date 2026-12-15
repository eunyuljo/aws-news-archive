---
title: "AWS Network Firewall adds logical operators for container attribute filters"
date: "2026-12-15"
service: "EKS"
link: "https://aws.amazon.com/about-aws/whats-new/2026/12/network-firewall-logical-operators/"
tags: ["EKS", "2026", "new-region"]
nav_exclude: true
---

# AWS Network Firewall adds logical operators for container attribute filters

**날짜:** 2026년 12월 15일
**서비스:** EKS
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/12/network-firewall-logical-operators/

## 내용

AWS Network Firewall now supports logical operators (OR and NOT) in container attribute-based inspection filters for Amazon Elastic Kubernetes Service (Amazon EKS) and Amazon Elastic Container Service (Amazon ECS). Until now, filters treated every condition as a strict AND, so you needed a separate container association for each label combination. With OR and NOT, you can put several conditions in one container association. 
Logical operators let you write rules the way you think about your workloads. For example, `app=payments OR app=checkout` applies one policy to two related applications, and `!sys:cluster` excludes system workloads from a rule. This means you need far fewer container associations, firewall policies are simpler to manage, and coverage stays consistent as your container environments grow. You can also use logical operators with wildcard patterns, such as `app=payments-*`, to cover even more workloads with a single filter. 
Logical operators for container attribute filters are available in all AWS Regions where AWS Network Firewall supports container attribute-based inspection. For a full list of supported Regions, see the AWS Region Table. 
To learn more, see the AWS Network Firewall Developer Guide and the AWS Network Firewall product page.

## 핵심 요약

요약 미지원
