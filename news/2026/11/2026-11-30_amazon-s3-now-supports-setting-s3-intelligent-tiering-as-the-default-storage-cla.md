---
title: "Amazon S3 now supports setting S3 Intelligent-Tiering as the default storage class"
date: "2026-11-30"
service: "S3"
link: "https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-s3-intelligent-tiering-default-storage-class/"
tags: ["S3", "2026", "price-reduction", "new-region"]
nav_exclude: true
---

# Amazon S3 now supports setting S3 Intelligent-Tiering as the default storage class

**날짜:** 2026년 11월 30일
**서비스:** S3
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-s3-intelligent-tiering-default-storage-class/

## 내용

Amazon S3 general purpose buckets can now be configured with S3 Intelligent-Tiering as the default storage class, so objects uploaded without a specified storage class are automatically stored in S3 Intelligent-Tiering instead of S3 Standard. S3 Intelligent-Tiering automatically moves objects between access tiers as access patterns change, delivering storage cost savings with no retrieval fees and no operational overhead. To date, AWS customers have saved more than $10 billion in storage costs by using S3 Intelligent-Tiering as compared to S3 Standard. 
You can set or update the default storage class for any bucket using the S3 console, AWS CLI, or AWS SDKs.&nbsp;Any PUT request without a storage class header stores the object in S3 Intelligent-Tiering, while requests that explicitly set a storage class continue to work as before. This gives you centralized control over how data lands in your buckets without requiring changes to upload code, client applications, or third-party integrations. 
This feature is available in all AWS Regions at no additional charge beyond standard S3 Intelligent-Tiering pricing. To learn more, visit the Amazon S3 Intelligent-Tiering overview page and documentation.

## 핵심 요약

요약 미지원
