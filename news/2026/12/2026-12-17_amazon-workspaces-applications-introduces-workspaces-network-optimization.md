---
title: "Amazon WorkSpaces Applications introduces WorkSpaces network optimization"
date: "2026-12-17"
service: "Connect"
link: "https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-workspaces-applications-network-optimization/"
tags: ["Connect", "2026", "new-region"]
nav_exclude: true
---

# Amazon WorkSpaces Applications introduces WorkSpaces network optimization

**날짜:** 2026년 12월 17일
**서비스:** Connect
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-workspaces-applications-network-optimization/

## 내용

Today, Amazon WorkSpaces Applications announced WorkSpaces network optimization, which will help in improving streaming responsiveness and stability for users who are far from the AWS Region where their fleets are hosted. 
When WorkSpaces network optimization is enabled, users' streaming traffic enters the AWS global network at a location close to them and travels across it to the fleet's Region, instead of crossing the public internet the whole way. This will help in reducing lag and stuttering for users connecting across long distances. Along the way, traffic may be routed through other AWS Regions closer to users, including commercial and opt-in Regions that the customer hasn't affirmatively selected. In those Regions, it is processed in memory and no session content is stored. 
The feature is off by default. Administrators can turn it on for each stack in the streaming experience settings. WorkSpaces network optimization is available in all commercial AWS Regions where WorkSpaces Applications is supported. 
To get started, open the WorkSpaces Applications console and enable WorkSpaces network optimization in your stack's streaming experience settings. To learn more, visit the Amazon WorkSpaces Applications documentation.

## 핵심 요약

요약 미지원
