---
okf_version: "0.1"
type: index
title: Queries
description: 有价值的问题与答案
timestamp: 2026-06-20T00:00:00Z
---

# Queries

问题与答案目录。有价值的问题及其解答，值得沉淀。

## 用途

- 常见问题解答
- 研究问题记录
- 决策过程文档

## 命名规范

- 文件名: `<YYYYMMDD>-<question-slug>.md`（日期格式如 20260501）
- frontmatter `type` 为 `query`

## 示例

```yaml
---
type: query
title: 为什么 Transformer 需要 LayerNorm？
description: 解释 LayerNorm 在 Transformer 中的作用
tags: [transformer, normalization, question]
timestamp: 2026-06-20T00:00:00Z
sources:
  - https://arxiv.org/abs/2002.04745
---

# 问题

为什么 Transformer 需要 LayerNorm？

# 答案

...

# 相关概念

- [[transformer-architecture]]
- [[normalization-methods]]
```
