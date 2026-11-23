---
title: "Amazon Inspector expands runtime reachability analysis for ECR and EC2 findings"
date: "2026-11-23"
service: "EC2"
link: "https://aws.amazon.com/about-aws/whats-new/2026/11/inspector-runtime-reachability/"
tags: ["EC2", "2026", "new-region", "security"]
nav_exclude: true
---

# Amazon Inspector expands runtime reachability analysis for ECR and EC2 findings

**날짜:** 2026년 11월 23일
**서비스:** EC2
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/11/inspector-runtime-reachability/

## 내용

Amazon Inspector has expanded its vulnerability management capabilities with runtime reachability analysis for findings originating from Amazon Elastic Container Registry (Amazon ECR) and Amazon Elastic Compute Cloud (Amazon EC2) instances. Previously, Inspector reported every vulnerability found in a resource, including packages that were never used by applications. Security teams had to manually assess which vulnerabilities actually posed risk in their deployed environments. Now, Inspector automatically identifies which vulnerabilities are potentially reachable by analyzing package placement in container images and process activity on EC2 instances.
With runtime reachability analysis, you can focus remediation efforts on vulnerabilities that matter most to your security posture. For container images, Inspector determines whether a vulnerable package is within your application's dockerfile paths defined by WORKDIR, ENTRYPOINT, or CMD instructions. For EC2 instances, Inspector identifies whether a vulnerable package was observed running as a process during the most recent scan. For EC2, customers must use the Inspector VM Scanner for agent-based scanning to get this capability. This helps organizations managing large container fleets or complex applications prioritize remediation by distinguishing between vulnerabilities that are potentially reachable versus those in unused dependencies, reducing noise and enabling development and security teams to work more efficiently. Newly generated findings will have runtime reachability analysis included, and backfill of existing findings will be completed over time.
Runtime reachability for Inspector findings is available at no additional charge and is available in all AWS Regions where Inspector is already available.
To learn more, visit the Amazon Inspector product page.

## 핵심 요약

요약 미지원
