---
type: synthesis
title: "Robust Reasoning × 教育主观题批改：调研与 Idea"
created: 2026-04-20
updated: 2026-05-06
tags:
  - topic/robust-reasoning-edu
  - synthesis
  - robust-reasoning
  - education
  - grading
  - verifier
  - research-proposal
status: developing
related:
  - "[[analysis/Verifier Design for LLM Optimization 2026]]"
  - "[[analysis/Math Proof Verifier Rubrics 2026]]"
  - "[[SPC Self-Play Critic]]"
  - "[[VPPO Save the Good Prefix]]"
  - "[[MathCog Cognitive Skill Diagnosis]]"
  - "[[When LLMs Help and Hurt TAs in Proof Courses]]"
  - "[[Human-Like Grading Unified LLM Framework]]"
  - "[[DeepSeekMath-V2 Self-Verifiable Mathematical Reasoning]]"
  - "[[ThinkPRM Process Reward Models That Think]]"
  - "[[Rubric-Conditioned LLM Grading]]"
---

# Robust Reasoning × 教育主观题批改

## 项目目标

1. **Robust Critic** — 模型可靠判别推理过程是否存在问题
2. **Reliable Reasoner** — 模型生成的推理过程无错误（不仅答案正确）
3. **落地**：教育场景主观题批量批改
   - 精准定位学生错误
   - 自适应匹配教师批改习惯
   - 统一"LLM 长 CoT（含反思纠错）"与"学生实答"的分布差异

## 调研要点映射

| 项目需求 | 调研对应 | 关键发现 |
|---|---|---|
| 可靠步级判错 | ProcessBench、SPC、ThinkPRM、NCV | 生成式 verifier + self-play 合成难错是当前最优路径 |
| 推理过程无错 | DSM-V2 meta-verification、VPPO、Save the Good Prefix | 首错定位 + 保护好前缀 + 结构化 critique 是可靠训练范式 |
| 精准错误定位（教育） | MathCog、ProofBench rubric | 当前 LLM F1 < 0.5，Vague 证据下崩溃；需强制基于显式证据 |
| 教师风格自适应 | TrueMark、DPO-with-TA、Rubric-Conditioned Grading | DPO 偏好学习 + 可编辑 rubric + 详细度控制三件套 |
| 格式统一（LLM vs 学生） | Unified Grading 四模块、PQM | 用"能否反推原题"等间接信号跨风格对齐；而非直接 lexical 匹配 |

## 关键 Insights（合成）

### A. "评估 / 反馈 / 推理" 必须解耦
[[When LLMs Help and Hurt TAs in Proof Courses]] 显示：LLM 做终审差，但做候选反馈好。系统应分三层 —— verifier（找错）、feedback generator（改评语）、teacher adapter（调风格）。

### B. MathCog 的五类错误 = verifier 失败分类
Over-inference (33.5%)、Evidence misidentification (23.4%)、Hallucination (19.8%)、Consistency (13.5%)、Rubric misinterpretation (9.9%)。**每一类都可以设计专门的对抗数据与训练目标**。

### C. 学生错误 = 天然的 sneaky samples
[[SPC Self-Play Critic]] 把"合成难错误"当数据源。学生错误**比随机扰动更真实、更语义连贯**，是 critic 训练的上等材料，而不是噪声。

### D. 风格差异不是问题本身，判断依赖才是
学生答案短、跳步、用自然语言；LLM CoT 长、反思、形式化。关键不是"把两者拉成一个风格"，而是**让 verifier 的判断不依赖风格**——只依赖**可提取的逻辑步骤图**。

### E. Rubric 必须 problem-specific 且可调
- [[Rubric-Conditioned LLM Grading]]：通用 rubric 几无用，题目专属 rubric → 0.874 对齐
- MathCog：教师给出的 problem-specific checklist 是 gold standard
- [[When LLMs Help and Hurt TAs in Proof Courses]]：课堂惯例须可注入、可调

---

## Ideas（候选研究方向）

### Idea 1: **Step-Graph Critic** — 风格无关的证据图判错

把学生作答和 LLM 长 CoT 都解析为 **Reasoning DAG**（节点 = claim，边 = 依据关系）。critic 不直接判读文本，而在 DAG 上做三类检查：

1. 每个节点是否被 {给定条件, 已证节点} 支持？
2. 是否存在未被引用的关键定理/步骤？
3. 最终结论是否有完整依赖路径？

好处：

- 对"长反思 CoT" vs "短跳步学生解"**一视同仁**（风格差异在解析阶段吸收）
- 直接对应 [[process reward model]] 的步级打分，但结构化程度更高
- Evidence 字段可直接回答 MathCog 的 Evident / Vague 证据强度

参考：[[Graph of Verification]] (arXiv 2506.12509)。

---

### Idea 2: **Student-Style Sneaky Generator** — 真实错误分布的合成器

SPC 的 sneaky generator 太"几何整齐"，学生的错误更**心智模型级**（概念混淆、符号误用、跳过合法但复杂的步骤）。训练一个 **Student Error LM**：

- 输入：正确解答 + 学生常见 misconception 库
- 输出：带特定 misconception 的合成"学生答案"
- 训练数据：已有真实学生错答 + 教师点评（可用 EdX / 开放教辅数据）

用它为 critic 提供**符合真实分布的对抗样本**，直接治疗 MathCog 的 19.8% 幻觉错误（critic 见过类似错，不会胡编）。

---

### Idea 3: **Evidence-Anchored Critic** — 强制证据定位约束

针对 MathCog 的 over-inference (33.5%) 和 hallucination (19.8%)：让 critic 的每个判断**必须引用学生作答中的具体 span**。

- 输出结构：`(claim, verdict, student_span_refs, evidence_strength)`
- 训练：对不可定位到 span 的判断施加高惩罚
- Evaluation：用"引用精度"和"未引用判断率"作二级指标

类似 [[meta-verification]] 但落地到**证据定位**而非逻辑自洽。可把幻觉从 19.8% 降下来。

---

### Idea 4: **Teacher-Style Adapter via Preference Distillation**

架构分层：
- **Base Critic**（找错）— 通用、与教师无关
- **Style Adapter**（LoRA / Prefix）— 每位教师一份

训练信号：
1. 该教师历史批改（评语、扣分决定）
2. TA/DPO 循环：系统给 2 份候选反馈，教师选择、修改
3. Rubric 编辑历史：教师如何微调 rubric 条目

关键：**把 "判错" 与 "表述" 分开学习**。判错是客观的（共享），表述是风格的（分教师）。避免 adapter 影响 critic 准确性。

参考：TrueMark personalization、[[Improving Generative AI Student Feedback DPO]]。

---

### Idea 5: **Verification-as-Reasoning + Meta-Verification for Reliable Generator**

目标 2（reasoner 无错）的训练 pipeline：

1. Base reasoner 用 [[VPPO Save the Good Prefix]] 做 process-supervised RL（PRM 定位首错，reward 只给好前缀）
2. 加入 **meta-verifier loss**：reasoner 自检时识别的 issues 若被 meta-verifier 判为"假问题"，施加负 reward（防自我安慰式反思）
3. DSM-V2 的"三级 + 反 reward hacking 条款"用作 rubric 训练端

产出是一个"越反思越严谨"的 reasoner，而非"反思变长但错误依然"的 reasoner。

---

### Idea 6: **统一学生-LLM 风格的"骨架-填充"双解码**

不是让 verifier 容忍两种风格，而是让 **reasoner 自己生成两种表示**：

1. **Skeleton**：结构化、步骤编号、可被 Step-Graph Critic 消化的形式
2. **Natural surface**：学生风格的自然语言表达

训练：skeleton 用 process-supervised RL 对齐 verifier；natural surface 用模仿学生风格的语言模型约束。判错阶段用 skeleton，呈现/反馈阶段用 natural surface。

这直接回答用户问题 "两者形式风格不同如何统一"：**不统一风格，统一语义骨架**。

**外部佐证（2026-05-06）**：[[AlphaProof Olympiad Formal Math RL]] 在数学证明上把这一思路推到极端——骨架完全 formalize 到 Lean，hard verifier 给出 binary 信号，IMO 银牌验证可行。教育批改场景不能完全 formalize，但**部分 formalize（如答案 ground truth、关键中间量的数值检查）+ 自然语言层 soft critic** 是可借鉴架构。

---

### Idea 7: **Curriculum by Evidential Strength**

MathCog 关键发现：LLM 在 "Vague 证据" 下性能骤降。训练课程：

- Stage 1: Evident 证据样本（高分辨率错误）
- Stage 2: Mixed
- Stage 3: Vague-dominant（需推断省略步骤）

配合 **证据强度作为 verifier 输出字段**（不仅判对错，还报 "此判断基于 Evident / Vague 证据"）。教师可据此决定是否二审。——这直接对接教师工作流，而不仅是离线 benchmark。

---

## 研究路线建议（优先级）

| 优先级 | 方向 | 理由 |
|---|---|---|
| P0 | Idea 3 (Evidence-Anchored) + Idea 7 (Evidential Curriculum) | 直击 MathCog 主要失败模式，数据需求中等，可尽快产出 |
| P0 | Idea 1 (Step-Graph Critic) | 一举解决风格统一与可靠判错两个问题 |
| P1 | Idea 5 (Meta-Verification RL) | 核心是 reasoner 可靠性，工作量大但 differentiating |
| P1 | Idea 2 (Student-Style Sneaky Generator) | 补足训练数据，需真实学生错答集 |
| P2 | Idea 4 (Teacher Adapter) | 产品落地必需，研究创新度中等 |
| P2 | Idea 6 (Skeleton/Surface 双解码) | 最"干净"的统一方案，但训练复杂度高 |

---

## Open Questions

- 步级 critic 是否需要 **domain-specific**（数学 / 物理 / 写作各一套）？还是通用 critic + domain rubric 足够？
- Teacher adapter 是否会让 critic **漂移**（学到老师的偏见/错误）？需要 adapter 与 critic 的稳定性隔离机制。
- 长 CoT（含反复纠错）里，"一次错误后修正" 应该算对还是错？现行 PRM 多数判错，但教学上应正面评价"发现并修正"。需要新 rubric 条目。
- 如何从少量教师样本（冷启动）快速构建 Style Adapter，而不要求上千条标注？
- Evidence strength 标注如何在真实 B 端课堂低成本获取？

## Sources

- [[SPC Self-Play Critic]] — 2025-04
- [[VPPO Save the Good Prefix]] — 2026-01
- [[MathCog Cognitive Skill Diagnosis]] — 2025-04
- [[When LLMs Help and Hurt TAs in Proof Courses]] — 2026-02
- [[Human-Like Grading Unified LLM Framework]] — 2025-10
- [[DeepSeekMath-V2 Self-Verifiable Mathematical Reasoning]] — 2025-11
- [[Rubric-Conditioned LLM Grading]] — 2026-01
- Graph of Verification (arXiv 2506.12509) — DAG-based 结构化验证
- TrueMark (IES, 2026) — teacher-controlled personalization
- [[AlphaProof Olympiad Formal Math RL]] — 形式化 verifier 极点，对 Idea 6 双解码思路提供外部佐证
- [[Welcome to the Era of Experience]] — Silver & Sutton：grounded reward 立场，对 Teacher Adapter / Rubric 路线构成长期张力
