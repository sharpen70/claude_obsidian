---
type: paper
title: "SPC: Evolving Self-Play Critic via Adversarial Games for LLM Reasoning"
year: 2025
venue: arXiv
tags:
  - topic/robust-reasoning-edu
  - verifier
  - critic
  - self-play
  - error-localization
  - RL
status: skim
url: https://arxiv.org/html/2504.19162
date_published: 2025-04
confidence: high
---

# SPC: Self-Play Critic

## 核心设置

两个 copy 对抗：
- **Sneaky Generator** — 专门把正确步骤改造为**难以察觉的错误**
- **Critic** — 判断每一步对错

两者 RL 交替训练，类似 AlphaGo-style self-play。

## Sneaky Generator 训练

- Init：SFT on PRM800K 正确/错误步骤对，GPT-4 给出 5 种 error type 的 CoT 转换样本
- Validity：原步骤 ≥75% 通过率 → sneaky 变体 →0%（即"能骗过 solver"）
- RL reward：+1 if critic fooled, -1 if detected

## Critic 训练

- Init：DeepSeek-R1-Distill-Qwen-7B 生成步级分析，GPT-4o 标准化
- RL reward：+1 正确识别，-1 漏检
- 非对称策略：第二轮用更新后的 generator 对抗原 critic

## 结果

- ProcessBench 70.8 → 77.7
- PRM800K 71.0 → 75.8
- DeltaBench 54.9 → 60.5
- 辅助 MATH500 test-time search：94.0 （超过 SOTA PRM 91.8）

## 为何对教育场景重要

**学生错误正是"自然的 sneaky sample"** — 细微、语言层面貌似合理、局部连贯。SPC 把"合成难错误"当作训练数据源的做法，可迁移为"合成学生式错误"训练教育 verifier。

## 相关

- [[analysis/Robust Reasoning for Education Grading]]
- [[ThinkPRM Process Reward Models That Think]]
- [[process reward model]]
