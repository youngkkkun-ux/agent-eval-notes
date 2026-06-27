# Harness 设计

> 核心命题：Harness 的每个组件都是对当前模型局限的假设——这些假设值得持续压力测试，因为它们可能是错误的，也会随模型进步过时。

**来源**：harness-design · demystifying-evals

---

## 两类 Harness 的区别

**Agent Harness**：使模型作为 agent 运行的系统（Claude Code 是一个例子）。目的是**生产**。
**Evaluation Harness**：运行 eval 的基础设施。目的是**测量**。

在生成-评估双 agent 架构里，这条线开始模糊。

---

## 长时运行的两个根本失败模式

### 上下文焦虑（Context Anxiety）
模型在接近其认为的上下文限制时，开始过早收尾工作。

**解法：上下文重置**——完全清空上下文，启动全新 agent，配合结构化交接 artifact。与压缩（Compaction）的区别：压缩保留连续性但不给 agent 干净开始，上下文焦虑可能持续。

Opus 4.6 发布后，上下文焦虑基本消失，重置变得不必要。**说明：harness 组件是对当前模型局限的临时补偿，不是永久性架构。**

### 自我评估偏差（Self-Evaluation Bias）
Agent 评估自己的产出时，倾向于自信地称赞——即使质量明显平庸。

**解法：生成-评估分离**。让评估者怀疑，比让生成者自我批评，要容易得多。

---

## 三 Agent 架构

```
[Planner] → 完整产品规格
    ↓
[Generator] ←──────────────────┐
    ↓ 实现功能                   │
[Evaluator]                     │
  Playwright 实际操作应用        │
  打分 + 详细反馈 → 未通过 ──────┘
    ↓ 通过
  最终产出
```

**Planner**：规格定义目的，不定义路径。不预先指定技术细节，让 agent 自行找路径。

**Sprint Contract**：每个功能实现前，Generator 和 Evaluator 协商"完成意味着什么"，在任何代码被写之前对齐期望。Sprint 3 有 27 个验收标准。

**评估标准的语言塑造生成行为**：当生成器和评估器共享评分标准，评估语言同时成为生成的引导。"最好的设计是博物馆级别的品质"将设计推向特定收敛——这是意外发现。

---

## 评估器价值的动态性

```
评估器的价值 = f(任务复杂度, 模型当前能力边界)

任务在边界内 → 评估器是不必要的开销
任务在边界上 → 评估器有最大价值
任务远超边界 → 评估器也帮不上忙
```

评估器不是固定的是/否决策，而是当任务超出模型当前可靠独立完成范围时才值得付出的成本。

---

## Harness 简化原则

> "Find the simplest solution possible, and only increase complexity when needed."

每当新模型发布，逐一检查每个 harness 组件是否还是 load-bearing 的。

**Opus 4.5 → Opus 4.6 的简化**：
- 去掉上下文重置（4.6 消除了上下文焦虑）
- 去掉 sprint 结构（4.6 可连续工作 2+ 小时）
- 保留 Planner（去掉后 generator 欠缺范围）
- 保留 Evaluator（对边界任务仍有价值）
