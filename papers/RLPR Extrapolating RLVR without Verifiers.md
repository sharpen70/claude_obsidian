---
type: paper
title: "RLPR: Extrapolating RLVR to General Domains without Verifiers"
year: 2025
venue: arXiv
tags:
  - topic/verifier-design
  - verifier-free
  - RLVR
  - probability-reward
status: skim
url: https://arxiv.org/abs/2506.18254
date_published: 2025-06
confidence: high
---

# RLPR

## 核心思路

**抛弃外部 verifier**，直接用"LLM 对正确参考答案的 token 概率"作 reward。关键假设：LLM 自身生成正确 free-form answer 的概率直接体现其对推理 reward 的评估。

## 技巧

- Prob-to-reward 转换
- 稳定化技巧（降噪）

## 成果（vs 相关方法）

- TheoremQA +7.6、Minerva +7.5（优于 VeriFree）
- 七项 benchmark 平均 +1.6（优于 verifier-dependent General-Reasoner）
- 在 Gemma / Llama / Qwen 均有效

## 意义

开辟 [[verifier-free RLVR]] 路线，把 RLVR 推向数学/代码以外的通用域。

## 相关

- [[verifier-free RLVR]]
- [[analysis/Verifier Design for LLM Optimization 2026]]
