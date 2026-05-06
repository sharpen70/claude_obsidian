---
date: '2026-04-14'
paper: papers/Embarrassingly Simple Self-Distillation Improves Code Generation
rating: 4
tags:
  - topic/self-distillation
  - code-generation
  - self-distillation
  - post-training
type: reading-note
---

# SSD: Embarrassingly Simple Self-Distillation — 阅读笔记

- 论文：[[papers/Embarrassingly Simple Self-Distillation Improves Code Generation]]
- 阅读日期：2026-04-14

## 一句话总结

用模型自己的输出做 fine-tune（无需 verifier/RL），就能大幅提升代码生成能力，核心是通过分布重塑解决"精确-探索冲突"。

## 问题与动机

代码生成中，LLM 的 decoding 面临一个根本矛盾：
- **Locks（锁定位置）**：某些 token 位置需要极高精度（如关键语法、API 名称），温度应低
- **Forks（分叉位置）**：某些位置需要多样性探索（如算法选择、变量命名），温度应高

单一全局温度无法同时满足两者 → **Precision-Exploration Conflict**（见 [[concepts/precision-exploration-conflict]]）

## 方法：SSD（Simple Self-Distillation）

三步流程：

1. **采样**：用 base model 在特定温度 + truncation 设置下采样解答
2. **Fine-tune**：在这些原始输出上做标准监督学习（无需验证正确性）
3. **推理**：用不同的 decoding 参数部署

> [!key-insight] 关键洞察
> 训练数据不需要是"正确答案"。即使是高温下采样的"乱码"输出，SSD 依然有效。
> 机制不是"学习正确解法"，而是**重塑 token 分布**。

## 理论分析

SSD 目标函数可分解为三项：

| 分量 | 作用 |
|------|------|
| Support Compression | 压缩低概率尾部（消除干扰 token） |
| Within-support Reshaping | 在可行 token 间重新分配概率质量 |
| Alignment to Base Model | 保持与原始模型的对齐 |

**重要推论**：
- 训练温度与推理温度**乘法组合**（multiplicatively compose）
- 仅调整 decode 温度（不 fine-tune）**无法**复现 SSD 的增益
- 这说明增益来自训练阶段的分布重塑，而非推理时的参数调整

## 实验与结果

**主要结果（LiveCodeBench v6, pass@1）**：

| 模型 | 基线 | SSD 后 | 提升 |
|------|------|--------|------|
| Qwen3-30B-Instruct | 42.4% | 55.3% | +30.4% 相对提升 |

**其他发现**：
- 增益在**难题上更显著**（hard problems 提升更大）
- pass@5 提升 > pass@1 提升 → 多样性被保留，不是简单地变保守
- 跨模型泛化：在 Qwen 和 Llama 系列、不同规模上均有效（共 5 个模型）
- 极端高温（gibberish 输出）训练仍有提升 → 机制是分布重塑，不是学习正确答案

## 亮点

1. **极简**：无需 verifier、teacher model、RL，只需自采样 + SFT
2. **理论清晰**：精确-探索冲突的分析框架很有启发性
3. **反直觉结论**：乱码数据也能提升性能，颠覆"数据质量决定一切"的直觉
4. 与 RL-based 方法（如 RLHF、GRPO）互补，可叠加使用

## 疑问 / 待深入

- 最优的训练温度和 truncation 参数如何选取？论文是否给出了搜索策略？
- SSD 与 STaR/ReST 等 self-improvement 方法的本质区别是什么？
- 在非代码任务（数学、推理）上是否同样有效？
- "乱码也有效"的边界在哪里？完全随机的输出是否也有效？

## 引用的重要文献

- LiveCodeBench（评测基准）
- Qwen3、Llama（基础模型）
- STaR, ReST（相关 self-improvement 方法）
- Knowledge Distillation 相关工作
