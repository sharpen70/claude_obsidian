---
type: concept
title: Rubric as Reward
tags:
  - topic/verifier-design
  - concept
  - verifier
  - non-verifiable
confidence: high
updated: '2026-05-06'
---

# Rubric as Reward (RaR / RLRR)

## 定义

用 **checklist 式结构化 rubric** 替代 scalar reward model 或简单 LLM-as-judge。每条 rubric = binary、可审计的判据；reward = 满足条目比例。

## 为什么重要

解决 [[LLM-as-judge bias]] 和非可验证域 RL 信号问题：
- length / position / verbosity / self-enhancement bias 的根源是 judge 的 scalar 判断隐式、主观
- 把评估**拆成多条显式条目**→ 每条可单独校准、独立评审、组合

## 代表工作

- **Rubrics as Rewards** (RaR, 2025) — self-proposed rubrics；HealthBench +31%, GPQA-Diamond +7%
- **Alternating RL for Rubric-Based RM** (2026) — 用 RL **学习生成** rubric，judge 与 policy 交替优化
- **Judge Code**（Chasing the Tail, 2025-09）— rubric 翻译为**可执行 Judge Code**

## 关键变体

- 人写 rubric vs. 模型自提 rubric vs. RL 训练生成 rubric
- LLM 评分 vs. 程序化评分（Judge Code）

## 立场张力（2026-05-06 新增）

[[Welcome to the Era of Experience]]（Silver & Sutton 2025）从根本上挑战 rubric-as-reward：
- rubric 仍是**人类先验的代理**，长程能力发现需要 grounded environment reward
- 在 Silver 视角下，rubric 是 RLHF 的智化变体，并未真正绕开"人类评分 → reward hacking"的链条

**对项目的影响**：rubric 在中短期（教育批改场景的 verifier）仍是必备，但需保留"哪些维度可以最终接入 grounded 信号"的设计接口（如 Lean 验证骨架、单元测试 ground 答案正确性），而不是把 rubric 当终态。

## 相关

- [[Rubrics as Rewards RL Beyond Verifiable Domains]]
- [[Alternating RL Rubric-Based Reward Modeling]]
- [[Welcome to the Era of Experience]]
- [[LLM-as-judge bias]]
