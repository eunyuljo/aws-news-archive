---
title: "Amazon WorkSpaces now supports Identity and Access Management (IAM) roles for WorkSpaces Personal"
date: "2026-12-30"
service: "S3"
link: "https://aws.amazon.com/about-aws/whats-new/2026/12/workspaces-iam-roles-personal/"
tags: ["S3", "2026", "new-region", "security"]
nav_exclude: true
---

# Amazon WorkSpaces now supports Identity and Access Management (IAM) roles for WorkSpaces Personal

**날짜:** 2026년 12월 30일
**서비스:** S3
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/12/workspaces-iam-roles-personal/

## 내용

Amazon WorkSpaces Personal now supports AWS Identity and Access Management (IAM) roles, so a WorkSpace, or every WorkSpace in a directory, can access AWS services without long-term access keys stored on the desktop. Previously, reaching services such as Amazon S3 or Amazon CloudWatch meant creating IAM users and distributing access keys to each desktop. With IAM roles, applications, scripts, and the AWS Command Line Interface (CLI) and software development kits (SDKs) use temporary credentials from the role automatically, with no profile or additional configuration. 
Roles can be set at the directory level, where every WorkSpace in the directory inherits the role by default, or on an individual WorkSpace, where the role overrides the directory role. Administrators can give a whole fleet the same permissions, or give specific desktops different ones. Roles can be created in the WorkSpaces console, where the trust policy is configured automatically, or an existing role can be attached. Credentials are valid for up to one hour and refresh automatically.Roles can be set at the directory level, where every WorkSpace in the directory inherits the role by default, or on an individual WorkSpace, where the role overrides the directory role. Administrators can give a whole fleet the same permissions, or give specific desktops different ones. Roles can be created in the WorkSpaces console, where the trust policy is configured automatically, or an existing role can be attached. Credentials are valid for up to one hour and refresh automatically. 
IAM role support is available in all commercial&nbsp;AWS Regions where Amazon WorkSpaces is offered. There is no additional charge for using IAM roles with WorkSpaces. For setup steps, see the Manage IAM roles for WorkSpaces Personal guide in the Amazon WorkSpaces Administrator Guide, and for pricing, see the Amazon WorkSpaces pricing page.

## 핵심 요약

요약 미지원
