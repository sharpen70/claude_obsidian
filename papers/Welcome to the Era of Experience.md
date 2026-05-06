---
type: paper
title: "Welcome to the Era of Experience"
authors:
  - David Silver
  - Richard S. Sutton
year: 2025
venue: "MIT Press, Designing an Intelligence (ed. G. Konidaris) — to appear"
url: https://storage.googleapis.com/deepmind-media/Era-of-Experience%20/The%20Era%20of%20Experience%20Paper.pdf
status: skimmed
tags:
  - topic/verifier-design
  - paper
  - position
  - rl
  - reward-design
related:
  - "[[concepts/rubric as reward]]"
  - "[[concepts/LLM-as-judge bias]]"
  - "[[concepts/verifier-free RLVR]]"
  - "[[concepts/tool-augmented verifier]]"
  - "[[topics/verifier-design]]"
created: '2026-05-06'
updated: '2026-05-06'
---

# Welcome to the Era of Experience

## 基本信息

- 作者：David Silver, Richard S. Sutton
- 年份：2025（即将刊载于 MIT Press *Designing an Intelligence*）
- PDF：https://storage.googleapis.com/deepmind-media/Era-of-Experience%20/The%20Era%20of%20Experience%20Paper.pdf

## 立场（position paper）

下一代 AI agent 的能力来源应**从"消化人类数据"转向"在环境中生成经验"**。四要素：

1. **Grounding** — 与真实世界互动，而非纯文本
2. **Online action-perception loop** — 持续学习而非单次训练
3. **Embodiment** — 物理或软件 agent 形态
4. **Grounded reward** — 来自环境的可测信号（心率、CO₂、API 返回结果），而非人类评分

## 关键论点（与 verifier 设计正面相关）

- **挑战 LLM-as-judge 与 RLHF 范式**：人类评分本质是 surrogate，会被 reward hacking。grounded reward 是绕过这一陷阱的根本路径
- **挑战 rubric-as-reward**：rubric 本质仍是人类先验的代理，长程能力发现需要 agent 自己发现新维度
- 与 [[concepts/tool-augmented verifier]] 一致：环境/工具的返回值即 reward；与 [[papers/AlphaProof Olympiad Formal Math RL]] 同源——Lean kernel 就是一种 grounded reward

## 引用文献中的批评

- [Grounded rewards commentary (Noumenal)](https://www.noumenal.ai/post/grounded-rewards-in-the-era-of-experience-a-commentary)：grounded reward 在"主观/伦理/审美"维度上无信号
- [Alignment Forum: 未解的对齐问题](https://www.alignmentforum.org/posts/TCGgiJAinGgcMEByt/the-era-of-experience-has-an-unsolved-technical-alignment)：grounded reward 仍可被 reward hacked（agent 学会修改传感器而非真实优化）

## 与项目的相关性

- 项目目标 2（reasoner 真正无错）天然亲合 grounded reward 立场——Lean / 单元测试 / 数据库查询都是潜在信号
- 但教育批改场景**部分冲突**：教师风格与学习目标本质包含人类主观维度，无法完全 ground 到环境信号 → 我们的 [[concepts/rubric as reward]] + teacher adapter 路线在此立场下需要"混合 grounded + 人类信号"的论证
- 强化对 [[topics/verifier-design]] Open Q4（verifier-free RLVR 的边界）的讨论：Silver 这条路线是 Q4 的极端立场

## 阅读状态

- [x] 已读全文一遍
- [ ] 整理与项目目标 1/2 的具体冲突点

## Sources

- [Era of Experience PDF](https://storage.googleapis.com/deepmind-media/Era-of-Experience%20/The%20Era%20of%20Experience%20Paper.pdf)
- [Noumenal commentary](https://www.noumenal.ai/post/grounded-rewards-in-the-era-of-experience-a-commentary)
- [Alignment Forum critique](https://www.alignmentforum.org/posts/TCGgiJAinGgcMEByt/the-era-of-experience-has-an-unsolved-technical-alignment)
