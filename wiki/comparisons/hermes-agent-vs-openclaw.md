---
type: comparison
title: Hermes Agent vs OpenClaw
description: 两大开源个人 AI 智能体框架对比
tags: [comparison, hermes-agent, openclaw, agent, open-source]
timestamp: 2026-06-20T00:00:00Z
created: 2026-06-20T00:00:00Z
updated: 2026-06-20T00:00:00Z
sources:
  - https://hermes-agent.org/zh/
  - https://docs.openclaw.ai/
---

# Hermes Agent vs OpenClaw

两大开源个人 AI 智能体框架的对比分析。

## 概览

| 维度 | [[Hermes Agent]] | [[OpenClaw]] |
|------|------------------|--------------|
| 开发方 | Nous Research | OpenClaw Community |
| 发布时间 | 2026-02 | 2026-01 |
| 许可证 | MIT | MIT |
| 定位 | 有记忆的自主智能体 | 个人 AI 助手 |

## 相似之处

- **自托管** - 数据存储在本地，无云端锁定
- **多平台网关** - 支持多种消息平台
- **技能系统** - 可扩展的 SKILL.md 格式
- **持久记忆** - 跨会话记忆用户偏好
- **MIT 许可证** - 完全开源可审计

## 核心差异

### 架构设计

| 维度 | Hermes Agent | OpenClaw |
|------|--------------|----------|
| 记忆存储 | `~/.hermes/` 目录 | `~/.openclaw/workspace/` Markdown |
| 子智能体 | RPC 隔离子进程 | 独立 workspace + agentDir |
| 调度 | 内置 cron | 心跳 + cron + 任务流 |

### 平台支持

| 平台 | Hermes Agent | OpenClaw |
|------|--------------|----------|
| Telegram | ✓ | ✓ |
| Discord | ✓ | ✓ |
| Slack | ✓ | ✓ |
| WhatsApp | ✓ | ✓ |
| Signal | ✓ | ✓ |
| iMessage | - | ✓ |
| CLI | ✓ | ✓ |
| WeChat | - | ✓ (插件) |
| Matrix | - | ✓ (插件) |

### MLOps 能力

[[Hermes Agent]] 内置 MLOps 功能：
- 批量处理：并行生成工具调用轨迹
- RL 训练：集成 Atropos 框架
- 轨迹导出：ShareGPT 格式

[[OpenClaw]] 专注于任务自动化：
- 任务流编排 (Task Flow)
- 事件钩子系统
- 承诺追踪

### 移动端

| 维度 | Hermes Agent | OpenClaw |
|------|--------------|----------|
| iOS | - | ✓ (节点) |
| Android | - | ✓ (语音) |
| 语音唤醒 | - | ✓ |
| 语音连续模式 | - | ✓ |

## 选择建议

### 选择 Hermes Agent 当你需要：

- MLOps 训练和数据生成能力
- 并行子智能体 RPC 协调
- 本地 vLLM 原生集成
- Nous Portal OAuth 快速接入

### 选择 OpenClaw 当你需要：

- 更广泛的消息平台支持（包括 WeChat）
- 多智能体路由隔离
- 移动端语音交互
- Live Canvas 视觉工作空间

## 关联

- 实体: [[Hermes Agent]], [[OpenClaw]]
- 概念: [[多智能体路由]], [[持久记忆]], [[技能系统]], [[自动化任务]]
