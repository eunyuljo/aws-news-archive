---
title: "Amazon RDS Blue/Green Deployments now support changing database encryption with minimal downtime"
date: "2026-12-30"
service: "RDS"
link: "https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-rds-blue-green-encryption-changes/"
tags: ["RDS", "2026", "new-region", "security"]
nav_exclude: true
---

# Amazon RDS Blue/Green Deployments now support changing database encryption with minimal downtime

**날짜:** 2026년 12월 30일
**서비스:** RDS
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-rds-blue-green-encryption-changes/

## 내용

Amazon Relational Database Service (Amazon RDS) Blue/Green Deployments now support encrypting the green environment with a different AWS Key Management Service (KMS) key than the blue environment. You can use this to encrypt an unencrypted database with an AWS managed key or a customer managed key, or to change an encrypted database from one KMS key to another. 
Previously, changing the encryption configuration of a production database meant taking a snapshot and restoring it with a different KMS key, which required extended downtime and manual coordination. Now you can create a Blue/Green deployment with your target KMS key, let the green environment stay in sync with the blue environment through replication, and switch over with minimal downtime. 
This feature is available for Amazon Aurora MySQL-Compatible Edition, Amazon Aurora PostgreSQL-Compatible Edition, Amazon RDS for MySQL, Amazon RDS for PostgreSQL, and Amazon RDS for MariaDB in all AWS Regions. To get started, use the AWS Management Console, AWS CLI, or AWS SDKs. Learn more about Amazon RDS Blue/Green Deployments and the supported engine versions in the Amazon RDS User Guide.

## 핵심 요약

요약 미지원
