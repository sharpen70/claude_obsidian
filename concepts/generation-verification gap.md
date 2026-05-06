---
type: concept
title: Generation-Verification Gap
tags:
  - topic/verifier-design
  - concept
  - verifier
  - self-improvement
confidence: high
updated: '2026-05-06'
---

# Generation-Verification Gap

## 定义

同一模型作为 **生成器** 和 **验证器** 的能力差：若 verify 比 generate 容易，gap 为正，自我改进可行。

## 为什么重要

- Self-improvement 训练动力学的理论基石（参见 arXiv 2507.00075 Solver-Verifier Gap）
- 当 generator 越来越强，若 verifier 不同步增强，gap 消失，信号失效
- DeepSeekMath-V2 的关键工程结论：必须 **scale verification compute** 自动标注 hard-to-verify 样本，持续把 verifier 拉回前沿

## 2026 新思路

1. **Meta-verification**（DeepSeekMath-V2）：防止 verifier 为了高分编造不存在的 issues
2. **Verifier CoT / think**（ThinkPRM）：让 verifier 也做长推理，不是分类器
3. **Tool-based verifier**（ReVeal）：外部工具=永远比 generator 强的 verifier
4. **形式化 verifier**（[[AlphaProof Olympiad Formal Math RL]]）：Lean kernel 让 gap 在可 formalize 的命题上**永远为正**，AlphaZero RL 自对弈持续利用这一 gap，是 self-improvement 路线的极端实现

## 相关

- [[meta-verification]]
- [[process reward model]]
- [[DeepSeekMath-V2 Self-Verifiable Mathematical Reasoning]]
- [[AlphaProof Olympiad Formal Math RL]]
