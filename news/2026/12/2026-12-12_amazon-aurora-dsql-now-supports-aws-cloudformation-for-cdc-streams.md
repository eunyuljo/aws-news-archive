---
title: "Amazon Aurora DSQL now supports AWS CloudFormation for CDC streams"
date: "2026-12-12"
service: "CloudFormation"
link: "https://aws.amazon.com/about-aws/whats-new/2026/12/aurora-dsql-cloudformation-cdc-streams/"
tags: ["CloudFormation", "2026", "new-region", "security"]
nav_exclude: true
---

# Amazon Aurora DSQL now supports AWS CloudFormation for CDC streams

**날짜:** 2026년 12월 12일
**서비스:** CloudFormation
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/12/aurora-dsql-cloudformation-cdc-streams/

## 내용

Amazon Aurora DSQL now supports AWS CloudFormation for change data capture (CDC) streams. With the new AWS::DSQL::Stream resource, you can manage CDC streams as code, in the same stack as your cluster and its Kinesis target. 
A CDC stream delivers committed changes to a Kinesis data stream in your account, as one JSON record for each row with a net change. Using a CloudFormation template, you can pass the Aurora DSQL stream ARN and ID to other resources or stack outputs. You can update a stream's tags in place, and on a multi-Region cluster, a single stream in any one Region captures the changes committed in every Region of the cluster. The Aurora DSQL User Guide includes an example template that creates the Kinesis data stream, the IAM role, and the CDC stream for an existing cluster. 
CloudFormation support for CDC streams is available in all AWS Regions where Aurora DSQL is available. Standard Aurora DSQL and Amazon Kinesis Data Streams charges apply. To learn more, see Configuring Aurora DSQL CDC streams using AWS CloudFormation in the Aurora DSQL User Guide and AWS::DSQL::Stream in the AWS CloudFormation Template Reference.

## 핵심 요약

요약 미지원
