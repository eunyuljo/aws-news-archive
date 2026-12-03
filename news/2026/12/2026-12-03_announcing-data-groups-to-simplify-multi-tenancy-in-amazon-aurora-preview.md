---
title: "Announcing data groups to simplify multi-tenancy in Amazon Aurora (Preview)"
date: "2026-12-03"
service: "RDS"
link: "https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-aurora-data-groups/"
tags: ["RDS", "2026", "preview", "price-reduction", "new-region", "security"]
nav_exclude: true
---

# Announcing data groups to simplify multi-tenancy in Amazon Aurora (Preview)

**날짜:** 2026년 12월 03일
**서비스:** RDS
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-aurora-data-groups/

## 내용

Today, AWS announces the preview of data groups for Amazon Aurora PostgreSQL, giving multi-tenant application developers control over individual tenants' data within a shared Aurora cluster. Data groups make multi-tenant architectures easier to manage and more cost-efficient to run on shared clusters. Each tenant, represented as a data group, can now be encrypted with its own AWS KMS key, restored from a backup independently, and moved between clusters within seconds, with no application changes. 
Traditionally, developers building multi-tenant applications had to choose between a dedicated database cluster per tenant for individual control, which raises cost and operational burden, or a shared cluster that lowers cost but gives up per-tenant flexibility. With data groups, you no longer have to choose up front. Each tenant is managed independently within a shared cluster, so you keep per-tenant control while sharing infrastructure. &nbsp;As needs evolve, you can move a tenant to a different cluster in seconds regardless of data size, enabling you to give a fast-growing tenant its own dedicated cluster, consolidate underutilized clusters as workloads shrink, or rebalance tenants to resolve noisy-neighbor contention, without building custom tooling. You can also restore a single data group on its own, for instance to recover from human error, without restoring the entire cluster. 
You can use data groups with Amazon Aurora PostgreSQL version 19 beta 4 in the Amazon RDS Database Preview environment in the US East (Ohio) Region through the Amazon RDS console, AWS CLI, and Amazon RDS API. To learn more, see the user guide.&nbsp;

## 핵심 요약

요약 미지원
