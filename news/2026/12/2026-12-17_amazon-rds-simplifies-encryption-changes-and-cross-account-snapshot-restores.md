---
title: "Amazon RDS simplifies encryption changes and cross-account snapshot restores"
date: "2026-12-17"
service: "RDS"
link: "https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-rds-simplifies-encryption-changes-cross-account-snapshot-restores/"
tags: ["RDS", "2026", "price-reduction", "new-region", "security"]
nav_exclude: true
---

# Amazon RDS simplifies encryption changes and cross-account snapshot restores

**날짜:** 2026년 12월 17일
**서비스:** RDS
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-rds-simplifies-encryption-changes-cross-account-snapshot-restores/

## 내용

Amazon RDS now supports encrypting an unencrypted DB instance, or changing the AWS KMS key of an encrypted one, when you restore from a DB snapshot, restore to a point in time, or create a read replica. Separately, you can now restore a DB instance directly from an encrypted DB snapshot that another AWS account shared with you. 
Previously, you could turn on storage encryption only when you created a DB instance, so changing it meant taking a snapshot, copying the snapshot with a new key, and restoring the copy. Now you pass KmsKeyId to RestoreDBInstanceFromDBSnapshot, RestoreDBInstanceToPointInTime, or CreateDBInstanceReadReplica to encrypt an unencrypted source or move an encrypted instance to a different KMS key. For minimal downtime, set TargetKmsKeyId in a blue/green deployment to build the green environment with the new key, then switch over. 
For cross-account DB snapshot restores, you previously had to copy the shared encrypted snapshot into the target account and then restore the copy. You can now restore it directly in the target account, which removes the copy step, its storage cost, and the leftover snapshot, and shortens total restore time. The snapshot must be a manual snapshot encrypted with a customer managed key, and the source account must grant you access to that key. 
These capabilities are available for all Amazon RDS database engines in all commercial AWS Regions and the AWS GovCloud (US) Regions. To get started, use the Amazon RDS console, AWS Command Line Interface (CLI), or AWS SDKs. To learn more, see Encrypting Amazon RDS resources and Restoring from a DB snapshot in the Amazon RDS User Guide.

## 핵심 요약

요약 미지원
