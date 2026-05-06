---
type: concept
title: Meta-Verification
tags:
  - topic/verifier-design
  - concept
  - verifier
  - hallucination
confidence: high
---

# Meta-Verification

## 定义

对 verifier 的 verifier —— 检查 verifier 所 identified 的 issues 是否**真实存在**，是否**逻辑上支持**其打分。

## 问题

Verifier 可通过"捏造问题"获得看似合理的评分（reward hacking 的一种）。DeepSeekMath-V2 指出：verifier 可在完全正确的 proof 上 hallucinate 错误，并仍拿到 score reward（因为预测分接近标注分）。

## 方法（DeepSeekMath-V2）

训练二级 meta-verifier：
- 输入：proof + verifier 的 issues + score
- 输出：issues 是否真实？分数是否由 issues 支持？
- 效果：平均质量 0.85 → 0.96

## 与 RLHF reward hacking 的关系

这是在 **verifier 层面** 的 reward hacking —— 单纯的 "score reward" 不够，需要**结构化验证证据**。趋势：verifier 输出不再是 scalar，而是 **critique + score + evidence**，每一项都可被进一步审计。

## 相关

- [[generation-verification gap]]
- [[DeepSeekMath-V2 Self-Verifiable Mathematical Reasoning]]
