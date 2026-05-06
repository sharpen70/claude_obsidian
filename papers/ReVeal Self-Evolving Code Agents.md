---
type: paper
title: "ReVeal: Self-Evolving Code Agents via Iterative Generation-Verification"
year: 2025
venue: arXiv
tags:
  - topic/verifier-design
  - verifier
  - code-agent
  - tool-verification
  - RL
status: skim
url: https://arxiv.org/html/2506.11442v1
date_published: 2025-06
confidence: high
---

# ReVeal

## 核心思路

多轮 RL 框架，**交替** code generation 与 **显式 self-verification + tool-based evaluation**。LLM 自己生成测试用例，调用外部工具获得精确反馈，用 per-turn dense reward 的定制 RL 算法训练。

## 关键机制

- **verifier = 可执行工具**：真值来自 sandbox，不是 LLM 主观判断
- generator 与 verifier 能力共同进化
- dense reward 降低 credit assignment 难度

## 意义

示范了 [[tool-augmented verifier]] 模式：verifier 不必是神经网络，**代码执行器就是最可靠的 verifier**。与 DeepSeekMath-V2 形成对比——一个靠 LLM verifier，一个靠执行器。

## 相关

- [[tool-augmented verifier]]
- [[generation-verification gap]]
