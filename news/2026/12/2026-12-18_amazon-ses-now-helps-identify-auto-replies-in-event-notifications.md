---
title: "Amazon SES now helps identify auto-replies in event notifications"
date: "2026-12-18"
service: "SNS"
link: "https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-ses-adds-autoreply-event/"
tags: ["SNS", "2026", "new-region"]
nav_exclude: true
---

# Amazon SES now helps identify auto-replies in event notifications

**날짜:** 2026년 12월 18일
**서비스:** SNS
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-ses-adds-autoreply-event/

## 내용

Amazon Simple Email Service (SES) now helps you identify auto-replies, such as out-of-office messages through a new bounce subtype. Previously, SES reported an auto-reply the same way as a temporary delivery problem, which made it hard to know whether an email actually reached the recipient. 
The new bounce subtype AutoReply reported under the Transient bounce type can now be used to inform if an email is an auto reply. You can use this field as a signal to help you better understand which emails reached the recipient, and focus on the emails that actually failed to deliver. The subtype is included automatically in Amazon SNS bounce notifications and event publishing destinations. 
This feature is available in all AWS commercial and AWS GovCloud Regions where Amazon SES is available. To learn more, refer to the documentation in the Amazon SES Developer Guide.

## 핵심 요약

요약 미지원
