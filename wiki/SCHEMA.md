---
okf_version: "0.1"
type: Schema
title: LLMWiki Schema
description: 领域定义、规范、标签体系
tags: [schema, wiki, knowledge-base]
timestamp: 2026-06-20T00:00:00Z
---

# Tag Taxonomy

## 按类型分类

### 实体类型 (Entities)
- `person` - 人物
- `company` - 公司
- `product` - 产品
- `project` - 项目
- `event` - 事件

### 概念类型 (Concepts)
- `concept` - 通用概念
- `technology` - 技术
- `theory` - 理论
- `method` - 方法论
- `framework` - 框架

### 比较类型 (Comparisons)
- `comparison` - 对比分析
- `benchmark` - 基准测试

### 资源类型 (Raw)
- `article` - 文章
- `paper` - 论文
- `asset` - 资源
- `transcript` - 访谈/会议记录

### 元类型 (Meta)
- `query` - 有价值的问题与答案
- `timeline` - 时间线
- `controversy` - 争议
- `prediction` - 预测

## 按领域分类

### AI / Machine Learning
- `llm`, `model`, `architecture`, `training`, `finetuning`, `inference`, `alignment`
- `agent`, `tool`, `mcp`, `prompt-engineering`

### 技术
- `programming`, `api`, `database`, `infrastructure`, `security`

### 业务
- `startup`, `investment`, `product`, `go-to-market`

---

# 页面规范

## Frontmatter 必需字段

```yaml
---
type: <类型>                # 必填
title: <标题>               # 推荐
description: <一句话摘要>    # 推荐
tags: [<标签>]              # 推荐
timestamp: <ISO 8601>      # 推荐
sources: [<来源链接>]       # 推荐
created: <ISO 8601>        # Obsidian 推荐
updated: <ISO 8601>        # Obsidian 推荐
---
```

## 链接规范

- 使用 `[[wikilinks]]` 进行双向链接
- 每个页面**至少 2 个出站链接**
- 外部链接使用标准 `[text](url)` 格式

## 命名规范

- 文件名使用 kebab-case: `mixture-of-experts.md`
- 实体页以实体名称命名: `openai.md`, `chatgpt.md`
- 概念页以概念命名: `transformer-architecture.md`
