---
title: "AWS Organizations introduces one-time passcode verification for accepting account invitations"
date: "2026-12-09"
service: "IAM"
link: "https://aws.amazon.com/about-aws/whats-new/2026/12/aws-orgs-one-time-passcode-verification/"
tags: ["IAM", "2026", "GA", "new-region", "security"]
nav_exclude: true
---

# AWS Organizations introduces one-time passcode verification for accepting account invitations

**날짜:** 2026년 12월 09일
**서비스:** IAM
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/12/aws-orgs-one-time-passcode-verification/

## 내용

AWS Organizations now supports one-time passcode (OTP) verification for accepting account invitations. With OTP verification, an account joins an organization only after someone with access to the account's primary email address approves the invitation. This helps protect your accounts from unauthorized transfers between organizations. 
Previously, any IAM principal in an invited account with the organizations:AcceptHandshake permission could accept an invitation on its own. With this launch, when an invitation requires an OTP verification, AWS Organizations sends an OTP to the invited account's primary (root user) email address, and the invitee must enter it in the AWS Management Console or via the AcceptHandshake API to complete the transfer. When an OTP is required, an IAM permission alone is not sufficient to accept the invitation; the account owner's email acts as an out-of-band second factor. This is especially valuable for customers securely managing large, multi-account estates and for account migrations between organizations. 
This feature is available in the US East (N. Virginia) Region. To learn more, see Accepting or declining account invitations with AWS Organizations and AWS Organizations adds one-time passcode verification to organization invitations.

## 핵심 요약

요약 미지원
