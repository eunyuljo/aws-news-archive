---
title: "AWS HealthOmics introduces custom S3 prefixes for run outputs"
date: "2026-12-07"
service: "S3"
link: "https://aws.amazon.com/about-aws/whats-new/2026/12/aws-healthomics-custom-output-prefixes/"
tags: ["S3", "2026", "new-region"]
nav_exclude: true
---

# AWS HealthOmics introduces custom S3 prefixes for run outputs

**날짜:** 2026년 12월 07일
**서비스:** S3
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/12/aws-healthomics-custom-output-prefixes/

## 내용

Today, AWS HealthOmics adds custom output prefixes, giving you control over where run outputs land in Amazon S3. This simplifies integration of run outputs into downstream systems, eliminating the need to move files after a run completes. AWS HealthOmics is a HIPAA-eligible service that helps healthcare and life sciences customers accelerate scientific breakthroughs at scale with fully managed bioinformatics workflows. 
By default, HealthOmics organizes run outputs under additional prefixes, including a run identifier, within the Amazon S3 output URI you specify when you start a run. This prevents runs that share the same output URI from overwtiting one another.'s outputs. With custom output prefixes, you can choose to omit these default prefixes, so outputs land exactly where your pipelines and analysis tools expect them.&nbsp; 
Custom output prefixes is available across all three supported workflow languages: Nextflow, WDL, and CWL and in all AWS Regions where AWS HealthOmics is available: US East (N. Virginia, Ohio), US West (Oregon), Europe (Frankfurt, Ireland, London), Israel (Tel Aviv), and Asia Pacific (Singapore, Seoul, Tokyo). To learn more, visit the AWS HealthOmics run outputs documentation.

## 핵심 요약

요약 미지원
