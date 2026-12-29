---
title: "AWS IoT Core now supports P-384 server certificates for custom domains"
date: "2026-12-29"
service: "Config"
link: "https://aws.amazon.com/about-aws/whats-new/2026/12/aws-iot-core-p384-custom-domain/"
tags: ["Config", "2026", "price-reduction", "new-region", "security"]
nav_exclude: true
---

# AWS IoT Core now supports P-384 server certificates for custom domains

**날짜:** 2026년 12월 29일
**서비스:** Config
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/12/aws-iot-core-p384-custom-domain/

## 내용

AWS IoT Core now supports server certificates that use the Elliptic Curve Digital Signature Algorithm (ECDSA) P-384 keys for custom domains. With custom domains, your devices connect to AWS IoT Core through a domain name you own, using a server certificate you provide. P-384 certificates improve the security posture of your custom domains, helping you better protect device connections and meet security and compliance requirements that call for P-384. 
When your devices or other clients connect to an AWS IoT Core endpoint over TLS, AWS IoT Core presents a certificate chain that the devices use to verify that they're communicating with AWS IoT Core and not a server impersonating it. Until now, custom domains have accepted server certificates with RSA 2048 and ECDSA P-256 keys, which provide 112-bit and 128-bit security strength respectively. The newly added P-384 certificates offer 192-bit security strength for stronger protection of your device connections. 
You can get started by creating a domain configuration with an ECDSA P-384 certificate from AWS Certificate Manager (ACM). Before you switch, confirm that the TLS libraries on your devices support P-384. Support for P-384 server certificates for custom domains is available in all AWS Regions where AWS IoT Core is available, at no additional cost. To learn more, see Creating and configuring customer managed domains in the AWS IoT Core Developer Guide.

## 핵심 요약

요약 미지원
