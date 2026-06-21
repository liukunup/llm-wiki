---
okf_version: "0.1"
type: index
title: Entities
description: 实体页 - 人、公司、产品、项目、事件等
timestamp: 2026-06-20T00:00:00Z
---

# Entities

实体页目录。实体是具体的、可辨认的存在。

## 内容

- [OpenAI](openai.md) - AI 研究与应用公司
- [OpenClaw](openclaw.md) - 开源个人 AI 助手

## 子类

- [Person](entities/person.md) - 人物
- [Company](entities/company.md) - 公司
- [Product](entities/product.md) - 产品
- [Project](entities/project.md) - 项目
- [Event](entities/event.md) - 事件

## 命名规范

- 文件名: `<YYYYMMDD>-<entity-name>.md`（日期格式如 20260501）
- frontmatter `type` 填写具体类型: `person`, `company`, `product`, `project`, `event`

## 示例

```yaml
---
type: company
title: OpenAI
description: AI 研究与应用公司
tags: [ai, llm, openai]
resource: https://openai.com
timestamp: 2026-06-20T00:00:00Z
---
```
