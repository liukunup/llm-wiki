# LLM Wiki

个人 AI 知识中枢 - 基于 [OKF 规范](https://github.com/GoogleCloudPlatform/knowledge-catalog) + [LLMWiki 三层架构](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) + [Obsidian](https://obsidian.md/)

## 目录结构

```plaintext
${HOME}/wiki/
├── SCHEMA.md                    # 领域定义、标签体系、规范
├── index.md                     # 内容总索引
├── log.md                       # 变更日志
├── raw/                         # Layer 1: 原始资料 (只读)
│   ├── articles/                #    - 网页文章
│   ├── papers/                  #    - 论文 PDF
│   ├── transcripts/             #    - 访谈/会议记录
│   └── assets/                  #    - 资源文件
├── entities/                    # Layer 2: 实体页
│   └── <entity>.md              #    - person, company, product, project, event
├── concepts/                    # Layer 2: 概念页
│   └── <concept>.md             #    - technology, theory, method, framework
├── comparisons/                 # Layer 2: 对比分析
│   └── <a>-vs-<b>.md            #    - 对比页
├── queries/                     # Layer 2: 问题与答案
│   └── <question>.md            #    - 有价值的问题与答案
├── AGENT.md                     # 告诉 AI Agent 如何摄入知识
└── CLAUDE.md                    # 告诉 Claude 如何摄入知识（软链接）
```

## 规范

### Open Knowledge Format 规范

每个 `.md` 文件包含 YAML frontmatter：

```yaml
---
type: <类型>                    # 必需
title: <标题>                   # 推荐
description: <一句话摘要>        # 推荐
tags: [tag1, tag2]             # 推荐
timestamp: 2026-06-20T00:00:00Z # 推荐
resource: <URL>                # 实体页推荐
sources:                        # 参考来源
  - <URL>
created: 2026-06-20T00:00:00Z  # Obsidian 推荐
updated: 2026-06-20T00:00:00Z  # Obsidian 推荐
---
```

### Obsidian 规范

- 使用 `[[wikilinks]]` 进行双向链接
- 每个页面**至少 2 个出站链接**
- 文件名使用 kebab-case: `mixture-of-experts.md`

### 标签体系

**按类型**: `person`, `company`, `product`, `project`, `event`, `concept`, `technology`, `theory`, `method`, `framework`, `comparison`, `query`

**按领域**: `llm`, `model`, `architecture`, `agent`, `tool`, `prompt-engineering`, `programming`, `api`, `startup`, `investment`

## 使用

### 用作 Obsidian Vault

直接将 `wiki/` 目录设为 Obsidian vault。

### 摄入新内容

1. 将原始资料放入 `raw/` 对应子目录
2. 创建实体/概念/对比/查询页面
3. 建立双向链接（至少 2 个）
4. 更新 `index.md` 和 `log.md`

## 相关项目

- [Hermes Agent](https://hermes-agent.nousresearch.com/docs/)
- [Karpathy LLMWiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f)
- [Open Knowledge Format SPEC](https://github.com/GoogleCloudPlatform/knowledge-catalog/blob/main/okf/SPEC.md)
