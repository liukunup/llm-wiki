---
type: query
title: 为什么 LLM 需要 RLHF？
description: 解释 RLHF 在大语言模型训练中的作用
tags: [llm, alignment, rlhf, question]
timestamp: 2026-06-20T00:00:00Z
created: 2026-06-20T00:00:00Z
updated: 2026-06-20T00:00:00Z
sources:
  - https://arxiv.org/abs/2203.02155
---

# 为什么 LLM 需要 RLHF？

## 问题

预训练的大语言模型（如 GPT）通过预测下一个 token 进行训练，目标是最大化文本似然。但这种目标不一定与人类期望对齐。

## 解决方案

[[RLHF]] (Reinforcement Learning from Human Feedback) 通过人类反馈微调模型，使其输出更符合人类期望。

## 训练流程

1. **预训练**: [[GPT Architecture]] 在大规模语料上预训练
2. **SFT**: 收集人类演示数据，训练模型模仿
3. **奖励模型**: 训练奖励模型预测人类偏好
4. **RL 微调**: 使用 PPO 算法最大化奖励

## 为什么有效

- 解决「hallucination」问题
- 提升指令遵循能力
- 改善对话风格

## 关联

- 替代方案: [[Constitutional AI]], [[DPO]]
- 相关概念: [[对齐问题]], [[大语言模型]]
- 应用: [[ChatGPT]], [[Claude]]

## Citations

[1] InstructGPT - https://arxiv.org/abs/2203.02155
