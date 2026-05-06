---
type: synthesis
title: "Research: Verifier Design for LLM Optimization (2026)"
created: 2026-04-20
updated: 2026-05-06
tags:
  - topic/verifier-design
  - research
  - verifier
  - RLVR
  - RLHF
  - synthesis
status: developing
related:
  - "[[DeepSeekMath-V2 Self-Verifiable Mathematical Reasoning]]"
  - "[[ThinkPRM Process Reward Models That Think]]"
  - "[[Rubrics as Rewards RL Beyond Verifiable Domains]]"
  - "[[RLPR Extrapolating RLVR without Verifiers]]"
  - "[[Alternating RL Rubric-Based Reward Modeling]]"
  - "[[ReVeal Self-Evolving Code Agents]]"
  - "[[generation-verification gap]]"
  - "[[meta-verification]]"
  - "[[process reward model]]"
  - "[[rubric as reward]]"
  - "[[verifier-free RLVR]]"
  - "[[tool-augmented verifier]]"
  - "[[LLM-as-judge bias]]"
sources:
  - https://arxiv.org/abs/2511.22570
  - https://arxiv.org/abs/2504.16828
  - https://arxiv.org/abs/2506.18254
  - https://arxiv.org/html/2507.17746v2
  - https://arxiv.org/abs/2602.01511
  - https://arxiv.org/html/2506.11442v1
---

# Research: Verifier Design for LLM Optimization (2026)

## Overview

围绕种子论文 [[DeepSeekMath-V2 Self-Verifiable Mathematical Reasoning]] (arXiv 2511.22570, 2025-11) 展开，调研 2025 末 – 2026 初关于"如何构建有效 verifier"的新思路。核心判断：**verifier 正在从 scalar 判别器演化为可推理、可审计、可协同演化的子系统**，并在不同维度（reasoning chain、tool、rubric、probability）上形成多条并行路线。

## Key Findings

### 1. Verifier 自身学会思考：从分类器到推理者 (Source: [[ThinkPRM Process Reward Models That Think]])

ThinkPRM 把 reward modeling 重新定义为推理任务——对每一步生成**验证 CoT**。仅用 PRM800K 的 1% 标注即超过判别式 PRM 与 LLM-as-Judge。含义：大模型时代，**判别式 PRM 在数据效率上劣势明显**，生成式/推理式 PRM 将成主流。

### 2. Verifier 的 Verifier：Meta-Verification 抑制 verifier reward hacking (Source: [[DeepSeekMath-V2 Self-Verifiable Mathematical Reasoning]])

DeepSeekMath-V2 识别出一个被忽视的 failure mode：verifier 可在正确 proof 上 **hallucinate** 错误并仍获分奖励。解法是二级 meta-verifier 检查 issue 真实性与逻辑支撑，把质量从 0.85 推到 0.96。含义：未来 verifier 的输出不再是 scalar，而是 **(critique, score, evidence)** 三元组，每一项可被进一步审计。

### 3. 必须 Scale Verification Compute 维持 Generation-Verification Gap (Source: [[DeepSeekMath-V2 Self-Verifiable Mathematical Reasoning]], [[generation-verification gap]])

Generator 变强后，verifier 若不同步增强，[[generation-verification gap]] 消失，RL 信号失效。DSM-V2 的工程方案：用扩大 verification compute 自动标注 hard-to-verify 样本，持续为 verifier 提供新训练信号。这把 "verifier 训练" 从一次性过程变成 **co-evolution loop**。

### 4. Tool-Augmented Verifier：让外部工具当裁判 (Source: [[ReVeal Self-Evolving Code Agents]])

ReVeal、ReTool、TORL 系列把 verifier **外包给确定性工具**（code sandbox、定理证明器）。gap 天然为正，无 hallucination；配合 per-turn dense reward 极大降低 credit assignment 难度。实战上 ReTool RL 后响应长度降 40%，表明工具 verifier 同时治理了质量与冗长。

### 5. Rubrics as Rewards：把非可验证域变得可验证 (Source: [[Rubrics as Rewards RL Beyond Verifiable Domains]], [[Alternating RL Rubric-Based Reward Modeling]])

RaR 用 **checklist 式结构化 rubric** 取代 scalar RM。HealthBench +31%，GPQA-Diamond +7%。进一步 Alternating-RL 让 judge **自己学会生成 rubric**，与 policy 交替优化。Chasing the Tail (2509.21500) 把 rubric 翻译为**可执行 Judge Code**——rubric + tool-verifier 的混合形态。

### 6. Verifier-Free：用模型自身概率当 reward (Source: [[RLPR Extrapolating RLVR without Verifiers]], [[verifier-free RLVR]])

RLPR 直接用 LLM 对参考答案的 token 概率做 reward，胜过 verifier-dependent baseline。与 Intuitor/self-certainty 同路。**另一极端**：不需要任何外部裁判。代价：reward hacking 更隐蔽，依赖先验模型质量。

### 7. 理论支撑：Verifier-Based 优于 Verifier-Free (Source: arXiv 2411.19477; RAND / 相关 scaling-law 工作)

Scaling-law 层面：给定固定 compute，verifier-based 在 test-time budget 增长时 **asymptotically 优于 verifier-free**。关键机制是针对 dense process-based verifier 的搜索。这与 RLPR 的结论并不冲突——RLPR 在**无 verifier 的领域**显著占优，但一旦可以训练 verifier，verifier-based 天花板更高。

### 8. Formal vs Soft Verifier：Verifier 设计谱系的两个极点（新增 2026-05-06；Source: [[AlphaProof Olympiad Formal Math RL]], [[DeepSeekMath-V2 Self-Verifiable Mathematical Reasoning]]）

| 维度 | Formal / Hard Verifier (AlphaProof) | Soft / Learned Verifier (DSM-V2) |
|---|---|---|
| 实现 | Lean kernel 机械验证每一步 | 学习型 meta-verifier 二级审查 |
| Hallucination 率 | 0（kernel 不会撒谎） | 非零，需 meta-verification 抑制 |
| 覆盖面 | 仅可 formalize 的命题（数学/代码可，组合/教育/主观题难） | 任意自然语言推理 |
| 训练动力学 | AlphaZero 自对弈，奖励永远 grounded | scale verification compute 自动标注 + meta-verifier loop |
| 算力 | 单题 GPU-hour 级搜索预算 | 推理时长 CoT，训练成本中等 |
| IMO 表现 | 银牌（4/6） | DSM-V2 同样达竞赛级 |

**含义**：两条路线**不是替代关系而是分层关系**——能 formalize 的领域应走 hard 路线（信号最干净），不能 formalize 的领域必须靠 soft + meta-verification。教育批改属后者，但 AlphaProof 的 grounding 思想（每步对应可机械检验的"骨架"）启发 [[Robust Reasoning for Education Grading]] Idea 6（Skeleton/Surface 双解码）的设计：自然语言层用 soft critic，骨架层尽可能 formalize。

### 9. Position 拓展：Era of Experience 的激进立场（新增 2026-05-06；Source: [[Welcome to the Era of Experience]]）

Silver & Sutton (2025) 主张所有 reward 应来自**环境信号**而非人类评分，挑战 RaR / LLM-as-judge / RLHF 整条线。在 verifier 设计语境下，这相当于 **Q4（verifier-free RLVR）的极端答案**：不是用模型概率代替 verifier，而是把 verifier 整体让位给环境/工具。教育批改场景部分冲突——教师风格不可完全 ground 到环境信号，但 Lean / 单元测试 / 数据库查询可作为 grounded 子模块。这条立场主要影响我们对 [[rubric as reward]] 的态度：**rubric 是 surrogate，长期需要至少部分 grounded 信号兜底**。

## Key Entities

- **DeepSeek-AI** — DeepSeekMath-V2 作者；推动 meta-verification 概念
- **OpenAI** — Let's Verify Step by Step 奠基 PRM
- **Meta AI** — Rubric-based Benchmarking & RL for Instruction Following

## Key Concepts

- [[generation-verification gap]] — 自改进训练的理论基石
- [[meta-verification]] — 防 verifier hallucination
- [[process reward model]] — 步级评分的生成式 verifier
- [[rubric as reward]] — 结构化、可审计的 reward
- [[verifier-free RLVR]] — 用内部概率/自洽性绕开外部 verifier
- [[tool-augmented verifier]] — 外部工具即 verifier
- [[LLM-as-judge bias]] — judge 的系统性偏差

## Contradictions

- **"要 verifier" vs. "不要 verifier"**：RLPR 证明 verifier-free 可推广到通用域；而 scaling-law 分析显示 verifier-based 长期更好。**解释**：无 gold answer 的域里 verifier-free 是补位，可获 verifier 的域中仍首选 verifier-based（两者并非竞争，而是分层）。
- **"单次训练 verifier" vs. "持续 co-evolve"**：DSM-V2 的立场是后者。早期 PRM 工作多是前者。证据：DSM-V2 IMO 金牌来自持续标注新 hard-to-verify 样本。

## Open Questions

- Meta-verifier 是否还需要 meta-meta-verifier？递归会停在哪一层？
- 生成式 verifier 的推理成本（长 CoT）vs. 判别式效率：best-of-N 场景的真实盈亏点？
- Rubric 自生成是否会与 policy 发生 reward gaming（judge 学到 "easier-to-satisfy" rubric）？Alternating-RL 的稳定性需更多独立验证。
- Verifier-free RLVR 在 **out-of-distribution** 推理任务上是否仍有效？
- **（更新 2026-05-06）** 不同路线（PRM / rubric / tool / formal / probability / grounded environment）的组合而非替代：2026 之后的统一框架会长什么样？AlphaProof + DSM-V2 + Era of Experience 三条线索表明终态可能是**分层架构**——hard verifier 处理可 formalize 的核心、soft verifier + meta 处理自然语言层、grounded reward 处理与现实接口的层。
- **（新）** 教育批改是 soft verifier 不可避免的领域，能否借鉴 AlphaProof 把"骨架"部分 formalize？这是 Idea 6（Skeleton/Surface 双解码）的核心赌注。

## Sources

- [[DeepSeekMath-V2 Self-Verifiable Mathematical Reasoning]] — 2025-11-27 (seed)
- [[ThinkPRM Process Reward Models That Think]] — 2025-04
- [[Rubrics as Rewards RL Beyond Verifiable Domains]] — 2025-07
- [[RLPR Extrapolating RLVR without Verifiers]] — 2025-06
- [[Alternating RL Rubric-Based Reward Modeling]] — 2026-02
- [[ReVeal Self-Evolving Code Agents]] — 2025-06
- [[AlphaProof Olympiad Formal Math RL]] — Nature 2025-11（formal verifier 极点）
- [[Welcome to the Era of Experience]] — Silver & Sutton 2025（grounded reward 立场）
- *Scaling LLM Test-Time Compute* (arXiv 2408.03314) — verifier-based scaling-law
- *Theoretical Modeling of LLM Self-Improvement via Solver-Verifier Gap* (arXiv 2507.00075)
- *Chasing the Tail: Effective Rubric-based Reward Modeling* (arXiv 2509.21500)
- *PRISM* (arXiv 2603.02479) — PRM-guided inference
