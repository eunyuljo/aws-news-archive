---
title: "Announcing database branching for Amazon Aurora PostgreSQL (Preview)"
date: "2026-12-03"
service: "IAM"
link: "https://aws.amazon.com/about-aws/whats-new/2026/12/aurora-postgresql-branching-preview/"
tags: ["IAM", "2026", "preview", "new-region", "security", "ai-ml"]
nav_exclude: true
---

# Announcing database branching for Amazon Aurora PostgreSQL (Preview)

**날짜:** 2026년 12월 03일
**서비스:** IAM
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/12/aurora-postgresql-branching-preview/

## 내용

Today, AWS announces the preview of database branching for Amazon Aurora PostgreSQL, letting developers and AI coding agents safely test database changes against production data before shipping them. With branching, every developer, agent, and pull request can get its own isolated branch of the production database to run and validate migrations in parallel, without coordinating access to a shared staging environment or queuing behind one another. As AI agents increase the pace of application and database schema changes, branching helps you keep database testing moving at the pace of application development. 
Each branch runs on its own serverless compute that scales to zero and uses copy-on-write storage, so changes made during testing do not affect production data. There is no additional charge for branching, and you pay only for the serverless compute your branches consume and the data changed within the branch, billed at existing Aurora serverless rates. Aurora manages each branch's infrastructure and deletes branches when their time-to-live expires, and branches inherit the parent cluster's encryption, IAM controls, database users and roles, and dynamic data masking policies, so sensitive data stays protected. 
Database branching is available in preview for Aurora PostgreSQL versions 17 and higher in the following AWS Regions: US East (Ohio), Europe (Frankfurt), and Asia Pacific (Mumbai). Developers and AI coding agents can create and manage branches through the AWS Management Console, AWS CLI, SDKs, and the AWS MCP Server. To learn more, visit Aurora User Guide.&nbsp;

## 핵심 요약

요약 미지원
