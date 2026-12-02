---
title: "AWS Transform now supports EBS Adaptive Volumes"
date: "2026-12-02"
service: "EBS"
link: "https://aws.amazon.com/about-aws/whats-new/2026/11/aws-transform-ebs-adaptive-volumes/"
tags: ["EBS", "2026", "new-region"]
nav_exclude: true
---

# AWS Transform now supports EBS Adaptive Volumes

**날짜:** 2026년 12월 02일
**서비스:** EBS
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/11/aws-transform-ebs-adaptive-volumes/

## 내용

AWS Transform now supports EBS Adaptive Volumes (gp3a and io2a), which charge you for the storage you use, not for what you provision, from your first day in AWS. When you migrate from thin-provisioned storage on premises, you see expected savings before you migrate, get a recommendation per volume you review and approve, and workloads land on the new volume types as part of the migration.
On premises, you size disks well ahead of actual use and rely on thin provisioning, so you consume only the storage you write. In VMware, a VM with a 500 GB thin disk holding 180 GB of data consumes 180 GB on the datastore, so you can provision the same datastore capacity across many servers. With EBS Adaptive Volumes, you keep that model on AWS. You pay for the 180 GB you use, not for the 500 GB including empty disk space. During migration, AWS Transform identifies the servers with the largest savings and migrates the data directly to EBS Adaptive Volumes, with no extra step needed after cutover.
This capability is available in commercial and GovCloud AWS Regions.
To get started, visit AWS Transform for migrations.

## 핵심 요약

요약 미지원
