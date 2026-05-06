---
type: paper
title: "Benchmarking Large Language Models for Diagnosing Students' Cognitive Skills from Handwritten Math Work"
year: 2025
venue: arXiv
tags:
  - topic/robust-reasoning-edu
  - education
  - diagnosis
  - cognitive-skill
  - rubric
  - benchmark
status: skim
url: https://arxiv.org/html/2504.00843
date_published: 2025-04
confidence: high
---

# MathCog

## 数据

- 110 道初中数学题 × 639 学生回答 × 3,036 诊断判断
- 教师用 **problem-specific checklist** 做 (Yes/No) 判断 + 证据强度 (Evident/Vague)
- 基于 **TIMSS 认知框架**：Knowing / Applying / Reasoning

## LLM 核心失败模式（定性分析）

| 模式 | 占比 | 含义 |
|------|------|------|
| **Over-inference** | 33.5% | 脑补学生未写出的推理 |
| **Evidence misidentification** | 23.4% | 把不充分证据当充分 |
| **Hallucination** | 19.8% | 引入学生作答中不存在的内容 |
| **Consistency** | 13.5% | 证据与结论自相矛盾 |
| **Rubric misinterpretation** | 9.9% | 误解评判标准 |

"False-attribution"：断言"证据明确支持"但诊断其实是错的。

## 关键结论

**所有模型 F1 < 0.5**，在 **Vague** 证据下性能急剧下降。现有 LLM **无法可靠**做细粒度学生错误诊断。

## 对我们项目的启示

- 第一类风险（over-inference）直接对应用户需求 "可靠判别推理能力"——必须严格约束 verifier 只基于**显式出现**的内容判断
- 证据强度二分（Evident/Vague）应作为 verifier 输出的标准字段
- TIMSS 框架可作为 checklist 的元结构，比自由 rubric 更对齐教育传统

## 相关

- [[analysis/Robust Reasoning for Education Grading]]
- [[When LLMs Help and Hurt TAs in Proof Courses]]
