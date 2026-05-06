---
type: paper
title: "Save the Good Prefix: Precise Error Penalization via Process-Supervised RL to Enhance LLM Reasoning"
year: 2026
venue: arXiv
tags:
  - topic/robust-reasoning-edu
  - RL
  - process-reward
  - error-localization
  - reliable-reasoning
status: skim
url: https://arxiv.org/html/2601.18984
date_published: 2026-01
confidence: high
---

# VPPO: Verifiable Prefix Policy Optimization

## 核心思路

用 PRM 定位 **第一个错误步骤**，把轨迹切成**好前缀 + 坏后缀**。只对好前缀的末 token 给 reward，避免把前缀中正确的推理也连带惩罚。

## 为什么对"可靠推理"目标重要

GRPO / 外包答案 reward 常把"整体错误 trajectory"一刀切惩罚 —— 可能把**正确中间步骤**一起抹掉，正是导致"答案对但推理错"/"推理对但某处错"不稳定的根因。VPPO 的 first-error 机制给出了**精确 credit assignment**。

## 结合 ProcessBench

首错检测正是 ProcessBench 定义的任务，PRM 天然能提供可靠密集 reward。

## 对我们项目的启示

目标 2（"真正推理过程不存在错误"）的训练范式：
- reward 不只看结果，也不只看平均 PRM 分
- **精确定位首错 → 保护前缀 → 局部惩罚**
- 天然配合 verifier 训练：verifier 越准，VPPO 信号越干净

## 相关

- [[analysis/Robust Reasoning for Education Grading]]
- [[process reward model]]
- [[SPC Self-Play Critic]]
