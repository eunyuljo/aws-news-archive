---
title: "AWS Quick adds identity-aware access via 3LO for Snowflake and Databricks structured data sources"
date: "2026-11-25"
service: "RDS"
link: "https://aws.amazon.com/about-aws/whats-new/2026/11/aws-quick-snowflake-databricks-3lo-end-user-permissions/"
tags: ["RDS", "2026", "new-region"]
nav_exclude: true
---

# AWS Quick adds identity-aware access via 3LO for Snowflake and Databricks structured data sources

**날짜:** 2026년 11월 25일
**서비스:** RDS
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/11/aws-quick-snowflake-databricks-3lo-end-user-permissions/

## 내용

AWS Quick now supports three-legged OAuth (3LO) with end-user permissions for Snowflake and Databricks.&nbsp;When end users in AWS Quick consume Chat, interactive dashboards, or Apps, queries run using their own Snowflake or Databricks identity. Governance policies configured in Snowflake or Databricks Unity Catalog, including applicable row- and column-level controls and access to tables and views, are enforced by the source platform without requiring teams to recreate those policies in Quick. 
To get started, an administrator adds an OAuth client application in Quick account settings. Data curators then create a Snowflake or Databricks data source, choose 3LO, and turn on trusted identity propagation so each user's identity is passed to the source. End-user permissions through 3LO are supported only for DirectQuery datasets. 
This feature is available in Quick regions here. To learn more, see Using Snowflake with AWS Quick and Setting up identity enforcement with Databricks 3LO.

## 핵심 요약

요약 미지원
