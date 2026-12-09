---
title: "Amazon Aurora now supports PostgreSQL 19.0 in the Amazon RDS Database Preview Environment"
date: "2026-12-09"
service: "RDS"
link: "https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-aurora-postgresql-19-rds-database-preview/"
tags: ["RDS", "2026", "preview", "price-reduction", "new-region", "security"]
nav_exclude: true
---

# Amazon Aurora now supports PostgreSQL 19.0 in the Amazon RDS Database Preview Environment

**날짜:** 2026년 12월 09일
**서비스:** RDS
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-aurora-postgresql-19-rds-database-preview/

## 내용

Starting today, Amazon Aurora PostgreSQL-Compatible Edition 19.0 is available in the Amazon RDS Database Preview Environment, allowing you to evaluate PostgreSQL 19.0 on Amazon Aurora PostgreSQL-Compatible Edition. This preview supports the open-source pg_textsearch extension and data groups. The pg_textsearch extension brings BM25 full-text ranking to Aurora PostgreSQL, so you can combine BM25 keyword relevance with pgvector semantic similarity in SQL to build hybrid search for applications such as retrieval-augmented generation (RAG), where queries often contain exact terms like product codes or names. Data groups simplify multi-tenancy by letting you encrypt each tenant’s data with its own AWS KMS key, restore it independently, and move it to a different cluster in seconds without application changes. 
PostgreSQL 19.0 introduces the REPACK command, which unifies and replaces VACUUM FULL and CLUSTER, so you can rebuild a bloated table using REPACK (CONCURRENTLY) without blocking reads or writes. Autovacuum can now vacuum a&nbsp;table’s indexes in parallel and prioritizes tables using a scoring system, exposed in the new pg_stat_autovacuum_scores view, so routine maintenance scales better on large databases. The new pg_plan_advice and pg_stash_advice modules let you guide query planner decisions. Refer to the PostgreSQL community announcement for more details. 
Amazon RDS Database Preview Environment DB clusters are retained for a maximum period of 60 days and are automatically deleted after the retention period, along with their backups and snapshots. A snapshot created in the Preview Environment cannot be copied to a production environment. You can use the PostgreSQL dump and load functionality to import or export your databases from the Preview Environment. Amazon RDS Database Preview Environment DB clusters are priced as per the pricing in the US East (Ohio) Region.

## 핵심 요약

요약 미지원
