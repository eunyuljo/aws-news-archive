---
title: "AWS Marketplace launches Buyer Eligibility Level events for SaaS sellers"
date: "2026-12-16"
service: "EventBridge"
link: "https://aws.amazon.com/about-aws/whats-new/2026/12/marketplace-buyer-eligibility-events/"
tags: ["EventBridge", "2026", "GA", "new-region"]
nav_exclude: true
---

# AWS Marketplace launches Buyer Eligibility Level events for SaaS sellers

**날짜:** 2026년 12월 16일
**서비스:** EventBridge
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/12/marketplace-buyer-eligibility-events/

## 내용

AWS Marketplace now sends Buyer Eligibility Level events through Amazon EventBridge to software as a service (SaaS) sellers. When sellers have a better understanding of their customers, they can better protect against bad actors, mitigate transaction risk, or otherwise adjust access controls or service limits as they see fit. Buyer Eligibility Levels give sellers an additional account-level indicator. Sellers can use the level as one input when deciding how much initial access to provide and what service limits, rate limits, or monitoring to apply within their SaaS product.
When a buyer creates an agreement, AWS Marketplace sends the Purchase Agreement Buyer Eligibility Updated - Manufacturer event. The event includes one of five levels, from lowest to highest: MINIMAL, BASIC, STANDARD, RECOGNIZED, or ESTABLISHED. The level can move up or down over time as AWS collects new information. AWS Marketplace sends another event whenever the level changes. The event is informational and does not block, restrict, or cancel the agreement. The level reflects the information AWS has gathered, not a determination about the buyer's commercial status or business intent.
Buyer Eligibility Level events are available at no additional charge to AWS Marketplace SaaS sellers. AWS Marketplace delivers the events to the seller's default event bus in the US East (N. Virginia) Region. To get started, create an EventBridge rule for the event. To learn more, see Buyer Eligibility Level notifications in the AWS Marketplace Seller Guide.

## 핵심 요약

요약 미지원
