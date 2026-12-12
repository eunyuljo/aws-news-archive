---
title: "Amazon S3 Vectors now supports server access logging"
date: "2026-12-12"
service: "S3"
link: "https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-s3-vectors-server-access-logging/"
tags: ["S3", "2026", "price-reduction", "new-region", "security"]
nav_exclude: true
---

# Amazon S3 Vectors now supports server access logging

**날짜:** 2026년 12월 12일
**서비스:** S3
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-s3-vectors-server-access-logging/

## 내용

Amazon S3 Vectors now supports server access logging, providing you detailed records of the requests made to your vector buckets. You can track requests to your vector buckets and indexes, including vector writes and queries, to support security audits, access analysis, and cost attribution. Log delivery is available at no additional cost, and you pay only for the storage of the log files. 
When you enable server access logging on a vector bucket, S3 delivers logs for requests to all vector indexes in that bucket to a general purpose bucket in the same account and AWS Region. Each record captures the requester, operation, vector bucket, vector index, response status, and request timing, using the same space-delimited format as S3 server access logs for general purpose buckets. Records for query requests also show whether the request included a query vector, query text, a metadata filter, or a pagination token. This lets you reuse your existing log analysis workflows to query S3 Vectors logs with any query engine of your choice such as Amazon Athena or DuckDB. 
Server access logging for S3 Vectors is available in all AWS Regions except for AWS GovCloud (US) Regions. You can enable it using the AWS Management Console, AWS CLI, or the S3 Vectors API. To learn more, visit the S3 Vectors overview page and S3 Vectors server access logging in the Amazon S3 User Guide.

## 핵심 요약

요약 미지원
