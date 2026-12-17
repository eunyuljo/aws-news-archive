---
title: "Amazon CloudWatch Logs subscription filters now support OpenTelemetry Protocol delivery"
date: "2026-12-17"
service: "Lambda"
link: "https://aws.amazon.com/about-aws/whats-new/2026/12/cloudwatch-logs-otlp-delivery/"
tags: ["Lambda", "2026", "new-region"]
nav_exclude: true
---

# Amazon CloudWatch Logs subscription filters now support OpenTelemetry Protocol delivery

**날짜:** 2026년 12월 17일
**서비스:** Lambda
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/12/cloudwatch-logs-otlp-delivery/

## 내용

Amazon CloudWatch Logs subscription filters can now deliver logs and traces directly to OpenTelemetry Protocol (OTLP) endpoints over HTTP. Subscription filters give you near real-time delivery of log and trace events from CloudWatch to destinations such as Amazon Kinesis Data Streams, Amazon Data Firehose, and AWS Lambda. 
Teams that standardize on OpenTelemetry send telemetry to their chosen backend over OTLP. Getting CloudWatch data into these tools meant building and operating custom solutions, or converting streamed data to OTLP using an OpenTelemetry Collector. Now you can point a subscription filter at an OTLP endpoint, and CloudWatch delivers logs and traces in native OTLP format within seconds. Logs that are not ingested in OpenTelemetry format are converted to OTLP log records and enriched with their source log group and stream, so you can follow a trace to its associated logs in any tool that supports OTel. 
OTLP delivery for subscription filters is available in all AWS commercial Regions except Middle East (Bahrain) and Middle East (UAE). You can create a subscription filter using the Amazon CloudWatch console, AWS CLI, or AWS SDKs. To get started, see the CloudWatch Logs subscription filters documentation.

## 핵심 요약

요약 미지원
