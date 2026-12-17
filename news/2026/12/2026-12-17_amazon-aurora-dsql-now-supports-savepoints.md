---
title: "Amazon Aurora DSQL now supports savepoints"
date: "2026-12-17"
service: "Aurora"
link: "https://aws.amazon.com/about-aws/whats-new/2026/12/aurora-dsql-savepoints/"
tags: ["Aurora", "2026", "price-reduction", "new-region"]
nav_exclude: true
---

# Amazon Aurora DSQL now supports savepoints

**날짜:** 2026년 12월 17일
**서비스:** Aurora
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/12/aurora-dsql-savepoints/

## 내용

Amazon Aurora DSQL now supports savepoints with the PostgreSQL SAVEPOINT, RELEASE SAVEPOINT, and ROLLBACK TO SAVEPOINT commands. You can undo part of a transaction, or recover from an error, without restarting the whole transaction. 
A savepoint marks a point inside a transaction. If a later statement fails, for example with a unique key violation, ROLLBACK TO SAVEPOINT undoes the statements that ran after the savepoint, and the transaction continues from there. You can define multiple savepoints in one transaction, release a savepoint to keep its changes, and roll back to the same savepoint more than once. 
Savepoints are available in all AWS Regions where Aurora DSQL is available, at no additional cost. To learn more, see SAVEPOINT, RELEASE SAVEPOINT, and ROLLBACK TO SAVEPOINT in the Aurora DSQL User Guide.

## 핵심 요약

요약 미지원
