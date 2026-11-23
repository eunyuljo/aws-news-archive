---
title: "Amazon CloudFront Announces HTTP/2 Support for Connections to Origins"
date: "2026-11-23"
service: "CloudFront"
link: "https://aws.amazon.com/about-aws/whats-new/2026/01/amazon-cloudfront-http2-origins/"
tags: ["CloudFront", "2026", "price-reduction", "performance", "ai-ml"]
nav_exclude: true
---

# Amazon CloudFront Announces HTTP/2 Support for Connections to Origins

**날짜:** 2026년 11월 23일
**서비스:** CloudFront
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/01/amazon-cloudfront-http2-origins/

## 내용

Amazon CloudFront now supports HTTP/2 connections to custom origins and VPC origins. HTTP/2 lets CloudFront send many requests over fewer connections to your origin. This means fewer connections and TLS handshakes for your origin to handle, which improves performance for API and agentic workloads, such as AI agents calling MCP servers or mobile and web apps calling backend APIs. 
Until now, CloudFront connected to origins only over HTTP/1.1, which handles one request at a time per connection. When traffic spiked, for example when an AI agent made many tool calls at once, CloudFront had to open more origin connections. Each new connection added latency and load. With HTTP/2, those requests share connections, so your origin does less work and responds faster. HTTP/2 is also supported for WebSocket connections that support extended CONNECT. If your origin doesn't support HTTP/2, CloudFront automatically falls back to HTTP/1.1, so you don't need to change anything on your origin. 
HTTP/2 to origins is available from all CloudFront edge locations. There is no additional cost for using HTTP/2 to origins. To learn more, visit Origin HTTP version in the CloudFront Developer Guide.

## 핵심 요약

요약 미지원
