---
title: "AWS CloudFormation introduces stack alias to simplify stack renaming"
date: "2026-12-18"
service: "CloudFormation"
link: "https://aws.amazon.com/about-aws/whats-new/2026/12/cloudformation-stack-aliases/"
tags: ["CloudFormation", "2026", "price-reduction", "new-region"]
nav_exclude: true
---

# AWS CloudFormation introduces stack alias to simplify stack renaming

**날짜:** 2026년 12월 18일
**서비스:** CloudFormation
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/12/cloudformation-stack-aliases/

## 내용

AWS CloudFormation now supports stack alias, a simple way to rename your stacks without touching the resources they manage. You can give any existing stack a new name in a single step and update that name as many times as you need. This gives you the flexibility to align your stacks with new naming conventions, team structures, and business priorities as your organization evolves. 
A stack alias adds a new name to an existing stack, and you can use it in place of the stack name in any CloudFormation operation except stack creation. Previously, renaming a stack meant recreating it, which can trigger replacement of stateful resources such as databases. With stack alias, your resources, templates, and deployment history stay unchanged, because an alias only changes how you refer to a stack. Both names keep working, so you can move your scripts, pipelines, and tools over gradually and seamlessly. Common use cases include adopting new naming conventions and aligning stack names after company mergers and reorganizations. 
Stack alias is available today at no additional cost in all AWS Regions where CloudFormation is available. To learn more, see Stack alias in the AWS CloudFormation User Guide and read AWS CloudFormation now supports stack aliases to rename stacks without recreating them on the AWS DevOps Blog for a detailed walkthrough.

## 핵심 요약

요약 미지원
