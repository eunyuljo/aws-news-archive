---
title: "Amazon Location Service increases default quotas for Routes, Places, and Maps APIs"
date: "2026-12-12"
service: "General"
link: "https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-location-service-api-default-quota-increase/"
tags: ["General", "2026", "new-region", "performance"]
nav_exclude: true
---

# Amazon Location Service increases default quotas for Routes, Places, and Maps APIs

**날짜:** 2026년 12월 12일
**서비스:** General
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-location-service-api-default-quota-increase/

## 내용

Amazon Location Service now has higher default service quotas for nine Routes, Places, and Maps APIs, with default request rates up to 20 times higher than before. These are the APIs for which customers most often request quota increases. 
Amazon Location Service is a fully managed service that lets developers add features such as maps, places, routes, geofences, and trackers to their applications. With today's increase, customers running high-throughput workloads such as fleet dispatch, route planning, address geocoding, and map display can scale without first requesting a quota increase, reducing friction when they are onboard new workloads or grow existing ones. 
The new default quotas are: 
 
 Routes: The Enhanced CalculateRoutes and CalculateRouteMatrix APIs now default to 100 requests per second (previously 20 and 5). The previous version CalculateRoute and CalculateRouteMatrix APIs now default to 50 requests per second (previously 10 and 5).  
 
 
 Places: The Enhanced Geocode and ReverseGeocode APIs now default to 200 requests per second (previously 100), as does the SearchPlaceIndexForPosition API.  
 
 
 Maps: The Enhanced GetTile API now defaults to 5,000 requests per second (previously 2,000), and the Enhanced GetStaticMap API now defaults to 500 requests per second (previously 50).  
 
The new default quotas apply automatically. To go beyond them, request an increase in the Service Quotas console. To learn more, see the Amazon Location Service endpoints and quotas documentation and the Amazon Location Service Developer Guide. 
The higher default quotas apply in all AWS Regions where Amazon Location Service is available.

## 핵심 요약

요약 미지원
