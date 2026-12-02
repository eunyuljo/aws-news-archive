---
title: "AWS announces preview of AWS Credential Daemon for on-host credentials management"
date: "2026-12-02"
service: "Lex"
link: "https://aws.amazon.com/about-aws/whats-new/2026/12/aws-credential-daemon/"
tags: ["Lex", "2026", "preview", "security", "ai-ml"]
nav_exclude: true
---

# AWS announces preview of AWS Credential Daemon for on-host credentials management

**날짜:** 2026년 12월 02일
**서비스:** Lex
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/12/aws-credential-daemon/

## 내용

AWS announces the preview of AWS Credential Daemon (credsd), a new open-source local credential manager that securely seals AWS credentials and third-party secrets under a hardware-backed key in your machine's keystore instead of writing them to plaintext files on disk. With this release, the AWS CLI (in preview) can now securely store your credentials in the daemon, refreshing sessions in the background and vending temporary security credentials on demand without requiring application code changes. You can also integrate AWS Credential Daemon directly with your own local tools and AI agents, or pair it with Strands Box to retrieve credentials by name, including third-party secrets, so they are never placed in a sandboxed agent's environment. 
AWS Credential Daemon helps improve security posture and operational efficiency by centralizing credential retrieval logic and reducing the risk of credential exposure. The tool removes plaintext credentials from disk, isolating credential access at the caller level, applying inline scope-down policies so agents and tools receive only short-lived, least-privilege credentials, and providing a local audit log of every credential issuance. The tool also eliminates the need for manual credential rotation processes, reducing operational complexity for customers running hybrid and multi-cloud environments. 
AWS Credential Daemon is available in preview on macOS and Linux as signed release packages (installed directly through the AWS CLI or standalone) and as open-source code under the Apache 2.0 license. To learn more about AWS Credential Daemon and get started, visit the project repository on GitHub. For more information about AWS security best practices, see the AWS CLI documentation.

## 핵심 요약

요약 미지원
