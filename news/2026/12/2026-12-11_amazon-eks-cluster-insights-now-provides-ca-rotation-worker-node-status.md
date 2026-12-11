---
title: "Amazon EKS Cluster Insights now provides CA rotation worker node status"
date: "2026-12-11"
service: "EKS"
link: "https://aws.amazon.com/about-aws/whats-new/2026/12/eks-cluster-insights-ca-rotation-status/"
tags: ["EKS", "2026", "price-reduction", "new-region"]
nav_exclude: true
---

# Amazon EKS Cluster Insights now provides CA rotation worker node status

**날짜:** 2026년 12월 11일
**서비스:** EKS
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/12/eks-cluster-insights-ca-rotation-status/

## 내용

Amazon Elastic Kubernetes Service (Amazon EKS) now includes a cluster insight that shows whether your worker nodes are ready for a certificate authority (CA) rotation. Cluster Insights automatically scans your Amazon EKS clusters for issues that can affect operations and upgrades. The new insight helps platform teams keep worker nodes connected during a cluster CA rotation.
Worker nodes that don't trust the successor CA lose connectivity to the cluster when it is activated. AWS automatically updates Amazon EKS Auto Mode and AWS Fargate worker nodes so they stay connected, while you update the nodes you manage, such as managed node groups. The insight appears automatically when a CA rotation on your cluster requires action, and it shows the readiness status of each worker node, along with the activation date and a recommended next step.
The CA rotation worker node status insight is available in the Amazon EKS console and API at no additional cost, and there is nothing to enable. It is available in all AWS Regions where Amazon EKS CA rotation is available. To learn more, see Rotate the EKS cluster certificate authority (CA) and the cluster insights documentation.

## 핵심 요약

요약 미지원
