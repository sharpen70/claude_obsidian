---
type: concept
title: Process Reward Model (PRM)
aliases:
  - PRM
tags:
  - topic/verifier-design
  - concept
  - verifier
  - reward-model
confidence: high
updated: '2026-05-06'
---

# Process Reward Model (PRM)

## 定义

对**解题过程中每一步**而非仅最终答案打分的 reward model。对比 Outcome Reward Model (ORM)。

## 代表工作

- **Let's Verify Step by Step** (OpenAI, 2023) — 奠基
- **ThinkPRM** (2025) — 生成式 verifier，每步写一段 verification CoT 后打分；1% process labels 即超过判别式 PRM
- **R-PRM** — Reasoning-Driven PRM
- **GenPRM** — 文本验证 + Python 代码执行双阶段
- **PRISM** (2026) — PRM 引导 population refinement 与 solution aggregation；AIME25 90.0、HMMT25 75.4、GPQA-Diamond 71.4 (gpt-oss-20b)
- **AlphaProof** (Nature 2025) — 极端对照点：Lean kernel 当 binary PRM，每步要么被接受要么拒绝，hallucination = 0；代价是仅适用于可 formalize 的命题（见 [[AlphaProof Olympiad Formal Math RL]]）

## 2026 趋势

**PRM 从判别器变推理器**：不再是 `P(correct | step)` 的分类器，而是"自己也在思考"的 verifier。标注成本降到 1%，同时通过 CoT 暴露可审计的决策链。

## Hard vs Soft PRM（2026-05-06 新增视角）

PRM 的"硬度"是一根连续轴：
- **Hard 端**：Lean / 单元测试 / SMT solver — 机械、binary、无 hallucination、覆盖窄
- **Soft 端**：learned PRM / ThinkPRM 风格 generative verifier — 自然语言、连续分数、有 hallucination 风险、覆盖广

DSM-V2 的 meta-verification 本质是把 soft PRM 推向硬端的一种工程方法。AlphaProof 提示另一方向：把推理过程**部分 formalize**（"骨架"），骨架走 hard PRM，自然语言层走 soft PRM。

## 相关

- [[ThinkPRM Process Reward Models That Think]]
- [[AlphaProof Olympiad Formal Math RL]]
- [[verifier-free RLVR]]
- [[analysis/Verifier Design for LLM Optimization 2026]]
