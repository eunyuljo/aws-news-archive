---
title: "Amazon RDS for SQL Server and Oracle now support cross-Region automated backups on additional storage volumes"
date: "2026-12-12"
service: "RDS"
link: "https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-rds-additional-storage-volumes-cross-region-automated-backup/"
tags: ["RDS", "2026", "new-region"]
nav_exclude: true
---

# Amazon RDS for SQL Server and Oracle now support cross-Region automated backups on additional storage volumes

**날짜:** 2026년 12월 12일
**서비스:** RDS
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-rds-additional-storage-volumes-cross-region-automated-backup/

## 내용

Amazon RDS for SQL Server and Amazon RDS for Oracle now support cross-Region automated backups for DB instances that use additional storage volumes. Cross-Region automated backups provide an additional mechanism for disaster recovery on Amazon RDS databases. 
Additional storage volumes allow you to add up to three additional volumes to increase your storage capacity up to 256 TiB. With cross-Region automated backup, you set up backup replication between your source and target AWS Region with a few steps. RDS then copies your automated snapshots and transaction logs to the target Region as soon as they are ready, so there is no copy process for you to manage. As transaction logs are uploaded to the target AWS Region frequently, you can achieve a Recovery Point Objective (RPO) of within the last few minutes. In the event of a disaster such as a source Region failure, you can perform a point-in-time-restore within minutes and recover the instance in the target Region with minimal data loss. 
This feature is available for Amazon RDS for SQL Server and Amazon RDS for Oracle in all commercial AWS Regions and the AWS GovCloud (US) Regions where cross-Region automated backup is supported. To learn more on how to set up cross-Region automated backup as well as supported Region pairs, please visit the Amazon RDS user guide.&nbsp;

## 핵심 요약

요약 미지원
