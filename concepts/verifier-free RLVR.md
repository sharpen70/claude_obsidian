---
type: concept
title: Verifier-Free RLVR
tags:
  - topic/verifier-design
  - concept
  - verifier
  - probability-reward
confidence: high
updated: '2026-05-06'
---

# Verifier-Free RLVR

## 定义

不训练、不调用外部 verifier，直接从模型自身概率或自洽性中提取 reward。

## 代表思路

- **RLPR** (2506.18254)：用 LLM 对参考答案的 token 概率做 reward
- **Intuitor** / **Learning to Reason without External Rewards** (ICLR 2026)：self-certainty / 内部置信度作 reward
- **VeriFree**：类似思路

## 意义

- 打破"数学/代码 RLVR"边界，推向通用域
- 不需要人工标注 gold answer 的判别器
- 对 [[generation-verification gap]] 的一种回应：用**内在信号**绕过显式 verifier

## 风险

- 内部概率可能反映风格/流畅度而非正确性
- Reward hacking 更隐蔽（无独立裁判）

## 立场对照（2026-05-06）

注意区分两种"verifier-free"：
- **本概念页讨论的 verifier-free**：用模型**内部信号**（token prob / self-certainty）替代 verifier
- **Silver & Sutton "Era of Experience"** 提出的另一极端：用**环境 grounded reward** 替代 verifier；不是内部信号也不是外部 judge，而是世界本身

后者严格说**不是 verifier-free**——它把 verifier 的位置让给环境/工具。两者都可绕开"训练 LLM verifier"的成本，但风险结构不同：内部信号方案易被流畅度迷惑，grounded reward 易被传感器/环境 hack。

## 相关

- [[RLPR Extrapolating RLVR without Verifiers]]
- [[papers/Learning to Reason without External Rewards]]
- [[Welcome to the Era of Experience]]
