---
type: paper
title: "Process Reward Models That Think"
authors: []
year: 2025
venue: arXiv
tags:
  - topic/verifier-design
  - verifier
  - PRM
  - process-reward
  - chain-of-thought
status: skim
url: https://arxiv.org/abs/2504.16828
date_published: 2025-04
confidence: high
---

# Process Reward Models That Think (ThinkPRM)

## 基本信息

- arXiv: 2504.16828
- 目标：data-efficient verbalized step-wise PRM

## 方法

ThinkPRM = long chain-of-thought **verifier**，对 solution 每一步生成**验证 CoT**后再打分。仅用 PRM800K 1% 的 process labels 训练，远少于判别式 PRM。

## 核心发现

- 在 ProcessBench、MATH-500、AIME'24 上，best-of-N 与 reward-guided search 下均超过 LLM-as-Judge 和判别式 verifier
- 关键思路：**把 reward modeling 重新定义为推理任务**而非分类任务

## 相关

- [[process reward model]]
- [[analysis/Verifier Design for LLM Optimization 2026]]
