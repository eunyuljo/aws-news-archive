---
title: "AWS HealthOmics now supports up to 60K run parameters"
date: "2026-12-07"
service: "S3"
link: "https://aws.amazon.com/about-aws/whats-new/2026/12/aws-healthomics-run-parameters-by-reference/"
tags: ["S3", "2026", "GA", "new-region"]
nav_exclude: true
---

# AWS HealthOmics now supports up to 60K run parameters

**날짜:** 2026년 12월 07일
**서비스:** S3
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/12/aws-healthomics-run-parameters-by-reference/

## 내용

AWS HealthOmics now supports specifying run parameters by reference using a JSON file stored in Amazon S3, enabling you to start runs with up to 60,000 Amazon S3 URIs and 100 MiB in total. This lets you process large cohorts and population-scale studies in a single run, without splitting inputs across multiple runs or restructuring your workflow. AWS HealthOmics is a HIPAA-eligible service that helps healthcare and life sciences customers accelerate scientific breakthroughs at scale with fully managed bioinformatics workflows. 
Inline run parameters are limited to 256 KB, which constrains runs that list hundreds or thousands of input files. With this launch, you can store your parameters in a JSON file in Amazon S3 and reference that file when you start a run. A parameters file can reference up to 60,000 Amazon S3 URIs across up to 100 buckets and works with Nextflow, WDL, and CWL workflows. HealthOmics validates the file before any tasks start, so you can catch input errors early and avoid wasted compute. 
Run parameters by reference is now available in all regions where AWS HealthOmics is available: US East (N. Virginia, Ohio), US West (Oregon), Europe (Frankfurt, Ireland, London), Israel (Tel Aviv), and Asia Pacific (Singapore, Seoul, Tokyo). To get started, see Specify run parameters by reference in the AWS HealthOmics User Guide.

## 핵심 요약

요약 미지원
