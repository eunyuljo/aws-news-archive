---
title: "Announcing database cluster groups for Amazon Aurora PostgreSQL (Preview)"
date: "2026-12-18"
service: "RDS"
link: "https://aws.amazon.com/about-aws/whats-new/2026/12/database-cluster-groups-aurora-postgresql-preview"
tags: ["RDS", "2026", "preview", "price-reduction", "new-region"]
nav_exclude: true
---

# Announcing database cluster groups for Amazon Aurora PostgreSQL (Preview)

**날짜:** 2026년 12월 18일
**서비스:** RDS
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/12/database-cluster-groups-aurora-postgresql-preview

## 내용

Today, AWS announces the preview of database cluster groups for Amazon Aurora PostgreSQL, a new capability to manage multiple database clusters as a group, simplifying operations and scaling while preserving the flexibility and control of independent database clusters. With database cluster group, you can coordinate operations across related database clusters, including rolling minor version upgrades, maintenance, monitoring, and backups that restore them to a consistent point in time, making it easier to keep your database clusters up to date. As demand changes, you can add database clusters to increase capacity or consolidate database clusters to reduce costs. 
For applications that partition data across database clusters, database cluster groups provide a serverless routing layer with a single routing endpoint that directs each query to the database holding the data, reducing custom routing logic. The routing layer supports schema-based, hash, modulo, prefix and column function-based routing to support your existing partitioning strategy. With managed data movement, you can move tables or databases between clusters to balance demand while the source cluster continues serving traffic, and applications using the routing endpoint access the data in its new location without changing how existing applications work. You continue to access, configure, and tune each database using familiar open source tools and existing application connections.&nbsp;To learn more about database cluster groups capabilities and architecture, you can refer to our blog here. 
Database cluster groups are available in preview for Aurora PostgreSQL version 19.0 in the Amazon RDS Database Preview Environment in the US East (Ohio) Region. Database cluster groups are also available in preview for Aurora MySQL. There is no additional charge for database cluster groups during preview, and enrolled database clusters continue to be billed at standard Aurora rates. 
To learn more, see database cluster groups for Aurora. Get started with database cluster groups using the Amazon RDS console, AWS CLI, or AWS SDK.

## 핵심 요약

요약 미지원
