---
type: meta
title: Agent Instructions
description: AI Agent 操作指南
tags: [meta, agent, hermes-agent, openclaw]
timestamp: 2026-06-20T00:00:00Z
---

# Agent Instructions

本文件为 AI Agent 提供操作指南。

## 知识摄入流程

### 1. 原始资料摄入

当用户提供文章、论文或文档时：

1. 抓取原文内容
2. 保存至 `raw/articles/`、`raw/papers/`、`raw/assets/` 或 `raw/transcripts/`
3. 分析内容，提取关键实体和概念
4. 在 `entities/` 和 `concepts/` 创建对应页面
5. 使用 `[[wikilinks]]` 建立双向链接（至少 2 个）
6. 更新 `index.md` 相关章节
7. 在 `log.md` 追加变更记录

### 2. 页面创建规范

```markdown
---
type: <类型>                # 必填: entity, concept, comparison, query
title: <标题>               # 推荐
description: <一句话摘要>    # 推荐
tags: [tag1, tag2]         # 推荐
timestamp: <ISO 8601>      # 必填
created: <ISO 8601>        # 必填
updated: <ISO 8601>        # 必填
sources:                   # 参考来源
  - <URL>
---

# <标题>

正文内容，使用 [[wikilinks]] 链接到其他页面。
```

### 3. 查重与更新

- 创建新页面前，先搜索 `index.md` 确认不重复
- 更新现有页面时，更新 `updated` 时间戳
- 保持至少 2 个出站链接

### 4. Lint 检查

定期运行健康检查：

- 检查孤立页面（无入链）
- 检查断链（链接目标不存在）
- 检查过时内容（超过 6 个月未更新）
- 检查 frontmatter 完整性

### 5. 示例对话

**用户**: "帮我把 https://example.com/article 摄入 wiki"

**Agent**:
```
我将执行以下步骤：
1. 抓取文章内容
2. 分析关键实体：[Entity A], [Concept B]
3. 创建 raw/articles/YYYYMMDD-example-article.md
4. 创建 entities/entity-a.md
5. 创建 concepts/concept-b.md
6. 建立链接
7. 更新 index.md
8. 记录 log.md
是否继续？
```
