---
type: topic
title: Verifier Design for LLM Optimization
status: active
created: '2026-04-29'
updated: '2026-05-06'
last-active: '2026-05-06'
tags:
  - topic
  - topic/verifier-design
  - verifier
  - prm
  - rubric
related:
  - "[[topics/robust-reasoning-edu]]"
---

# Verifier Design

研究"如何为 LLM 优化构建可靠 verifier"的主线。覆盖 PRM、生成式 verifier、verifier-free RLVR、rubric 设计、工具增强 verifier、meta-verification 等子方向。

## 当前研究问题

- **Q1** 长 CoT 中"先错后改"应判对还是判错？现行 PRM 多数判错，与教学评价直觉冲突
- **Q2** Verifier 能否随 reasoner 协同演化（self-play / alternating RL）而不退化？
- **Q3** Generative verifier 的 scaling law：测试时算力 vs 准确率的曲线在 proof / open-ended 任务上是否仍单调？AlphaProof（Lean 硬 verifier）证明可解 IMO 银牌级，但需 GPU-hour/题级搜索预算 → "硬 verifier + 大算力 RL" 是已被验证路线，问题转化为 **soft verifier 是否能逼近**
- **Q4** Verifier-free RLVR（RLPR / Intuitor）能否在非数学领域稳定？Silver & Sutton 的 *Era of Experience* 提出更激进立场：用 grounded environment reward 替代所有人类评分（含 rubric / judge）→ Q4 的极端答案
- **Q5（新）** 形式化 verifier（Lean / sandbox）vs 自然语言 verifier（learned PRM / meta-verifier）的能力边界与互补：可 formalize 的命题应走 hard verifier，主观/教育/写作领域如何借鉴 hard verifier 的属性？

## 关键综述

- [[analysis/Verifier Design for LLM Optimization 2026]] ★主线综述
- [[analysis/Math Proof Verifier Rubrics 2026]] — 数学证明 rubric 设计专题

## 核心论文（按子方向）

### Generative / Reasoning Verifier（soft）
- [[papers/DeepSeekMath-V2 Self-Verifiable Mathematical Reasoning]] — 种子论文
- [[papers/ThinkPRM Process Reward Models That Think]]
- [[papers/Scaling Generative Verifiers for Math Proof Verification]]

### Formal / Symbolic Verifier（hard）
- [[papers/AlphaProof Olympiad Formal Math RL]] — Lean + AlphaZero RL，IMO 银牌（与 DSM-V2 形成两极对照）

### Position / Reward Philosophy
- [[papers/Welcome to the Era of Experience]] — Silver & Sutton：grounded environment reward 替代人类评分

### Rubric-Based Reward
- [[papers/Rubrics as Rewards RL Beyond Verifiable Domains]]
- [[papers/Alternating RL Rubric-Based Reward Modeling]]
- [[papers/Rubric-Conditioned LLM Grading]]

### Verifier-Free RLVR
- [[papers/RLPR Extrapolating RLVR without Verifiers]]
- [[papers/Learning to Reason without External Rewards]] — Intuitor

### Tool-Augmented / Agentic
- [[papers/ReVeal Self-Evolving Code Agents]]

### Math Proof Grading
- [[papers/Reliable Fine-Grained Evaluation of Natural Language Math Proofs]]
- [[papers/REFGRADER Automated Grading of Math Proofs]]

## 核心概念

- [[concepts/generation-verification gap]]
- [[concepts/meta-verification]]
- [[concepts/process reward model]]
- [[concepts/rubric as reward]]
- [[concepts/verifier-free RLVR]]
- [[concepts/tool-augmented verifier]]
- [[concepts/LLM-as-judge bias]]

## Open Questions / 下一步

- 把 Q1（反思纠错评价）抽成 [[questions/]] 单页（待建）
- Verifier 协同演化的稳定性界（Q2）—— 是否有理论分析？
- 跨领域 RLVR 的 reward hacking 模式（Q4 子问题）

## Watch list

- [[authors/David Silver]] — Ineffable Intelligence 创始人；后续技术报告

## 进度时间线

- 2026-05-06 — 录入 AlphaProof + Era of Experience + David Silver 作者页；新增 Q5（hard vs soft verifier 边界）
- 2026-04-20 — autoresearch 主综述完成；建 6 论文 + 7 概念
- 2026-04-20 — Math proof rubric 专题；新增 4 论文
