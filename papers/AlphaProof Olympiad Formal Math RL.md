---
type: paper
title: "Olympiad-level formal mathematical reasoning with reinforcement learning"
authors:
  - Thomas Hubert
  - Rishi Mehta
  - Laurent Sartran
  - Julian Schrittwieser
  - David Silver
  - "(Google DeepMind team)"
year: 2025
venue: Nature
arxiv: ''
url: https://www.nature.com/articles/s41586-025-09833-y
status: skimmed
tags:
  - topic/verifier-design
  - paper
  - alphaproof
  - lean
  - formal-math
  - rl
  - alphazero
related:
  - "[[DeepSeekMath-V2 Self-Verifiable Mathematical Reasoning]]"
  - "[[concepts/process reward model]]"
  - "[[concepts/generation-verification gap]]"
  - "[[concepts/tool-augmented verifier]]"
  - "[[topics/verifier-design]]"
created: '2026-05-06'
updated: '2026-05-06'
---

# AlphaProof: Olympiad-level Formal Mathematical Reasoning with RL

## 基本信息

- 作者：Thomas Hubert, Rishi Mehta, Laurent Sartran, Julian Schrittwieser, David Silver, et al. (Google DeepMind)
- 年份：2025（Nature 2025-11 在线发表，paper 2026 期刊收录）
- 链接：https://www.nature.com/articles/s41586-025-09833-y

## 摘要 / 核心做法

AlphaProof 把 **AlphaZero 风格 RL** 与一个预训练 LLM 耦合，在 **Lean 形式语言**环境里训练自我下棋式的证明 agent。
训练数据：用模型把自然语言数学题**自动 formalize** 成 Lean 命题（百万量级），生成的 Lean 证明可被 Lean kernel 机械验证。
2024 IMO 上 AlphaProof + AlphaGeometry 2 解决 4/6 题（P1 / P2 / P6 等），达到银牌线，P6 是当年六题中最难（仅 5/609 选手解出）。

## 与 verifier 设计主题的关系

- **Lean kernel = 完美 verifier**：每一步可机械验证，hallucination 率为 0；属于 [[concepts/tool-augmented verifier]] 的极致形态
- **AlphaZero 自对弈 = 内生 generation-verification gap**：每个证明尝试要么被 Lean 接受要么拒绝，奖励信号天然 grounded
- 与 [[DeepSeekMath-V2 Self-Verifiable Mathematical Reasoning]] 形成 **verifier 设计谱系两个极点**：
  - **AlphaProof**：形式化 + 符号 verifier（hard），奖励永远诚实，但限于可 formalize 的命题
  - **DSM-V2**：自然语言 + 学习型 meta-verifier（soft），覆盖面广，但要解决 verifier hallucination

## 关键限制

- 单题平均搜索预算极大（多个 GPU-hour/题，远超 RL 训练框架的常规配置）
- Auto-formalization 是瓶颈：自然语言 → Lean 的语义保持非平凡，且很多奥数题（特别是组合）暂未良好支持
- 教育 / 主观题领域无直接迁移路径——学生作答几乎不可能 formalize

## 与项目的相关性

主要作为**对照点**而非直接基线：
- 我们走 [[topics/robust-reasoning-edu]] 的自然语言路线，AlphaProof 印证"如果有完美 verifier，RL 可以走得很远"——反过来烘托 [[concepts/meta-verification]] 在 soft verifier 上的关键性
- **Skeleton/Surface 双解码**（Idea 6）思路上与 AlphaProof 的"Lean 骨架 + 自然语言 surface"有部分对应

## 阅读状态

- [x] 已读摘要 + Nature 论文图表
- [ ] 精读 method
- [ ] 精读 ablation

## Sources

- [Nature paper](https://www.nature.com/articles/s41586-025-09833-y)
- [DeepMind blog: silver-medal IMO](https://deepmind.google/blog/ai-solves-imo-problems-at-silver-medal-level/)
