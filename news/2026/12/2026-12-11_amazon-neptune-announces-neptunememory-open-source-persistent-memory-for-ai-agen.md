---
title: "Amazon Neptune announces NeptuneMemory, open source persistent memory for AI agents"
date: "2026-12-11"
service: "Neptune"
link: "https://aws.amazon.com/about-aws/whats-new/2026/12/neptunememory-amazon-neptune/"
tags: ["Neptune", "2026", "ai-ml"]
nav_exclude: true
---

# Amazon Neptune announces NeptuneMemory, open source persistent memory for AI agents

**날짜:** 2026년 12월 11일
**서비스:** Neptune
**링크:** https://aws.amazon.com/about-aws/whats-new/2026/12/neptunememory-amazon-neptune/

## 내용

Today we are announcing the release of NeptuneMemory, an open source, graph-based memory system that gives AI agents long-term memory across sessions, teams, and projects. Most agents start every session from nothing. They repeat mistakes, lose the reasons behind decisions, and cannot share what they learned. NeptuneMemory keeps that knowledge in a shared context graph on Amazon Neptune Analytics, so every agent starts with what the team already knows, without managing memory files and copying them between projects and tools. 
NeptuneMemory is a Model Context Protocol (MCP) server that works with Kiro CLI, Claude Code, Codex, Cursor, and any other MCP-compatible harness, so memory is not tied to one tool. Several people and several agents can share the same memory, each picking up where another left off. Every turn is captured and the current project's rules are added to each prompt, so agents follow team conventions without being reminded. 
The graph keeps decisions with their reasoning and evidence, the rules that came from them, and procedures that agents rate after use, so the best ones rise to the top. Agents search it by meaning and follow its links to related knowledge.&nbsp;&nbsp;In internal testing, graph-based retrieval and injection used up to 80 times fewer context tokens than loading the same knowledge from markdown files. 
NeptuneMemory runs in your own AWS account, on a provisioned Neptune Analytics graph for teams with continuous, heavy use, or on Neptune Graph Sessions for individuals and teams with lighter or occasional use, which scale to zero when idle. It is available on GitHub under the Apache 2.0 license;&nbsp;you pay only for the Neptune Analytics resources it uses." 
To get started, ask your coding agent: "Set up NeptuneMemory for me using the NeptuneMemory get-started skill." The skill chooses the right graph type for you or your team and connects your agents to it.

## 핵심 요약

요약 미지원
