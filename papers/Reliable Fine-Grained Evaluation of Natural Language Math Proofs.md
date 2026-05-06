---
type: paper
title: "Reliable Fine-Grained Evaluation of Natural Language Math Proofs"
year: 2025
venue: arXiv
tags:
  - topic/verifier-design
  - verifier
  - math-proof
  - rubric
  - evaluation
status: skim
url: https://arxiv.org/html/2510.13888
date_published: 2025-10
confidence: high
---

# Reliable Fine-Grained Evaluation of Natural Language Math Proofs

## 核心贡献

提出 **0–7 七点评分**，对齐 IMO/Putnam 等顶级数学竞赛的传统 marking。比 binary 判断更能区分"部分进展"、"近完整"、"完全正确"。

## Rubric 组成（Problem-Specific Marking Scheme）

1. **Key checkpoints** — 加分点（关键步骤、关键引理）
2. **Deduction criteria** — 扣分点（gap、错误、论证不足）
3. **Trivial cases** — 不得分声明（例如只处理退化情形）

人类专家把 marking scheme 当"详细参考"而非僵化 checklist，允许合理的 alternative approach。

## 失败分析（50 cases）

- **Over-crediting (~10.8%)** — 被表面启发式 / 漂亮语言误导
- **Under-crediting (~12.2%)** — 对早期小错过度惩罚、要求过度微观论证
- Algebra 和 geometry 尤为严重

## 对齐指标

- MAE / WTA≤1 / Kendall's τ
- Bias metric（系统性过高/过低评分）

## 意义

给"math proof verifier"提供了**比 DSM-V2 三级更细、比 binary 更可学习**的中间地带。许多 2026 verifier 工作（ProofBench7pt、REFGRADER 等）采用或借鉴。

## 相关

- [[analysis/Math Proof Verifier Rubrics 2026]]
- [[DeepSeekMath-V2 Self-Verifiable Mathematical Reasoning]]
- [[Scaling Generative Verifiers for Math Proof Verification]]
