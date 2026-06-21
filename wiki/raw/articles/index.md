---
okf_version: "0.1"
type: index
title: Raw Articles
description: 原始网页文章
timestamp: 2026-06-20T00:00:00Z
---

# Raw Articles

原始网页文章存储目录。每篇文章需包含原始 URL 和抓取时间。

## 内容

- [Hermes Agent 官方文档](20260620-hermes-agent-docs.md) - 有记忆的开源 AI 智能体

## 来源规范

- 每篇文章保存为 `raw/articles/<YYYYMMDD>-<title>.md`（日期格式如 20260501）
- frontmatter 中 `resource` 字段填原始 URL
- frontmatter 中 `type` 为 `article`
