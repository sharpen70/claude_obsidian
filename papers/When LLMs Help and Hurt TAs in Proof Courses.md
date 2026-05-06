---
type: paper
title: "When LLMs Help – and Hurt – Teaching Assistants in Proof-Based Courses"
year: 2026
venue: arXiv
tags:
  - topic/robust-reasoning-edu
  - education
  - grading
  - LLM-as-judge
  - proof
status: skim
url: https://arxiv.org/html/2602.23635
date_published: 2026-02
confidence: high
---

# LLM 在证明类课程批改中的"帮"与"伤"

## 关键不对称

LLM **批改**（打分）差，但**反馈**（评语）好：
- TA 在已有人工打分时偏好 LLM 反馈
- 单独 LLM 反馈被认为对正确作业"过于冗长"

## 四类系统性失败

1. **严苛解读** — 对相同错误给出比人工更低分
2. **要求显式化** — 惩罚学生省略的逻辑步骤，即便符合课堂惯例
3. **解法策略敏感** — 直接与标准答案比对，非对齐解法被压低
4. **Context collapse** — 多小题场景下后续子题一致性骤降

## 设计建议

- **评估 vs 反馈分离**：LLM 不做终审，只 surface 候选问题
- TA 需**快速编辑冗长 LLM 反馈**的工具
- 课堂惯例应可**显式、可调**地注入系统
- 反馈详细度需 **fine-grained 控制**

## 对我们项目的启示

- 直接证实"LLM 批改过严 + 过度显式化"这一核心风险
- 暗示"教师风格自适应"不只是 rubric，还要**详细度调节**与**惯例注入**
- "评估 vs 反馈分离"给系统架构提供了清晰边界

## 相关

- [[analysis/Robust Reasoning for Education Grading]]
- [[MathCog Cognitive Skill Diagnosis]]
