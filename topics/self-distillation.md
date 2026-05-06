---
type: topic
title: Self-Distillation & Verifier-Free Post-Training
status: dormant
created: '2026-04-29'
updated: '2026-04-29'
last-active: '2026-04-16'
tags:
  - topic
  - topic/self-distillation
  - self-distillation
  - post-training
  - rlvr
related:
  - "[[topics/verifier-design]]"
---

# Self-Distillation & Verifier-Free Post-Training

无需外部 verifier 的后训练范式。SSD（代码生成）和 Intuitor（self-certainty）是两条主要路线。

**状态**：dormant — 自 2026-04-16 后未更新；如需重启从 [[analysis/ssd-vs-intuitor-comparison]] 切入。

## 关键论文

- [[papers/Embarrassingly Simple Self-Distillation Improves Code Generation]] — SSD
- [[papers/Learning to Reason without External Rewards]] — Intuitor (ICLR 2026)

## 综述/对比

- [[analysis/self-distillation-code-gen]] — SSD 代码生成专题
- [[analysis/ssd-vs-intuitor-comparison]] — SSD vs Intuitor 深度对比

## 核心概念

- [[concepts/precision-exploration-conflict]] — Locks vs Forks：精确-探索冲突

## 阅读笔记

- [[reading-notes/ssd-code-generation-2026]] — 2026-04-14

## Open Questions（重启时再展开）

- SSD 与 Intuitor 是否可组合？
- Verifier-free 路线在数学/证明领域的边界？（与 [[topics/verifier-design]] Q4 重合）
