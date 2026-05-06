---
type: concept
title: Tool-Augmented Verifier
tags:
  - topic/verifier-design
  - concept
  - verifier
  - tool-use
confidence: high
updated: '2026-05-06'
---

# Tool-Augmented Verifier

## 定义

Verifier 的"真值"由**外部确定性工具**（代码执行器、定理证明器、数据库、检索系统）给出，而非 LLM 主观判断。

## 代表工作

- **ReVeal** (2506.11442) — 代码 agent 自生成测试 + sandbox 执行 + per-turn dense reward
- **ReTool** (ICLR 2026) — RL 引导 LLM 策略性调用 sandbox code interpreter；RL 后响应长度 -40%
- **TORL** — 直接从 base model 做 tool-integrated RL，无需 SFT 冷启动
- **DeepSeekMath-V2** 在 Lean 路线上也属此类（定理证明器即 verifier）
- **AlphaProof** (Nature 2025) — 把 Lean kernel 与 AlphaZero RL 完整耦合的极致形态；IMO 银牌（见 [[AlphaProof Olympiad Formal Math RL]]）
- **Era of Experience** (Silver & Sutton 2025) — 把 tool-augmented 的思想推到 reward 层：所有 reward 都应来自环境/工具的 grounded 信号（见 [[Welcome to the Era of Experience]]）

## 核心优势

- Verifier ⊇ generator 容易保证（[[generation-verification gap]] 天然正）
- 无 hallucination、无 reward hacking（工具是确定性的）
- 可与 LLM verifier 形成**两级**：工具处理可执行部分，LLM 处理高阶语义

## 相关

- [[ReVeal Self-Evolving Code Agents]]
- [[AlphaProof Olympiad Formal Math RL]]
- [[Welcome to the Era of Experience]]
- [[generation-verification gap]]
