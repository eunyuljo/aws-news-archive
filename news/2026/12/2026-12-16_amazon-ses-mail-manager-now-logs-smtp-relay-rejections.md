---
title: "Amazon SES Mail Manager now logs SMTP relay rejections"
date: "2026-12-16"
service: "Lambda"
link: "https://aws.amazon.com/about-aws/whats-new/2026/12/ses-mail-manager-smtp-relay-logs/"
tags: ["Lambda", "2026", "new-region"]
nav_exclude: true
---

# Amazon SES Mail Manager now logs SMTP relay rejections

**날짜:** 2026년 12월 16일
**서비스:** Lambda
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/12/ses-mail-manager-smtp-relay-logs/

## 내용

Amazon Simple Email Service (SES) Mail Manager rule set logs now identify each recipient that a destination mail server rejects during an SMTP relay action, and include details about the resources each rule action used. SES Mail Manager provides a centralized gateway to manage inbound and outbound email traffic with routing, filtering, and archiving capabilities. Organizations commonly use it to replace legacy hosted SMTP relays or to simplify integration with third-party mailbox providers. Previously, SMTP relay log entries didn't identify which recipients the destination rejected or why, so customers couldn't tell which messages needed follow-up. 
An SMTP relay action now records a failure when the destination rejects any recipient, and the log entry lists each rejected recipient with the SMTP response the server returned, such as 550 5.1.1 user unknown. Log entries for rule actions also include an action context, such as the SMTP relay ID, the Amazon S3 bucket and object key a message was written to, the Amazon SNS topic it was published to, the AWS Lambda request ID and returned disposition, and the IDs of emails that SES sent. IT and messaging teams can use these logs to alert on failed deliveries, send non-delivery notices to the original sender, and trace each message to the resources it reached. 
These enhancements are available in all AWS Regions where SES Mail Manager is available. 
To learn more, see SES Mail Manager logging in the Amazon SES Developer Guide, or visit the Amazon SES product page. 
&nbsp;

## 핵심 요약

요약 미지원
