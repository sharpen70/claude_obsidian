---
type: paper
title: "Towards Human-Like Grading: A Unified LLM-Enhanced Framework for Subjective Question Evaluation"
year: 2025
venue: arXiv
tags:
  - topic/robust-reasoning-edu
  - education
  - subjective-grading
  - multi-module
  - style-gap
status: skim
url: https://arxiv.org/html/2510.07912
date_published: 2025-10
confidence: high
---

# Unified LLM-Enhanced 主观题批改框架

## 四模块（cross-attention 融合）

1. **Key Points Matching (KPM)** — 抽取学生答案与参考答案的核心知识点（BERT + Transformer），去噪除冗
2. **Pseudo-Question Generation (PQM)** — 从学生回答反向生成问题，与原题比对；**间接测量相关性**，对"风格迥异但合理"答案更宽容
3. **LLM General Evaluation (LGE)** — 多维打分：逻辑、流畅性、错误识别
4. **Textual Similarity Matching (TSM)** — 直接 lexical 比对，防关键细节漏失

## 处理风格差异

"weak answer alignment" — 学生答案在长度、措辞、视角上差异大但仍合理。**语义（KPM + PQM）+ 字面（TSM）** 双路互补。

## 对我们项目的启示

PQM 模块思路精妙：**不直接对齐答案，而是看学生答案能否"反推出原题"**。这可以作为"学生作答 vs LLM 长 CoT"分布差异的统一方式：
- 不要求两者格式一致
- 要求两者**"回指向同一问题骨架"**

## 相关

- [[analysis/Robust Reasoning for Education Grading]]
