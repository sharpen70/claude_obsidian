---
type: paper
title: "Rubrics as Rewards: Reinforcement Learning Beyond Verifiable Domains"
year: 2025
venue: arXiv
tags:
  - topic/verifier-design
  - verifier
  - rubric
  - RLHF
  - non-verifiable
status: skim
url: https://arxiv.org/html/2507.17746v2
date_published: 2025-07
confidence: high
---

# Rubrics as Rewards (RaR)

## 核心思路

将 checklist 式 rubric 作为 **multi-criteria on-policy RL** 的监督信号，把 RLVR 从可验证域扩展到**非可验证域**（健康、开放推理等）。

## 方法

- 可验证任务：程序化答案等价判断
- 非可验证任务：**self-proposed rubrics** — binary、可审计的条件，由独立 LLM judge 评分，reward = 满足比例

## 成果

- HealthBench +31%
- GPQA-Diamond +7%（相对 Likert-based LLM-as-judge baseline）

## 关键洞察

替代传统 reward model 的自然方案：**把评估维度显式化**，用结构化、可解释的标准代替单一 scalar 判断。缓解 [[LLM-as-judge bias]]。

## 相关

- [[rubric as reward]]
- [[Alternating RL Rubric-Based Reward Modeling]]
- [[analysis/Verifier Design for LLM Optimization 2026]]
