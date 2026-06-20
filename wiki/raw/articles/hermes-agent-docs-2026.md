---
type: article
title: Hermes Agent 官方文档
description: 有记忆的开源 AI 智能体，越用越聪明
resource: https://hermes-agent.org/zh/
tags: [hermes, agent, nous-research, open-source]
timestamp: 2026-06-20T00:00:00Z
created: 2026-06-20T00:00:00Z
updated: 2026-06-20T00:00:00Z
sources:
  - https://hermes-agent.org/zh/
  - https://github.com/NousResearch/hermes-agent
---

# Hermes Agent 官方文档

## 概述

Hermes Agent 是 Nous Research 开发的开源自主 AI 智能体，于 2026 年 2 月发布。特性：

- **持久记忆** - 跨会话记住偏好、项目和环境
- **自动技能创建** - 解决问题时自动写入可复用技能文档
- **多平台消息网关** - Telegram、Discord、Slack、WhatsApp、Signal、CLI
- **定时自动化任务** - 内置 cron 调度器
- **并行子智能体** - 隔离的子智能体，通过 RPC 协调

## 核心能力

### 执行环境

- 本地终端、Docker、SSH 远程、Modal/Singularity

### 大模型提供商

- Nous Portal (OAuth)、OpenRouter (200+ 模型)、自定义 API、本地 vLLM

### 技能系统

- 40+ 内置技能
- 自动创建技能
- 社区技能库 (agentskills.io)
- 开放 SKILL.md 格式

### 安全与隐私

- 零追踪、无遥测
- 容器安全加固
- MIT 许可证

## MLOps 能力

- 批量处理：并行生成数千条工具调用轨迹
- 强化学习训练：集成 Atropos 框架
- 轨迹导出：ShareGPT 格式

## 安装

```bash
curl -fsSL https://raw.githubusercontent.com/NousResearch/hermes-agent/main/scripts/install.sh | bash
hermes setup
hermes
```

## 相关

- 实体: [[Nous Research]]
- 对比: [[Hermes Agent vs OpenClaw]]
