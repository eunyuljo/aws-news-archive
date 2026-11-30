---
title: "Amazon S3 now supports reading parts of multipart uploads in progress"
date: "2026-11-30"
service: "S3"
link: "https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-s3-supports-reading-parts-multipart-uploads/"
tags: ["S3", "2026", "new-region", "performance", "ai-ml"]
nav_exclude: true
---

# Amazon S3 now supports reading parts of multipart uploads in progress

**날짜:** 2026년 11월 30일
**서비스:** S3
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-s3-supports-reading-parts-multipart-uploads/

## 내용

Amazon S3 now makes each part of a multipart upload readable as soon as it arrives, before the object upload completes. Your applications can begin downstream processing as each part lands, and run uploads and processing in parallel. This helps you accelerate processing pipelines such as media ingest, transcoding, analytics, and AI transcription. 
With the new GetPart API, you can read a full part or a byte range within a part, both during the object upload and after it completes. A new s3:MultipartUpload:PartUploaded event notification tells your applications when each part is ready to read, so they can start processing it while the rest of the object upload continues. The GetPart API works with your existing S3 multipart upload workflows, so you get faster access to your data without changing how you upload it. 
The GetPart API is available for general purpose buckets in all AWS Regions. To get started, upgrade to the latest version of the AWS CLI and AWS SDKs. To learn more, visit the Amazon S3 User Guide.

## 핵심 요약

요약 미지원
