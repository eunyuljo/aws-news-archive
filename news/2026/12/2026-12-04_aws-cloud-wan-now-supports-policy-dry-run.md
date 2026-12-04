---
title: "AWS Cloud WAN now supports Policy Dry Run"
date: "2026-12-04"
service: "Config"
link: "https://aws.amazon.com/about-aws/whats-new/2026/12/aws-cloud-wan-policy-dry-run/"
tags: ["Config", "2026", "preview", "new-region"]
nav_exclude: true
---

# AWS Cloud WAN now supports Policy Dry Run

**날짜:** 2026년 12월 04일
**서비스:** Config
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/12/aws-cloud-wan-policy-dry-run/

## 내용

AWS Cloud WAN now supports Policy Dry Run. You can preview the impact of a core network policy change before it goes live. As global networks grow across Regions, segments, and hybrid connections, one policy update can affect connectivity everywhere. Dry Run lets you validate changes safely, catch misconfigurations before they cause outages, and make changes to your network with confidence.
Dry Run compares the routes your new policy version would produce with the routes in effect today, in every segment, network function group, and edge location. It marks each route as added, removed, modified, or unmodified, and flags overlapping routes. For a network-wide view, you can onboard AWS Ops Agent for networking to get an impact summary of the Regions, attachments, and routes that change, broken down by segment. You can also ask Network Agent more detailed questions about your latest dry run. Dry Run is read-only. It never changes how traffic is forwarded, and it doesn't block deployment. Core network owners can run it on any policy version that's ready to deploy, using the AWS Console, AWS CLI, or AWS SDKs.
AWS Cloud WAN Policy Dry Run is available in all AWS Regions where AWS Cloud WAN is available. To learn more, see the AWS Cloud WAN User Guide.

## 핵심 요약

요약 미지원
