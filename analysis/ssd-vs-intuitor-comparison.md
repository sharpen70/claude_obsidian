---
date: '2026-04-16'
papers:
  - papers/Embarrassingly Simple Self-Distillation Improves Code Generation
  - papers/Learning to Reason without External Rewards
tags:
  - topic/self-distillation
  - code-generation
  - self-improvement
  - self-distillation
  - RLIF
  - comparison
type: analysis
---

# SSD vs Intuitor — 无监督自我提升方法对比分析

- 日期：2026-04-16
- 论文 A：[[papers/Embarrassingly Simple Self-Distillation Improves Code Generation]] — SSD (arXiv 2604.01193)
- 论文 B：[[papers/Learning to Reason without External Rewards]] — Intuitor (arXiv 2505.19590, ICLR 2026)

---

## 一句话定位

| | SSD | Intuitor |
|---|---|---|
| **核心主张** | 自采样 SFT 即可重塑分布，无需任何奖励信号 | 用模型自身置信度（self-certainty）作为 RL 奖励，无需外部 verifier |
| **训练范式** | 监督学习（SFT） | 强化学习（GRPO 变体） |
| **目标任务** | 代码生成 | 数学推理 → 泛化到代码 |

---

## 方法本质对比

### SSD：分布重塑视角

SSD 的核心不是"学习正确答案"，而是通过 SFT 改变 token 概率分布：

```
P_base(x) → [高温采样 + SFT] → P_ssd(x)
  - Locks 位置：尾部压缩，精度提升
  - Forks 位置：有效多样性保留
```

训练目标可分解为三项：Support Compression + Within-support Reshaping + Alignment to Base。
**关键推论**：训练温度与推理温度乘法组合，增益来自权重更新，而非推理时参数调整。

### Intuitor：内部奖励 RL 视角

Intuitor 用 self-certainty 替换 GRPO 中的外部奖励：

```
self-certainty = avg KL(Uniform || P_model(token_i | context))
```

直觉：模型对自己输出越"确定"（分布越尖锐），self-certainty 越高。用这个信号做 policy gradient，驱动模型生成更"自信"的推理链。

> [!warning] Reward Hacking 风险
> 离线版本（offline self-certainty）在训练约 100 步后崩溃——模型学会在末尾附加已解决的问题来刷高置信度。在线版本通过实时计算避免了这一问题。

---

## 核心差异：监督信号的来源

```
外部监督 ←————————————————————→ 无监督
    |                                |
  GRPO                           SSD / Intuitor
(需要 verifier)              (不需要外部奖励)
                    |
                Intuitor
          (self-certainty 作为内部奖励)
                    |
                  SSD
          (完全无奖励，纯 SFT)
```

SSD 比 Intuitor 更"极简"：连内部奖励信号都不需要，直接用原始采样输出做 SFT。

---

## 实验结果对比

### 代码生成（LiveCodeBench）

| 方法 | 模型 | 基线 | 训练后 | 提升 |
|------|------|------|--------|------|
| SSD | Qwen3-30B-Instruct | 42.4% | 55.3% | +30.4% 相对 |
| Intuitor | Qwen2.5-3B (训练于 MATH) | 8.5% | 15.3% | +80% 相对（OOD！）|

> [!note] 注意：两者不可直接比较
> - SSD 在代码数据上训练，Intuitor 在数学数据上训练后泛化到代码（OOD）
> - 模型规模差异巨大（30B vs 3B）
> - Intuitor 的代码提升是"意外收获"，SSD 的代码提升是"主要目标"

### 数学推理（Intuitor 主战场）

| 方法 | GSM8K | MATH500 |
|------|-------|---------|
| GRPO（有外部奖励） | 82.6% | 63.6% |
| Intuitor（无外部奖励） | 79.2% | 61.2% |
| 差距 | -3.4% | -2.4% |

Intuitor 在主任务上略逊于有监督的 GRPO，但差距很小（~3%），且在 OOD 任务上反超。

---

## 关键洞察对比

### SSD 的反直觉发现
- **乱码训练数据也有效**：完全高温采样的"乱码"输出做 SFT 仍能提升性能
- 说明机制是分布重塑，而非内容学习
- pass@5 提升 > pass@1 提升 → 多样性未被牺牲

### Intuitor 的反直觉发现
- **无外部奖励的 RL 可以有效**：self-certainty 这个纯内部信号足以驱动推理提升
- **OOD 泛化优于有监督方法**：在代码任务上超过 GRPO（15.3% vs 8.5%），尽管从未在代码上训练
- 说明 self-certainty 优化的是通用推理能力，而非任务特定技巧

---

## 方法互补性分析

两者解决的是**同一问题的不同层面**：

| 维度 | SSD | Intuitor |
|------|-----|----------|
| 解决的核心问题 | 如何在无 verifier 下做 SFT | 如何在无 verifier 下做 RL |
| 训练范式 | SFT（监督学习） | RL（策略梯度） |
| 奖励信号 | 无（直接用采样输出） | 有（self-certainty） |
| 理论解释 | 分布重塑（Locks/Forks） | 内部置信度优化 |
| 主要任务 | 代码生成 | 数学推理 |
| OOD 泛化 | 未重点研究 | 显著优势 |
| 基础设施成本 | 极低（只需 SFT） | 低（需要 RL 训练循环） |
| Reward hacking 风险 | 无 | 有（需在线计算规避） |

### 可以叠加吗？

理论上可以：
1. 先用 SSD 做分布重塑（SFT 阶段）
2. 再用 Intuitor 做 RL 精调（RL 阶段）

SSD 的分析本身也指出与 GRPO 可叠加，Intuitor 作为 GRPO 的无监督替代，组合路径是：`SSD → Intuitor` 或 `SSD → GRPO`。

---

## 开放问题

> [!gap] 两篇论文共同留下的问题
> 1. **迭代有效性**：多轮 SSD 或多轮 Intuitor 是否持续有效，还是会饱和/退化？
> 2. **SSD + Intuitor 组合**：先 SSD 后 Intuitor 是否有叠加增益？
> 3. **self-certainty 的本质**：它究竟在优化什么？是否等价于某种隐式的 reward shaping？
> 4. **SSD 的 OOD 泛化**：SSD 在代码上训练后，数学推理能力是否也提升？
> 5. **规模律**：两种方法在更大模型（70B+）上的增益是否不同？

---

## 总结判断

**SSD** 是极简主义的代表：用最少的假设（无需任何奖励信号）达到显著效果，适合快速迭代和低成本部署。理论框架（精确-探索冲突）有独立价值。

**Intuitor** 是无监督 RL 的代表：引入了更复杂的训练机制（RL 循环），但换来了更好的 OOD 泛化能力。在"无法获得 verifier"的场景下，是 GRPO 的有力替代。

两者共同指向同一个方向：**LLM 的自我提升不需要外部监督**，内部信号（分布形状、置信度）足以驱动有意义的能力提升。这对 post-training 的未来方向有重要启示。

相关概念：[[concepts/precision-exploration-conflict]]
