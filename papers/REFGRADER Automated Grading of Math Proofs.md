---
type: paper
title: "REFGRADER: Automated Grading of Mathematical Competition Proofs using Agentic Workflows"
year: 2025
venue: arXiv
tags:
  - topic/verifier-design
  - verifier
  - math-proof
  - rubric
  - agentic
status: skim
url: https://arxiv.org/pdf/2510.09021
date_published: 2025-10
confidence: medium
---

# REFGRADER

## 核心思路

用 **agentic workflow** 自动化数学竞赛证明打分：多步骤、多 agent 分工（rubric 提取、步骤分割、逐步评分、汇总）。

## Rubric 路线

借鉴 problem-specific marking scheme，与 Fine-Grained Evaluation (2510.13888) 同期，都以竞赛评分为蓝本。具体 scale 与 checkpoint 细节需查正文 appendix。

> [!gap] 本页基于摘要与引用结构；正文 rubric 细节需补充精读。

## 意义

证明 grading 从"单一 LLM-as-judge prompt"升级为**多 agent 管线**的可行性 — verifier 被分解为可组合模块。

## 相关

- [[analysis/Math Proof Verifier Rubrics 2026]]
- [[Reliable Fine-Grained Evaluation of Natural Language Math Proofs]]
