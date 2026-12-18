---
title: "AWS Lambda now supports layers with tag-based access control for all layer versions"
date: "2026-12-18"
service: "Lambda"
link: "https://aws.amazon.com/about-aws/whats-new/2026/12/aws-lambda-layers-resource-tags-abac/"
tags: ["Lambda", "2026", "new-region", "security"]
nav_exclude: true
---

# AWS Lambda now supports layers with tag-based access control for all layer versions

**날짜:** 2026년 12월 18일
**서비스:** Lambda
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/12/aws-lambda-layers-resource-tags-abac/

## 내용

AWS Lambda now supports layers as an AWS resource. A layer is the parent of its layer versions. Platform and security teams can create, view, update, and delete a layer, tag the layer, and use IAM policies, including attribute-based access control (ABAC), to manage permissions for the layer and its layer versions. 
Previously, layer versions existed as standalone resources in a shared namespace, and you had to manage each layer version individually. Layer versions also didn't support tags or tag-based policies. Now you can manage layer versions within a layer, and you can share or delete a layer and all of its layer versions in one operation. Layers support tags, so you can use tag-based policies to control access to a layer and its layer versions. 
Layers, layer tagging, and ABAC are available in all AWS Regions where AWS Lambda is available, at no additional charge. 
You can manage and tag layers using the AWS Lambda console, AWS CLI, AWS SDKs, and AWS CloudFormation. Your existing layer versions and publishing workflows keep working with no changes. To use tag-based policies, create the layer first. To get started, visit Creating and managing a layer in the AWS Lambda Developer Guide.

## 핵심 요약

요약 미지원
