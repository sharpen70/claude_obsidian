---
type: paper
title: "Scaling Generative Verifiers For Natural Language Mathematical Proof Verification And Selection"
year: 2025
venue: arXiv
tags:
  - topic/verifier-design
  - verifier
  - math-proof
  - generative-verifier
  - proof-selection
status: skim
url: https://arxiv.org/html/2511.13027v1
date_published: 2025-11-18
confidence: high
---

# Scaling Generative Verifiers for NL Math Proofs

## 核心设置

两个评估任务：
1. **Single-Proof Verification** — 单证明对错判断
2. **Proof Selection** — 多候选中选最佳

采用 ProofBench 0–7 rubric，阈值 ≥ 6 视为"正确"。

## Rubric 使用的关键发现

> **把 ground-truth proof 或 rubric 放进 prompt 对 LLM judge 的提升有限**。

含义：rubric 的价值在**训练期塑造 verifier 内化评判标准**，而非 inference 期当作 context 填喂。这与 [[ThinkPRM Process Reward Models That Think]] 的结论一致。

## Final-Answer Precision 辅助度量

额外引入"证明最终答案是否正确"作辅助，区分：
- 真正理解数学内容的 judge
- 钻营风格、语言表达的 judge

## 验证维度（LLM 自生成 rubric 所关注）

- 数学严谨性与逻辑结构
- 每一步推理的 validity
- 中间步骤与最终结论的正确性

## 相关

- [[analysis/Math Proof Verifier Rubrics 2026]]
- [[process reward model]]
