---
title: "Amazon Transcribe Turbo: more accurate transcripts and natural turn-taking for voice agents, now in public preview"
date: "2026-11-26"
service: "Config"
link: "https://aws.amazon.com/about-aws/whats-new/2026/11/transcribe-turbo-preview/"
tags: ["Config", "2026", "GA", "preview", "new-region"]
nav_exclude: true
---

# Amazon Transcribe Turbo: more accurate transcripts and natural turn-taking for voice agents, now in public preview

**날짜:** 2026년 11월 26일
**서비스:** Config
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/11/transcribe-turbo-preview/

## 내용

Amazon Transcribe Turbo, our next-generation speech-to-text model, is now in public preview in US East (Ohio) for batch and streaming. Turbo improves accuracy, supports custom vocabulary, and formats numbers, dates, currency, phone numbers and addresses following each locale's conventions. 
 
 Streaming: English, Portuguese, French, Italian, German and Spanish supported. Word Error Rate (WER) drops ~14% relative in English and 11% relative in the other languages versus the current production model, and formatting accuracy improves by more than 20 points.  
 Batch: English Turbo is generally available in most AWS Regions. Portuguese, French, Italian, German, Spanish, Chinese, Japanese, Korean and Arabic are now in preview, with ~16% lower word error rate.  
 
The base model needs no API, code, or SDK changes. 
Turbo streaming also adds two new features for voice agents in English at launch and for other languages by the end of December 2026. 
Semantic turn-taking detects when a caller is done speaking from what they said and their prosody in speech, not silence alone. It won't cut callers off mid-sentence ("I'd like to transfer… $250 to savings") or make short answers like "yes", "no" wait on silence timeouts. It responds in about 615 ms with a 5% interruption rate, and you can tune it. 
Runtime ASR hints give your agent context at every turn. Unlike static custom vocabulary, set once per session, hints enable your client application to send menu options, expected names and the expected entity type (date, phone number, currency) before each turn. On English customer service data, hints raise menu-routing accuracy from 87% to 97%. 
Both features come at no additional charge. To try them, turn on EndOfTurnDetection and send hints in a ConfigureEvent. 
Learn more in the Builder Center blog and the sample voice agent on GitHub.

## 핵심 요약

요약 미지원
