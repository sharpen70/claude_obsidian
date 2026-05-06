---
type: paper
title: "Rubric-Conditioned LLM Grading: Alignment, Uncertainty, and Robustness"
year: 2026
venue: arXiv
tags:
  - topic/verifier-design
  - verifier
  - rubric
  - grading
  - alignment
status: skim
url: https://arxiv.org/html/2601.08843v1
date_published: 2026-01
confidence: high
---

# Rubric-Conditioned LLM Grading

## 核心结论

- **课程教师/专家 rubric** → LLM-as-judge 与人工评分相关系数 **0.874**
- **LLM 自动生成 rubric** → 接近专家 rubric 质量（可作 scalable 代理）
- **无 rubric / 通用 rubric** → 明显更差

## 关键贡献

1. **Alignment** — 量化 rubric 质量对 judge 对齐度的影响
2. **Uncertainty** — rubric 条件下 judge 置信度校准
3. **Robustness** — rubric 减少对风格、长度等无关特征的敏感度（抑制 [[LLM-as-judge bias]]）

## 实践启示（用于数学证明 verifier）

- **problem-specific rubric > 通用 rubric**
- LLM 生成 rubric 可起步，但对关键题需抽检
- rubric 不仅在评估，更在 **reward 训练**中提供结构化信号（对接 [[rubric as reward]]）

## 相关

- [[analysis/Math Proof Verifier Rubrics 2026]]
- [[rubric as reward]]
- [[LLM-as-judge bias]]
