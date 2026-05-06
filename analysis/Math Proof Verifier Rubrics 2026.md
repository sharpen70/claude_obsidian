---
type: synthesis
title: "数学/证明推理 Verifier 的 Rubric 设计（2026）"
created: 2026-04-20
updated: 2026-05-06
tags:
  - topic/verifier-design
  - synthesis
  - verifier
  - math-proof
  - rubric
status: developing
related:
  - "[[analysis/Verifier Design for LLM Optimization 2026]]"
  - "[[DeepSeekMath-V2 Self-Verifiable Mathematical Reasoning]]"
  - "[[Reliable Fine-Grained Evaluation of Natural Language Math Proofs]]"
  - "[[REFGRADER Automated Grading of Math Proofs]]"
  - "[[Scaling Generative Verifiers for Math Proof Verification]]"
  - "[[Rubric-Conditioned LLM Grading]]"
  - "[[ThinkPRM Process Reward Models That Think]]"
  - "[[rubric as reward]]"
  - "[[LLM-as-judge bias]]"
---

# 数学/证明推理 Verifier 的 Rubric 设计（2026）

## Overview

对 [[analysis/Verifier Design for LLM Optimization 2026]] 在"数学证明"切面的深入。汇总 2025–2026 工作里被明确验证有效的 rubric 设计范式。

## 主要 Rubric 范式

### 1. DeepSeekMath-V2 三级分类（0 / 0.5 / 1）

| 分数 | 标准 |
|------|------|
| **1** | 完全正确，所有步骤执行无误且清晰呈现 |
| **0.5** | 总体正确，但有细节省略或小错误 |
| **0** | 未真正解决问题、存在致命错误、或严重缺漏 |

**关键反 reward hacking 条款**：引用论文结论不能豁免证明责任。当且仅当解答同时给出所引论点的完整证明时才可得 1 分。

优点：训练信号稳定、标注门槛低。缺点：分辨率不足，难以区分"部分进展"的程度。

### 2. ProofBench / GIMO — 0–7 七点制

对齐 IMO/Putnam 真实评分传统。**problem-specific marking scheme** 三要素：

- **Key checkpoints** — 加分项（关键步骤、必要引理）
- **Deduction criteria** — 扣分项（gap、错误、论证不足）
- **Trivial cases** — 不得分声明

阈值 ≥ 6 判定为"正确"（binarize 用）。人类专家将 marking scheme 当"详细参考"而非僵化 checklist，允许 alternative approach。

见 [[Reliable Fine-Grained Evaluation of Natural Language Math Proofs]]、[[Scaling Generative Verifiers for Math Proof Verification]]。

### 3. PRM / ThinkPRM 步级 rubric

不是给整证明一个分数，而是对每步生成**验证 CoT** 并判断 valid / invalid / redundant。对应 ProcessBench 类步级数据集。

### 4. AlphaProof / Lean — 形式化 binary rubric（新增 2026-05-06）

不再有"几分"概念：每个 Lean 证明要么被 kernel 接受（reward = 1）要么拒绝（reward = 0）。是 rubric 设计的极端形态——
- **rubric 由形式系统本身给定**，无人类解释空间，杜绝 over/under-crediting
- **代价**：必须先把命题 formalize 成 Lean，自然语言奥数题的 auto-formalization 是另一研究问题
- **与三级/七点制的关系**：AlphaProof 的 binary 信号在训练 RL agent 时极干净，但**不能用于评估自然语言证明的部分进展**——后者仍需 DSM-V2 三级或 GIMO 七点制
- **混合启示**：可考虑"形式化骨架（Lean 验证）+ 自然语言层（rubric 评分）"的双层架构（与 [[Robust Reasoning for Education Grading]] Idea 6 同源）

见 [[AlphaProof Olympiad Formal Math RL]]。

## 两类系统性评分错误（50 失败案例统计）

- **Over-crediting (~10.8%)**：被表面启发式 / 漂亮语言迷惑
- **Under-crediting (~12.2%)**：对早期小错过度惩罚 / 要求过度微观论证

algebra 与 geometry 尤甚。（Source: [[Reliable Fine-Grained Evaluation of Natural Language Math Proofs]]）

## 关键设计原则（跨文献）

| 原则 | 来源 |
|------|------|
| 正确答案 ≠ 正确推理，必须独立审核推理链 | [[DeepSeekMath-V2 Self-Verifiable Mathematical Reasoning]] |
| Verifier 输出 `(critique, score, evidence)` 三元组，每项可审计 | DSM-V2 meta-verification |
| **Problem-specific rubric > 通用 rubric**（专家 rubric 相关系数 0.874） | [[Rubric-Conditioned LLM Grading]] |
| **LLM 生成 rubric ≈ 专家 rubric**，可作 scalable 代理但需抽检 | 同上 |
| 每一步必须显式解释，否则默认"无法解释"而扣分 | GIMO |
| Final-answer precision 作辅助维度，区分"真懂数学"vs"风格钻营" | [[Scaling Generative Verifiers for Math Proof Verification]] |
| **Rubric 训练时塑造 verifier** 比 inference 时填 context 更有效 | 同上 |

## Key Findings

1. **三级 vs 七点**：训练用三级（信号稳、标注可扩展），评估/对标竞赛用七点（分辨率高、对齐人类）。DSM-V2 选了前者做 RL reward；学术 benchmark 普遍用后者做评估。

2. **Rubric 必须 problem-specific**。通用 rubric 几乎没价值；给 verifier 一个领域 schema 才能拿到 0.87+ 的人工相关性。

3. **反 reward hacking 的 rubric 条款是必需的**。DSM-V2 的"不得用引用代替证明"、GIMO 的"未解释即扣分"都是对 LLM 已知钻营模式的对抗条款。

4. **Agentic workflow 兴起**。[[REFGRADER Automated Grading of Math Proofs]] 把 grading 拆成 rubric 提取 + 步骤分割 + 逐步评分 + 汇总多个 agent，比单 prompt LLM-as-judge 更可控。

## Open Questions

- 七点制评分的训练信号：连续化 reward (`1 - |s'-s|/7`) 是否比三级更好？目前 DSM-V2 选三级可能是**标注成本**驱动，而非信号质量驱动。
- LLM 生成的 rubric 在**高难度竞赛题**上是否仍接近专家？既有工作多在本科及以下题目验证。
- Rubric + 形式化证明器（Lean）的混合：rubric 给出软约束，Lean 提供硬验证，如何组合最优？**部分回答（2026-05-06）**：[[AlphaProof Olympiad Formal Math RL]] 证明纯 Lean 路线在 IMO 银牌可行；下一问是 auto-formalization 失败的题（含组合、几何叙述题）如何 fallback 到 soft rubric。
- Over/under-crediting 偏差是否可通过**对抗合成样本**（专门制造漂亮但错误的证明）来减少？

## Sources

- [[DeepSeekMath-V2 Self-Verifiable Mathematical Reasoning]] — 2025-11
- [[Reliable Fine-Grained Evaluation of Natural Language Math Proofs]] — 2025-10
- [[REFGRADER Automated Grading of Math Proofs]] — 2025-10
- [[Scaling Generative Verifiers for Math Proof Verification]] — 2025-11
- [[Rubric-Conditioned LLM Grading]] — 2026-01
- [[ThinkPRM Process Reward Models That Think]] — 2025-04
- [[AlphaProof Olympiad Formal Math RL]] — Nature 2025-11（形式化 binary rubric 极点）
