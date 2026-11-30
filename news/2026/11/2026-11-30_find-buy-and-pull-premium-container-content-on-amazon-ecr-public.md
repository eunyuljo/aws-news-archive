---
title: "Find, buy, and pull premium container content on Amazon ECR Public"
date: "2026-11-30"
service: "IAM"
link: "https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-ecr-public-premium-content"
tags: ["IAM", "2026", "GA", "security"]
nav_exclude: true
---

# Find, buy, and pull premium container content on Amazon ECR Public

**날짜:** 2026년 11월 30일
**서비스:** IAM
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-ecr-public-premium-content

## 내용

Amazon Elastic Container Registry (Amazon ECR) Public now supports premium content, so customers can find, buy, and pull paid container images in the same registry they already use. Software publishers sell these images through AWS Marketplace and distribute them from the same registry they use for free public content. 
Customers purchase premium products on the Amazon ECR Public Gallery, in addition to AWS Marketplace, and can pull right away. Amazon ECR Public scans premium images with Amazon Inspector and shows vulnerability findings on the gallery, so customers can review an image's security posture and trends from scan results before and after they buy. Customers can use IAM policies to control which principals in their account can pull premium images, and they can use Amazon ECR pull through cache to keep premium images in sync in their private registry. 
Publishers create a premium repository, push images to it, and associate it to one or more AWS Marketplace products. Amazon ECR Public verifies the customer's entitlement on every pull. Accounts can pull images only as long as they have an active subscription to a linked product. Publishers set pricing and offers, while AWS Marketplace handles the billing. Publishers can also link a premium repository to a free repository so that customers can compare the free and premium versions side by side on the Amazon ECR Public Gallery. 
Launch partners include Chainguard, Docker, ScaleOps, RapidFort, and Echo, which offer premium container images on the Amazon ECR Public Gallery today. 
To learn more, see Repository types in the Amazon ECR Public User Guide. For pricing, see Amazon ECR pricing. To search and browse premium content, visit the Amazon ECR Public Gallery.

## 핵심 요약

요약 미지원
