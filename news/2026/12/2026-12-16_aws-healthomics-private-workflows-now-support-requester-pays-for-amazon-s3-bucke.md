---
title: "AWS HealthOmics private workflows now support Requester Pays for Amazon S3 buckets"
date: "2026-12-16"
service: "S3"
link: "https://aws.amazon.com/about-aws/whats-new/2026/12/aws-healthomics-s3-requester-pays/"
tags: ["S3", "2026", "GA", "new-region"]
nav_exclude: true
---

# AWS HealthOmics private workflows now support Requester Pays for Amazon S3 buckets

**날짜:** 2026년 12월 16일
**서비스:** S3
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/12/aws-healthomics-s3-requester-pays/

## 내용

AWS HealthOmics now supports reading run inputs from Amazon S3 buckets that use a Requester Pays configuration, removing the need to copy shared genomics datasets into your own S3 buckets prior to your runs. AWS HealthOmics is a HIPAA-eligible service that helps healthcare and life sciences customers accelerate scientific breakthroughs with fully managed bioinformatics workflows. 
Data providers, research consortia, and sequencing partners often share large datasets in Requester Pays buckets, where the account that reads the data pays the request and data transfer charges. With this launch, HealthOmics now reads inputs directly from Requester Pays buckets, and you can now optionally enable Requester Pays when you start a run. Requester Pays is turned off by default and is set for each run, so you decide which runs can incur these charges. When data is read from a Requestor Pays bucket, standard S3 request and data transfer charges apply. There are no additional AWS HealthOmics charges to access a Requester Pays S3 bucket. 
S3 Requester Pays support for runs is now available in all AWS HealthOmics Regions: US East (N. Virginia, Ohio), US West (Oregon), Europe (Frankfurt, Ireland, London), Asia Pacific (Singapore, Seoul, Tokyo), and Israel (Tel Aviv). To learn more, visit the HealthOmics S3 Requester Pays documentation.

## 핵심 요약

요약 미지원
