---
title: "Amazon WorkSpaces Applications adds storage connector re-authentication"
date: "2026-12-18"
service: "Connect"
link: "https://aws.amazon.com/about-aws/whats-new/2026/12/appstream-2-0-storage-re-authentication/"
tags: ["Connect", "2026", "new-region", "security"]
nav_exclude: true
---

# Amazon WorkSpaces Applications adds storage connector re-authentication

**날짜:** 2026년 12월 18일
**서비스:** Connect
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/12/appstream-2-0-storage-re-authentication/

## 내용

Amazon WorkSpaces Applications now supports re-authentication for external storage connectors, allowing customers to require users to re-authenticate their Google Drive and Microsoft OneDrive credentials at the start of each streaming session. Previously, users who connected via the same streaming URL retained their storage authentication across multiple sessions, which could pose security risks in shared workstation scenarios or environments with strict compliance requirements. With the new StorageConnectorAuthentication setting, customers can now control authentication behavior through the WorkSpaces Applications APIs or Console. 
This feature helps organizations maintain tighter control over access to external cloud storage resources and reduces the risk of unauthorized access. Development teams that regularly access design files stored in Google Drive or documentation in OneDrive can ensure that each connection is explicitly authorized, resulting in reduced security exposure. Enterprises with strict compliance requirements or those handling sensitive data across multiple cloud platforms can now self-service this security control per stack. 
Re-authentication is turned off by default. Existing stacks keep their current behavior until you turn the setting on. 
This feature is available in all AWS Regions where WorkSpaces Applications is available.&nbsp; 
To learn more, see Enabling Re-authentication for Storage Connectors in the WorkSpaces Applications documentation.

## 핵심 요약

요약 미지원
