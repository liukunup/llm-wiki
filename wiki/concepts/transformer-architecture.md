---
type: concept
title: Transformer Architecture
description: 基于自注意力机制的神经网络架构
tags: [llm, architecture, attention, nlp]
timestamp: 2026-06-20T00:00:00Z
created: 2026-06-20T00:00:00Z
updated: 2026-06-20T00:00:00Z
sources:
  - https://arxiv.org/abs/1706.03762
---

# Transformer Architecture

Transformer 是一种基于[[自注意力机制]]的神经网络架构，由 Vaswani 等人在 2017 年提出。

## 核心组件

- **[[自注意力机制]] (Self-Attention)** - 捕获序列内任意位置的关系
- **[[位置编码]] (Positional Encoding)** - 为序列注入位置信息
- **[[前馈神经网络]] (FFN)** - 每层的非线性变换

## 架构变体

1. [[GPT Architecture]] - 仅使用解码器
2. [[BERT]] - 仅使用编码器
3. [[LLaMA]] - 基于 GPT 的开源实现

## 为什么重要

Transformer 的并行计算能力使其能够高效训练大规模模型，是现代 LLM 的基础。

## 对齐与训练

Transformer 架构的模型需要通过 [[RLHF]] 等对齐技术来提升指令遵循能力。详见 [[为什么 LLM 需要 RLHF？]]。

## 关联

## 关联

- 属于 [[神经网络架构]] 范畴
- 应用于 [[大型语言模型]]
- 使用 [[注意力机制]] 的变体

## Citations

[1] Attention Is All You Need - https://arxiv.org/abs/1706.03762
