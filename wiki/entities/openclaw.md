---
type: entity
title: OpenClaw
description: 开源个人 AI 助手，支持多平台消息网关和持久记忆
tags: [agent, open-source, multi-channel, personal-assistant]
timestamp: 2026-06-20T00:00:00Z
created: 2026-06-20T00:00:00Z
updated: 2026-06-20T00:00:00Z
resource: https://docs.openclaw.ai/
sources:
  - https://docs.openclaw.ai/
  - https://github.com/openclaw/OpenClaw
---

# OpenClaw

OpenClaw 是一款开源个人 AI 助手，运行在自有设备上，通过已有的消息应用（WhatsApp、Telegram、Discord 等）响应用户。

## 核心特性

### 多平台网关

支持 12+ 消息平台，统一接入：
- 内置: Discord, Google Chat, iMessage, IRC, Signal, Slack, Telegram, WebChat, WhatsApp
- 插件扩展: Feishu, LINE, Matrix, Mattermost, Microsoft Teams, Nextcloud Talk, Nostr, QQ Bot, Synology Chat, Twitch, Zalo, WeChat

### 多智能体路由

每个智能体拥有独立的工作空间、认证配置和会话存储：
- `AGENTS.md` - 操作指令和记忆
- `SOUL.md` - 人格、边界、语气
- `TOOLS.md` - 用户维护的工具笔记
- `IDENTITY.md` - 智能体名称

### 持久记忆

- 文件存储: `~/.openclaw/workspace/` 下的 Markdown/YAML
- 会话历史: JSONL 格式存储
- 支持 Git 版本控制

### 主动行为

- 心跳调度: 默认每 30 分钟唤醒一次
- 定时任务: cron 表达式调度
- 事件钩子: 生命周期钩子触发

### 技能系统

- 工作空间技能: `skills/`
- 托管技能: `~/.openclaw/skills/`
- 社区技能: ClawHub、npm、git 安装

### 平台支持

- Gateway: Linux, macOS, Windows
- 移动端: iOS/Android 节点（配对、语音、Canvas、摄像头）
- 桌面: Windows Hub, macOS 菜单栏应用, Live Canvas

## 相关

- 对比: [[Hermes Agent vs OpenClaw]]
- 概念: [[多智能体路由]], [[持久记忆]], [[技能系统]]
