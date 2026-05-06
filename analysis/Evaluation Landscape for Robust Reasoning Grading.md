---
type: synthesis
title: "Robust Reasoning × 教育批改：开源评测全景与 Gap 分析"
created: 2026-04-20
updated: 2026-04-20
tags:
  - topic/robust-reasoning-edu
  - synthesis
  - benchmark
  - evaluation
  - verifier
  - education
status: developing
related:
  - "[[analysis/Robust Reasoning for Education Grading]]"
  - "[[analysis/Verifier Design for LLM Optimization 2026]]"
  - "[[analysis/Math Proof Verifier Rubrics 2026]]"
  - "[[MathCog Cognitive Skill Diagnosis]]"
---

# 开源评测全景与 Gap 分析

项目三个目标对应的评测需求：**(A) 步级判错能力 · (B) 推理过程可靠性 · (C) 教育批改落地**。下面按类别清点，并给出 gap。

## A. 步级判错 / Critic 能力（model-generated 推理）

| 评测 | 规模 | 覆盖 | 链接 |
|---|---|---|---|
| **ProcessBench** | 3,400 cases | 竞赛/奥数；first-error 定位 | [arxiv 2412.06559](https://arxiv.org/abs/2412.06559) |
| **PRMBench** | 6,216 题 / 83k step-labels | 细粒度（simplicity/soundness/sensitivity） | [github](https://github.com/ssmisya/PRMBench) |
| **Socratic-PRMBench** | 2,995 paths | 6 推理模式 × 20 错误子类 | [arxiv 2505.23474](https://arxiv.org/html/2505.23474v1) |
| **Hard2Verify** | 200 response / 1,860 steps | **开放式前沿数学**（78.5% 开放）；GPT-5/Gemini-2.5/Claude 响应 | [arxiv 2510.13744](https://arxiv.org/abs/2510.13744) |
| **DeltaBench** | 1,236 samples | **长 CoT**；8 大类 × 23 子类错误；section-level | alphaXiv DeltaBench |
| **MR-Ben** | 5,975 questions | 物理/化学/逻辑/代码 meta-reasoning | [arxiv 2406.13975](https://arxiv.org/html/2406.13975v1) |
| **CriticBench** | 5 域 × 15 数据集 | critique-correct；17 模型 | [github](https://github.com/CriticBench/CriticBench) |
| **PRM800K** | 800k step labels | MATH solutions；训练集级别 | [openai/prm800k](https://github.com/openai/prm800k) |

**评价**：A 类覆盖**非常充分**。可直接用于训练和评估 critic 模块（Idea 1/3/5）。但所有样本均来自**模型或人类专家**，**无真实学生作答**。

## B. 推理过程可靠性（不只答案）

| 评测 | 特点 |
|---|---|
| **ReasonEval** (AAAI'25 oral) | 两维度：**Validity** + **Redundancy**；MR-MATH 159 标注样本；7B/34B evaluator 开源 |
| **MathCheck** (ICLR'25) | checklist 式鲁棒性测试；GSM/Geo 扰动变体 |
| **RewardBench** | reward model 通用评测 |

**Gap**：
- 没有benchmark直接量化"**答案对但推理错**"的比例（你们目标 2 的核心量）
- **长 CoT 含反复纠错**场景：是否把"发现并自我修正"评为正面？现行 PRM 类 benchmark 一般把首错之后整块判错，**与你们目标冲突**
- 没有 "Reflection Correctness" 维度

## C. 教育批改 / 学生作答

| 评测 | 类型 | 局限 |
|---|---|---|
| **ASAP-SAS** (Kaggle) | Short answer，0–3 分 | 短答题，无步级 |
| **ASAG2024** | 多数据集聚合 short answer | 聚合式，无 localization |
| **S-GRADES** ([2603.10233](https://arxiv.org/abs/2603.10233)) | 14 数据集统一 Web benchmark | 对齐评估协议，但仍非步级 |
| **SciEntBank / Cu-NLP / SAG** | 经典 short answer | 与主观长答差距大 |
| **MathCog** ([2504.00843](https://arxiv.org/html/2504.00843)) | **初中 110 题 × 639 学生 × 3,036 诊断；TIMSS checklist；Evident/Vague 证据强度** | **唯一**支持步级 + 真实学生，但规模小、年级窄 |
| **Eedi Misconceptions** (Kaggle) | 学生 MCQ distractor → misconception 映射 | MCQ 而非主观长答 |
| **Math Misconceptions Benchmark** ([2412.03765](https://arxiv.org/html/2412.03765v1)) | 初中代数 misconception | 按知识点，非步级 |
| **MAP (Eedi + NAEP)** | Kaggle 开放，misconception 分类 | NCES restricted license |

**评价**：C 类对"**真实学生 + 步级 + 主观题 + 教师视角**"的综合支持**严重不足**。MathCog 是**唯一相关**但规模极小。

## D. 教师风格适配

几乎**没有公开 benchmark**支持：
- TrueMark / CoGrader 等是产品，不放数据
- DPO-with-TA 只在会议短文中描述设置，未开源
- Rubric-Conditioned Grading 分析了 rubric 质量对齐，不是 style personalization 评测

## E. 长 CoT ↔ 学生作答分布对齐

**完全缺失**。没有 benchmark 同时包含：
- 针对同一题的 LLM 长 CoT（含反思）
- 同一题的真实学生解答
- 统一的步级标注 / 证据定位

---

## Gap 汇总（对你们工作的可用性结论）

| 项目需求 | 现有评测能否支持 | 主要差距 |
|---|---|---|
| 训练和评估 critic 的步级找错能力（model-gen） | ✅ 充分 | 无 |
| 训练和评估 critic 在**学生真实作答**上的表现 | ⚠️ 仅 MathCog（太小） | 需要**新数据** |
| 评估 "推理过程可靠" 而非答案 | ⚠️ 部分（ReasonEval） | **反思纠错场景缺失** |
| 评估教师风格自适应 | ❌ 无 | 需要**新协议 + 数据** |
| 评估 LLM CoT vs 学生作答的跨分布统一性 | ❌ 无 | 需要**新 benchmark** |
| 评估 evidence-anchored（span 引用）精度 | ❌ 无 | 需要**新指标** |

---

## 结论

**现有开源评测可以支撑 Critic 模块的基础训练与 A 类对照**，但对 **B（可靠推理，尤其反思场景）/ C（真实学生作答）/ D（教师风格）/ E（跨分布）** 支持不足。建议把"建立评测"列为和"做模型"同等重要的工作线。

## 建议：自建评测组件（按优先级）

### EduStepBench（P0）—— 真实学生作答步级判错
- 500–1000 道中高中主观题（数学为主，扩展物理/化学）
- 每题：真实学生作答 5–10 份 + 教师标注（每步 correct/wrong + **student-span references** + **evidence strength Evident/Vague**）
- 错误类型参考 MathCog 五类 + Socratic-PRMBench 20 子类合并裁剪
- **配套指标**：Step F1、Span 引用精度、Vague 子集 F1、Hallucination rate（判断未对应任何 span）

### ReflectionBench（P0）—— 长 CoT 反思场景
- 对每题收集**三类**解答：(i) 学生作答；(ii) 无反思 LLM CoT；(iii) 含反思/纠错 LLM CoT
- 标注：最终推理是否全对；如含"先错后改"，是否被 critic 正确地评为"最终正确"
- **配套指标**：Reflection Recovery Accuracy、False-Penalty Rate

### StyleAdaptBench（P1）—— 教师风格适配
- 3–5 位真实教师，各批改同一批作业（100 份）
- 每份：评分 + 自然语言评语 + rubric 编辑记录
- **配套指标**：Per-Teacher Agreement、Style Transfer Quality（人工双盲）、Grading Stability（同题多次批改一致性）

### CrossDistEval（P1）—— 跨分布一致性
- 同题的 "学生版 / LLM 简洁版 / LLM 长反思版" 三胞胎
- Critic 是否在三种输入下给出**等价的对错判断**（一致性 ≠ 盲目对齐，因为"学生对 / LLM 错"的情况也须识别）
- **配套指标**：Cross-Style Verdict Consistency、Style-Invariant Localization IoU

---

## 最小可行评测套件（如果只能做三件事）

1. **EduStepBench**（~500 题级别即可启动）
2. **ReflectionBench**（可复用 ProcessBench 题目，重新收集含反思 CoT）
3. 用 **MathCog + ProcessBench + Hard2Verify** 做外部对照

这套组合 3 个月内可交付，**覆盖你们所有独特研究问题**，并允许与开源 SOTA 做直接对比。

## Sources

- [PRMBench 2501.03124](https://arxiv.org/abs/2501.03124)
- [ProcessBench 2412.06559](https://arxiv.org/abs/2412.06559)
- [Hard2Verify 2510.13744](https://arxiv.org/abs/2510.13744)
- [Socratic-PRMBench 2505.23474](https://arxiv.org/html/2505.23474v1)
- [MR-Ben 2406.13975](https://arxiv.org/html/2406.13975v1)
- [CriticBench 2402.14809](https://arxiv.org/abs/2402.14809)
- [ReasonEval](https://github.com/GAIR-NLP/ReasonEval) AAAI 2025 oral
- [MathCheck](https://github.com/PremiLab-Math/MathCheck) ICLR 2025
- [ASAG2024 2409.18596](https://arxiv.org/abs/2409.18596)
- [S-GRADES 2603.10233](https://arxiv.org/abs/2603.10233)
- [[MathCog Cognitive Skill Diagnosis]]
- [Eedi Misconceptions (Kaggle)](https://www.kaggle.com/competitions/eedi-mining-misconceptions-in-mathematics)
- [Math Misconceptions 2412.03765](https://arxiv.org/html/2412.03765v1)
- [RewardBench 2403.13787](https://arxiv.org/abs/2403.13787)
