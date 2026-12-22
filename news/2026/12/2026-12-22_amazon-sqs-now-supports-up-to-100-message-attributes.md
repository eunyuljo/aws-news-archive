---
title: "Amazon SQS now supports up to 100 message attributes"
date: "2026-12-22"
service: "SQS"
link: "https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-sqs-100-message-attributes/"
tags: ["SQS", "2026", "new-region"]
nav_exclude: true
---

# Amazon SQS now supports up to 100 message attributes

**날짜:** 2026년 12월 22일
**서비스:** SQS
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-sqs-100-message-attributes/

## 내용

Amazon Simple Queue Service (Amazon SQS) now supports up to 100 message attributes per message, increased from 10, so you can attach richer metadata to messages sent to your standard and FIFO queues. Amazon Simple Notification Service (Amazon SNS) subscriptions that deliver to Amazon SQS queues with raw message delivery enabled also support up to 100 message attributes.
Amazon SQS is a fully managed message queuing service that enables you to decouple and scale microservices, distributed systems, and serverless applications. Message attributes carry structured metadata, such as identifiers, routing information, and tracing data, alongside the message body, allowing consumers to act without parsing the payload. Platform teams running shared messaging for many applications and teams building multi-tenant applications often need more than 10 attributes per message. Previously, these customers had to encode multiple values into a single attribute or move metadata into the message body. You can now include up to 100 attributes per message, within the 1 MiB maximum message size, using the existing SendMessage and SendMessageBatch APIs.
Support for up to 100 message attributes is available today in all commercial AWS Regions and the AWS GovCloud (US) Regions. To learn more, see Amazon SQS message attributes in the Amazon SQS Developer Guide and Amazon SNS raw message delivery in the Amazon SNS Developer Guide.

## 핵심 요약

요약 미지원
