---
type: paper
title: "DeepSeekMath-V2: Towards Self-Verifiable Mathematical Reasoning"
authors:
  - Zhihong Shao
  - Yuxiang Luo
  - Chengda Lu
  - Z.Z. Ren
  - Jiewen Hu
  - Tian Ye
  - Zhibin Gou
  - Shirong Ma
  - Xiaokang Zhang
year: 2025
venue: arXiv
tags:
  - topic/verifier-design
  - verifier
  - math-reasoning
  - self-verification
  - RL
  - meta-verification
status: read
pdf: https://arxiv.org/pdf/2511.22570v1
url: https://arxiv.org/abs/2511.22570
date_published: 2025-11-27
confidence: high
---

# DeepSeekMath-V2: Towards Self-Verifiable Mathematical Reasoning

## 基本信息

- 作者：DeepSeek-AI team (Zhihong Shao et al.)
- 年份：2025-11-27
- 发表于：arXiv 2511.22570
- PDF：https://arxiv.org/pdf/2511.22570v1

## 摘要

核心论点：仅靠 final-answer reward 存在根本局限 — "correct answers don't guarantee correct reasoning"。提出**自可验证推理**（self-verifiable reasoning）：训练 LLM-based verifier → 用 verifier 作 reward → 生成器在输出前先自我检查 proof 的问题。

## 关键方法

三部分架构：

1. **Verifier 训练**：RL with format reward + score reward `R_score = 1 - |s' - s|`（连续激励，非二元）。初始数据 17,503 道 AoPS 竞赛题，专家标注三级打分 (0, 0.5, 1)。
2. **Generator 训练**：以 verifier 为 reward model，鼓励生成器在提交前发现并修复自己的问题。
3. **Meta-verification**（核心创新）：防止 verifier 得高分却"hallucinating non-existent issues"。训练二级 meta-verifier 检查所 identified issues 是否真实存在且逻辑上支持评分。验证质量从 0.85 → 0.96。

## 核心发现

- IMO 2025、CMO 2024 金牌水平
- Putnam 2024：118/120（scaled test-time compute）
- 随 generator 变强，必须通过 **scale verification compute** 自动标注 hard-to-verify proofs，维持 [[generation-verification gap]]

## 关键概念

- [[generation-verification gap]] — 训练可持续性的核心
- [[meta-verification]] — 防 verifier hallucination
- 连续打分 reward（非 binary）

## 相关

- 分析：[[analysis/Verifier Design for LLM Optimization 2026]]
