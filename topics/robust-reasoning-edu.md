---
type: topic
title: Robust Reasoning × 教育批改
status: active
created: '2026-04-29'
updated: '2026-04-29'
last-active: '2026-04-21'
tags:
  - topic
  - topic/robust-reasoning-edu
  - robust-reasoning
  - education
  - grading
related:
  - "[[topics/verifier-design]]"
---

# Robust Reasoning × 教育主观题批改

落地导向的研究方向。两个能力目标 + 一个落地场景：(1) 可靠判别推理过程错误；(2) 生成可靠推理过程；(3) 在教育批改场景实现精准定位 + 教师风格自适应 + 学生/LLM 跨分布统一。

## 当前状态

- **2026-04-21**：12 个月 milestone 与 4-5 人分工方案确定 → [[analysis/Project Milestones and Team Plan]]
- 处于 M1（冷启动）准备期；EduStepBench-seed、标注手册、训练 pipeline 待启动

## 当前研究问题

- **Q1** 反思 CoT 的"先错后改"如何在 critic 中正面评价？（与 verifier-design Q1 同源）
- **Q2** Critic 如何同时消化"学生短跳步"和"LLM 长反思 CoT"？
- **Q3** Teacher Style Adapter 是否会让 base critic 漂移？如何在风格自适应时保住判错正确性？
- **Q4** 真实学生数据冷启动（IAA、隐私、规模）如何低成本取得？

## 主线规划

- [[analysis/Project Milestones and Team Plan]] ★主规划
- [[analysis/Robust Reasoning for Education Grading]] — 7 条候选 idea
- [[analysis/Evaluation Landscape for Robust Reasoning Grading]] — 评测 gap + 自建评测套件

## 候选 Idea（带优先级）

| 优先 | Idea | 主页 |
|---|---|---|
| P0 | Evidence-Anchored Critic | [[analysis/Robust Reasoning for Education Grading]] |
| P0 | Step-Graph Critic | 同上 |
| P0 | Evidential Curriculum | 同上 |
| P1 | Meta-Verified RL Reasoner | 同上 |
| P1 | Student-Style Sneaky Generator | 同上 |
| P2 | Teacher-Style Adapter | 同上 |
| P2 | Skeleton/Surface 双解码 | 同上 |

## 自建评测（计划）

- **EduStepBench**（P0）— 真实学生作答步级判错
- **ReflectionBench**（P0）— 长 CoT 反思场景
- **StyleAdaptBench**（P1）— 教师风格适配
- **CrossDistEval**（P1）— 跨分布一致性

## 核心论文（教育/grading 侧）

- [[papers/MathCog Cognitive Skill Diagnosis]] — 唯一支持步级 + 真实学生的 benchmark
- [[papers/When LLMs Help and Hurt TAs in Proof Courses]]
- [[papers/Human-Like Grading Unified LLM Framework]]
- [[papers/SPC Self-Play Critic]]
- [[papers/VPPO Save the Good Prefix]]

（verifier 侧的论文见 [[topics/verifier-design]]）

## Open Questions

- Critic 是否需 domain-specific？还是通用 critic + domain rubric 足够？
- Teacher adapter 与 base critic 的稳定性隔离机制
- 反思 CoT 评价的新 rubric 条目设计
- 少量教师样本（< 50 条）下的 cold-start adapter 策略

## 进度时间线

- 2026-04-20 — 项目调研 + 7 idea；新增 5 论文（SPC / VPPO / MathCog / Proof-Course TA / Unified Grading）
- 2026-04-20 — 评测 gap 分析；提议 4 套自建评测
- 2026-04-21 — 12 个月 milestones + 5 轨道分工方案
