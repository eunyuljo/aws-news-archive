---
title: "AWS Lambda durable functions now supports stopping executions in bulk"
date: "2026-12-19"
service: "Lambda"
link: "https://aws.amazon.com/about-aws/whats-new/2026/12/lambda-bulk-stop-executions/"
tags: ["Lambda", "2026", "GA", "preview", "price-reduction", "new-region", "ai-ml"]
nav_exclude: true
---

# AWS Lambda durable functions now supports stopping executions in bulk

**날짜:** 2026년 12월 19일
**서비스:** Lambda
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/12/lambda-bulk-stop-executions/

## 내용

AWS Lambda durable functions now supports stopping durable executions in bulk. When a bug or operational incident results in the need to stop multiple durable executions, you can now stop a set of executions with a single API request, simplifying operations when running at scale in production.
With Lambda durable functions, you can build resilient multi-step applications and AI workflows that run for up to one year, with built-in checkpointing and automatic retries. With this launch, you can now stop executions in bulk by calling the new StopDurableExecutionsByFunction API. The new API starts a background job that stops all executions for a given function, or the set of executions that you specify. You can specify the function version, a started before time, and whether to stop running or paused executions. Before running the bulk stop operation, you can preview the job by running the API in dry run mode. You can track the job using the GetDurableExecutionJob and ListDurableExecutionJobs APIs and cancel it with CancelDurableExecutionJob. Use the new API to end executions stuck after an upstream outage or a bad deployment, stop executions using an old version of code, and clear paused executions or executions left over from a test or a one-time backfill.
The new APIs for stopping executions in bulk are available in all commercial AWS Regions where Lambda durable functions is available. There is no added cost to use the new APIs. To learn more, see Durable execution jobs and Stopping executions in bulk in the AWS Lambda Developer Guide.

## 핵심 요약

요약 미지원
