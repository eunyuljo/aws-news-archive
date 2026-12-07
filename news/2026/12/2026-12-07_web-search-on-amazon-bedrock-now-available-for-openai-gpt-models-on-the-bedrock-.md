---
title: "Web Search on Amazon Bedrock now available for OpenAI GPT models on the bedrock-runtime endpoint"
date: "2026-12-07"
service: "Bedrock"
link: "https://aws.amazon.com/about-aws/whats-new/2026/12/bedrock-web-search-runtime/"
tags: ["Bedrock", "2026", "GA", "price-reduction", "new-region", "performance", "ai-ml"]
nav_exclude: true
---

# Web Search on Amazon Bedrock now available for OpenAI GPT models on the bedrock-runtime endpoint

**날짜:** 2026년 12월 07일
**서비스:** Bedrock
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/12/bedrock-web-search-runtime/

## 내용

Today, Web Search on Amazon Bedrock is available on the bedrock-runtime endpoint for all OpenAI GPT frontier models supported on Bedrock. Web Search on Amazon Bedrock already works with the bedrock-mantle endpoint. You can now add web grounding to applications you run on bedrock-runtime, without switching endpoints, and use it with cross-Region inference to route requests across AWS Regions for higher throughput. Web Search is a built-in, server-side tool that performs web search entirely within AWS, maintaining data residency within your secured AWS environment with zero data egress. It includes domain filtering and user location, and supports English, Spanish, French, German, Italian, and Japanese. 
Web Search combines an Amazon-operated web index of tens of billions of continually refreshed documents with a knowledge graph of verified facts. It returns semantic snippets instead of raw pages, so results fit efficiently in the model's context window with low latency. With one tool added to your OpenAI Responses API request, Bedrock handles the search server-side and returns a grounded response with citations. 
Web Search on bedrock-runtime is generally available today&nbsp; through US and Global cross-Region inference profiles. Authorization, tool invocation, and AWS CloudTrail logging stay in your source Region. Model inference runs in a Region that your selected inference profile allows. To get started, see the Amazon Bedrock User Guide. For cost details, visit the Amazon Bedrock pricing page.

## 핵심 요약

요약 미지원
