---
title: "AWS Transform now validates modernized .NET applications (Preview)"
date: "2026-12-09"
service: "General"
link: "https://aws.amazon.com/about-aws/whats-new/2026/12/atx-dotnet-validation"
tags: ["General", "2026", "GA", "preview", "price-reduction", "new-region"]
nav_exclude: true
---

# AWS Transform now validates modernized .NET applications (Preview)

**날짜:** 2026년 12월 09일
**서비스:** General
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/12/atx-dotnet-validation

## 내용

Today, AWS announced the preview of validation capabilities for .NET modernization in AWS Transform. AWS Transform now checks that a transformed application behaves like the original by running three types of validation: code completeness validation, UI validation, and functional validation. When AWS Transform finds a difference, it updates the code to resolve it. The transformation report includes each validation result, so you can review evidence of how the transformation was verified. 
Code completeness validation confirms that all of the original code has an equivalent in the transformed code, with no missing code or stubs. To run UI and functional validation, select the Run and validate applications option when you start a job in Visual Studio or in the AWS Transform web experience. For jobs started in the web experience, validation runs in Visual Studio. After AWS Transform verifies the build locally, it launches the original and transformed applications and compares them. For web front ends, UI validation opens each page, captures before-and-after screenshots, and resolves differences in appearance or layout. For Web API back ends, functional validation calls each endpoint, compares the before-and-after responses, and resolves differences. The transformation report shows the screenshots and responses side by side. 
These capabilities are available at no additional cost in the following AWS Regions: US East (N. Virginia), Canada (Central), Asia Pacific (Mumbai), Asia Pacific (Seoul), Asia Pacific (Sydney), Asia Pacific (Tokyo), Europe (Frankfurt), and Europe (London). 
To learn more, refer to Testing and validation in the AWS Transform User Guide.

## 핵심 요약

요약 미지원
