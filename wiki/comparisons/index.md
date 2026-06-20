---
okf_version: "0.1"
type: index
title: Comparisons
description: 对比分析页
timestamp: 2026-06-20T00:00:00Z
---

# Comparisons

对比分析页目录。用于对比多个实体或概念。

## 内容

- [Hermes Agent vs OpenClaw](hermes-agent-vs-openclaw.md) - 两大开源 AI 智能体对比

## 用途

- 产品对比: `openai-vs-anthropic.md`
- 技术对比: `transformer-vs-mamba.md`
- 方案对比: `postgres-vs-mongodb.md`

## 命名规范

- 文件名: `<a>-vs-<b>.md`
- frontmatter `type` 为 `comparison`

## 模板

```yaml
---
type: comparison
title: A vs B
description: A 与 B 的对比分析
tags: [comparison, a, b]
timestamp: 2026-06-20T00:00:00Z
---

# 概览

[A](../entities/a.md) 与 [B](../entities/b.md) 的核心差异...

# 对比维度

| 维度 | A | B |
|---|---|---|
| 性能 | ... | ... |
| 成本 | ... | ... |

# 结论

...
```
