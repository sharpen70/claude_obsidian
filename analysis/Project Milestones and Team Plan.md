---
type: synthesis
title: "Robust Reasoning × 教育批改：Milestones 与分工"
created: 2026-04-21
updated: 2026-04-21
tags:
  - topic/robust-reasoning-edu
  - synthesis
  - project-plan
  - milestone
  - team
status: developing
related:
  - "[[analysis/Robust Reasoning for Education Grading]]"
  - "[[analysis/Evaluation Landscape for Robust Reasoning Grading]]"
  - "[[analysis/Verifier Design for LLM Optimization 2026]]"
  - "[[analysis/Math Proof Verifier Rubrics 2026]]"
---

# 项目 Milestones 与团队分工

## 总体目标回顾

- **G1 · Robust Critic**：可靠判别推理过程是否存在问题（支持 Evident/Vague 证据强度）
- **G2 · Reliable Reasoner**：生成的推理过程真正无错，而非仅答案正确
- **G3 · 教育落地**：主观题批量批改；精准定位学生错误；自适应教师风格；统一 LLM 长 CoT 与学生作答分布

## 时间轴（12 个月）

```
M0 ---- M1 ---- M3 ---- M6 ---- M9 ---- M12
  冷启动   MVP     核心    落地    整合
```

---

## Milestone M1（第 1 个月）—— 冷启动 & 基础设施

### 交付物

- **DS1**：EduStepBench-seed（100 题原型版，3 学科，5–10 份学生答/题；纯人工标注规范先行）
- **DS2**：重用现成 ProcessBench / PRMBench / Hard2Verify / MathCog 的统一加载脚本
- **INF1**：Critic 训练/评测 pipeline（支持步级标签 + span 引用 + 证据强度）
- **INF2**：Reasoner 训练框架（GRPO + process reward 接口预留）
- **DOC1**：标注手册（错误类型 taxonomy 合并 MathCog 5 类 + Socratic-PRMBench 20 子类，裁剪至 10–12 类）

### 门禁（必须通过才进入 M3）

- 标注者间一致性（IAA）Cohen's κ ≥ 0.6（step verdict） / ≥ 0.55（span 引用）
- Baseline（GPT-4-level zero-shot critic）在 EduStepBench-seed 的 Step F1 可测量

---

## Milestone M3（第 3 个月）—— MVP Critic

### 交付物

- **R1（Critic）**：Evidence-Anchored Critic v1
  - 输出结构：`(step_claim, verdict, student_span_refs, evidence_strength)`
  - 训练：SFT（ProcessBench + PRM800K）+ 强制 span-grounding loss
  - 在 EduStepBench-seed 上 Step F1 > baseline zero-shot ≥ +10pt
- **R2（Reasoner）**：Reliable Reasoner v0（仅搭好 VPPO 风格 RL 管线，可在 MATH 上小规模跑通）
- **R3（Evaluation）**：EduStepBench v1（500 题扩充 + 评测 leaderboard 基础）、ReflectionBench v0（200 题，含反思/无反思 CoT 对）
- **R4（Application）**：教师界面原型（Critic 输出到可交互 UI；TA-in-the-loop 数据采集）

### 验收

- Evidence-Anchored Critic 在 EduStepBench v1 上：Step F1 ≥ 0.60、Span 引用精度 ≥ 0.75、Hallucination rate ≤ 10%
- MathCog 五类错误中至少降 over-inference、hallucination 两类错误占比

---

## Milestone M6（第 6 个月）—— 核心能力达成

### 交付物

- **Idea 1 · Step-Graph Critic**：Reasoning DAG 解析器 + 图上 critic；统一消化学生短跳步 & LLM 长 CoT
- **Idea 2 · Student-Style Sneaky Generator**：用 Eedi misconception + 真实学生错答训练；为 critic 输出合成硬样本
- **Idea 5 · Meta-Verified RL Reasoner**：VPPO + meta-verifier loss；产出"越反思越严谨"的 reasoner
- **Idea 7 · Evidential Curriculum**：Evident → Mixed → Vague-dominant 三阶课程；critic v2 在 Vague 子集 F1 ≥ 0.45

### 验收

- Critic v2 在 **ProcessBench / Hard2Verify** 外部对照中与 SOTA 可比或超过
- Reasoner 在 MATH / AIME：答案 accuracy 与 SOTA 相当，**reasoning validity**（ReasonEval 指标）+5pt 以上
- ReflectionBench v1 上 False-Penalty Rate < 15%（不再把"先错后自改"当错）

---

## Milestone M9（第 9 个月）—— 教师风格适配 & 落地

### 交付物

- **Idea 4 · Teacher-Style Adapter**：3–5 位真实教师历史批改数据；每位一份 LoRA；DPO-with-TA 循环开通
- **Idea 6 · Skeleton/Surface 双解码**：Reasoner 同时输出结构化骨架 + 自然表述；critic 消化骨架，反馈模块输出 surface
- **StyleAdaptBench v1**：三方盲评教师满意度
- **CrossDistEval v1**：三胞胎（学生 / LLM 简 / LLM 反思）Critic 一致性评估

### 验收

- Per-Teacher Agreement ≥ 0.75（与教师自评一致率）
- Grading Stability（同题重批一致性）≥ 0.85
- Cross-Style Verdict Consistency ≥ 0.80，同时保持"学生对 / LLM 错"的正确区分能力

---

## Milestone M12（第 12 个月）—— 整合 & 迭代

### 交付物

- 端到端系统在真实课堂 pilot（至少 1 个班、1 学期、200+ 作业）
- 三篇候选论文：
  - **Paper 1**：Evidence-Anchored Critic（方法 + EduStepBench benchmark）
  - **Paper 2**：Meta-Verified Reliable Reasoning（方法 + ReflectionBench）
  - **Paper 3**：Teacher-Style Adaptive Grading（产品 + StyleAdaptBench）
- 开源：EduStepBench / ReflectionBench / 部分模型权重

---

## 团队分工（4–5 人并行）

假设 **5 人配置**（4 人则合并 Track D+E 或 Track C+E）：

### Track A · Critic Research Lead（R1）

- **Owner**：模型能力 — Idea 1/2/3
- **M1**：Evidence-anchored loss 设计 + SFT pipeline
- **M3**：Critic v1 + 在 EduStepBench/ProcessBench 验证
- **M6**：Step-Graph Critic + Sneaky Generator 接入
- **M9–M12**：支撑论文 1

### Track B · Reasoner Training Lead（R2）

- **Owner**：生成端可靠性 — Idea 5/6
- **M1**：RL 框架搭建（VPPO style、process reward 接口）
- **M3**：Reasoner v0 小规模验证
- **M6**：Meta-verified RL 完整版；ReflectionBench 指标达标
- **M9**：Skeleton/Surface 双解码
- **M12**：支撑论文 2

### Track C · Data & Evaluation Lead（R3）

- **Owner**：所有 benchmark 与标注 — 4 套自建评测 + 外部对照
- **M1**：标注手册、IAA 试点、EduStepBench-seed 100 题
- **M3**：EduStepBench v1（500 题）、ReflectionBench v0、leaderboard 基础设施
- **M6**：Evidential Curriculum 的数据切分、课程调度
- **M9**：StyleAdaptBench、CrossDistEval
- **M12**：评测开源与论文配套

### Track D · Application & Teacher-Loop Lead（R4）

- **Owner**：产品、教师界面、风格适配 — Idea 4 + 落地
- **M1**：教师访谈、需求定义、UI 原型（Figma）
- **M3**：Critic 输出集成到界面；TA-in-the-loop 数据采集闭环
- **M6**：DPO-with-TA pipeline；教师历史批改数据清洗
- **M9**：Style Adapter 训练 + StyleAdaptBench 配合
- **M12**：课堂 pilot 运营 + 论文 3

### Track E · Infra / Systems（R5，可选）

- **Owner**：工程基础 — 训练集群、数据标注平台、服务部署
- 贯穿全期：数据管道、模型 serving、A/B test、成本监控
- **关键节点**：M1 打通训练管线；M6 serving 就绪；M9 pilot 部署

---

## 并行性设计（关键依赖）

```
M1 冷启动
├─ A/B/C 并行：A 搭 critic pipeline | B 搭 RL pipeline | C 搭 EduStepBench-seed + 标注手册
├─ D 独立：教师访谈 + UI 原型
└─ E 贯穿：基础设施

M1→M3 关键同步点：
  · C 的标注手册 → A 训练可复用 labels
  · A 的 critic 输出格式 → D 的界面契约

M3→M6 关键同步点：
  · A 的 critic → B 的 process reward 信号（C 提供评估）
  · C 的 ReflectionBench → B 验证"反思场景不再被错判"
  · D 的 TA-loop → C 的 StyleAdaptBench 数据源

M6→M9 关键同步点：
  · B 的 Skeleton/Surface 双解码 → A critic 升级（只读骨架）
  · D 的 Style Adapter → 在 A 的 base critic 上加载，必须验证不漂移
```

**可并行子任务**：

| 时段 | 同时推进 |
|---|---|
| M0–M1 | A 搭 pipeline / B 搭 RL / C 标注手册 / D 访谈 / E 集群 |
| M1–M3 | A Critic v1 / B RL-v0 / C 扩充数据 / D UI+数据采集 |
| M3–M6 | A StepGraph+Sneaky / B Meta-Verified RL / C Curriculum+ReflectionBench v1 / D TA-loop |
| M6–M9 | A Critic v3（消化骨架）/ B Skeleton/Surface / C StyleBench+CrossDist / D StyleAdapter |
| M9–M12 | 论文 × 3 并行写作；A+C / B+C / D+C 各自一篇 |

---

## 风险与缓解

| 风险 | 触发信号 | 缓解 |
|---|---|---|
| 真实学生数据收集受阻 | M1 标注 IAA 不达 0.6 | 退而求其次用老师模拟学生答（质量会略降但可启动） |
| Teacher Adapter 漂移 base Critic | M9 Cross-Style Consistency < 0.7 | 冻结 base，只在 feedback 端加 adapter；或 KL 约束 |
| Reasoner 可靠性难量化 | M6 ReflectionBench 指标波动大 | 引入人工二审 100 条做校准；评测扩到 500+ |
| 教师风格个性化冷启动慢 | 单教师 <50 条数据时 adapter 不收敛 | 分 few-shot / LoRA / RAG-rubric 三档策略分档上 |
| 长 CoT 推理成本过高 | 服务延迟 > 30s/题 | 训 Critic 的 early-exit 版 + 批处理 |

---

## 4 人精简方案（若无 R5）

- **R1（Critic Lead）** 兼顾小部分 infra
- **R2（Reasoner Lead）** 不变
- **R3（Data & Eval Lead）** 不变，重点仍在评测
- **R4（Application + Style Adapter + 部分 infra）** 合并 D + E
- **Tradeoff**：M9 pilot 规模缩小（1 班 → 1 小组）；Teacher Adapter 从 3–5 教师缩至 2 教师

---

## 冷启动第一周具体行动清单

| 人 | Week-1 任务 |
|---|---|
| R1 | fork ProcessBench + ThinkPRM 代码；跑通 zero-shot baseline；起草 Critic 输出 schema |
| R2 | 搭 VPPO 训练脚本（基于 verl / OpenRLHF）；在 MATH 子集跑 sanity check |
| R3 | 起草 EduStepBench 标注手册 v0；联系 2–3 位教师合作；选定 50 题做标注试点 |
| R4 | 教师访谈 3–5 次；梳理现有批改工作流；UI 原型 v0（低保真） |
| R5 | 数据存储+训练集群就绪；W&B / MLflow 打通；标注平台（Label Studio）搭起 |

---

## Sources

- [[analysis/Robust Reasoning for Education Grading]] — 7 条 Idea
- [[analysis/Evaluation Landscape for Robust Reasoning Grading]] — Gap 分析与自建评测
- [[analysis/Verifier Design for LLM Optimization 2026]] — 主综述
- [[analysis/Math Proof Verifier Rubrics 2026]] — Rubric 设计
