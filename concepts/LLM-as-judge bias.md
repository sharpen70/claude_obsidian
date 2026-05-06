---
type: concept
title: LLM-as-Judge Bias
tags:
  - topic/verifier-design
  - concept
  - verifier
  - evaluation
  - bias
confidence: high
updated: '2026-05-06'
---

# LLM-as-Judge Bias

## 现象

LLM 充当评估/verifier 时的系统性偏差：

- **Position bias** (~40% GPT-4 inconsistency)
- **Verbosity bias** (~15% 膨胀)
- **Self-enhancement bias** (5-7%)
- **Length / beauty bias**

## 关键结论（2026）

- CALM 框架系统量化 12 类 bias
- **高 accuracy ≠ robust**：干净条件下的准确 preference 判断不保证对抗/偏置条件下可靠
- RAND：前沿模型在 advanced bias test 上错误率 >50%

## 缓解

1. Rubric 拆解（[[rubric as reward]]）
2. 校准（LangSmith Align Evals 等）
3. Ensemble judge + 人工关键决策
4. 程序化验证（[[tool-augmented verifier]]）绕开主观判断
5. **Grounded environment reward**（[[Welcome to the Era of Experience]]）— Silver & Sutton 的激进立场：彻底放弃 LLM judge，用环境信号替代；适用于可 ground 的领域（数学/代码/物理），主观/教育领域仅可部分采用

## 相关

- [[rubric as reward]]
- [[meta-verification]]
- [[Welcome to the Era of Experience]]
- [[analysis/Verifier Design for LLM Optimization 2026]]
