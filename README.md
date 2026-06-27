# Agent Knowledge Base

围绕 AI Agent 这个领域持续积累的学习知识库。

---

## 结构说明

```
sources/                 原始文章精读——读了什么
  anthropic-blog/        Anthropic 工程博客精读
  papers/                前沿论文精读

knowledge/               自建学习体系——学到了什么
  concepts/              核心概念（跨文章聚合，持续更新）
  benchmarks/            Benchmark 横向对比
  essays/                观点性文章（基于积累定期修订）
```

**读法**：`sources/` 是对原文的忠实精读，保留原文逻辑和细节；`knowledge/` 是跨文章的概念提炼和自己的思考，两者互相引用。

---

## sources/ 阅读进度

### Anthropic 工程博客

| 文件 | 文章 | 时间 | 状态 |
|------|------|------|------|
| [demystifying-evals.md](./sources/anthropic-blog/demystifying-evals.md) | [Demystifying Evals for AI Agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents) | 2026.01 | ✅ 已读 |
| [harness-design.md](./sources/anthropic-blog/harness-design.md) | [Harness Design for Long-Running Apps](https://www.anthropic.com/engineering/harness-design-long-running-apps) | 2026.03 | ✅ 已读 |

### 前沿论文

| 文件 | 论文 | 时间 | 状态 |
|------|------|------|------|
| [tau-bench.md](./sources/papers/tau-bench.md) | [τ-Bench: Tool-Agent-User Interaction](https://arxiv.org/abs/2406.12045) | 2024.06 | ✅ 已读 |
| [swe-bench.md](./sources/papers/swe-bench.md) | [SWE-Bench Verified](https://www.swebench.com) | — | 🔲 待读 |
| [browsecomp.md](./sources/papers/browsecomp.md) | [BrowseComp](https://arxiv.org/abs/2504.12516) | 2025 | 🔲 待读 |
| [webarena.md](./sources/papers/webarena.md) | [WebArena](https://arxiv.org/abs/2307.13854) | 2023 | 🔲 待读 |

---

## knowledge/ 学习体系

### 核心概念

| 文件 | 主题 |
|------|------|
| [01-what-is-eval.md](./knowledge/concepts/01-what-is-eval.md) | Eval 的本质与结构 |
| [02-grader-design.md](./knowledge/concepts/02-grader-design.md) | Grader 设计 |
| [03-metrics.md](./knowledge/concepts/03-metrics.md) | 度量指标：pass@k / pass^k / 饱和 |
| [04-agent-types.md](./knowledge/concepts/04-agent-types.md) | 四类 Agent 评估范式 |
| [05-harness-design.md](./knowledge/concepts/05-harness-design.md) | Harness 设计与迭代 |
| [06-nondeterminism.md](./knowledge/concepts/06-nondeterminism.md) | 非确定性 |
| [07-holistic-methods.md](./knowledge/concepts/07-holistic-methods.md) | Eval 与其他方法的互补体系 |

### Benchmark 横向对比

| 文件 | 内容 |
|------|------|
| [overview.md](./knowledge/benchmarks/overview.md) | 所有 Benchmark 横向对比 |

### 观点文章

| 文件 | 论点 |
|------|------|
| [01-the-eval-paradox.md](./knowledge/essays/01-the-eval-paradox.md) | 评估悖论：越强的模型越难评估 |
| [02-harness-as-hypothesis.md](./knowledge/essays/02-harness-as-hypothesis.md) | Harness 是假设，不是架构 |
| [03-what-evals-cant-see.md](./knowledge/essays/03-what-evals-cant-see.md) | Eval 的认识论边界 |

---

## 这个领域的四个核心张力

阅读所有文章和论文时，这四个张力是贯穿始终的主线：

**张力一：静态评估 vs 动态行为**
Agent 是概率性的、多步的、会创造性解题的，但 eval 是静态的、预设的。

**张力二：评估什么 vs 能评估什么**
真正关心的往往是主观的、情境的，但能自动评估的只有可验证的。

**张力三：Harness 补偿 vs 模型能力**
Harness 的每个组件都是对当前模型局限的补偿，会随模型进步过时。

**张力四：Eval 覆盖 vs 真实分布**
Eval suite 是对"用户会遇到什么"的一份快照，真实使用会漂移。

---

*持续更新中*
