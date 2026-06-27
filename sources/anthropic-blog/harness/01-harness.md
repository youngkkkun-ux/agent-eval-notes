# 一、现状（Current State）

在当前 LLM Agent 应用中，主流模式是：

> **单 Agent + Prompt + Tools**

典型结构：

```text
User Prompt → LLM → Tool Calls → Final Answer
```

---

## 1. 当前范式特点

### ✔ 优点

* 架构简单
* 延迟低
* 易于 demo

### ❌ 但本质局限很明显：

* 没有长期任务规划能力
* 没有稳定的执行反馈系统
* 没有可靠评估机制
* 结果不可复现

---

## 2. 典型失败模式

### （1）长任务失控

任务一旦超过一定步骤：

* 目标漂移
* 中途自以为完成
* 逻辑断裂

---

### （2）自我欺骗式评估

模型会倾向：

* “看起来没问题”
* “应该可以运行”
* 实际存在 bug

---

### （3）缺乏环境反馈

当前 agent：

> 只会“说”，不会“验证”

---

# 二、核心问题（Root Problems）

可以归纳为三个系统性问题：

---

## 1. 生成与评估未解耦

```text
同一个模型既负责做，又负责评估
```

导致：

* 缺乏对抗性
* 无真实校验标准
* 输出偏乐观

---

## 2. 缺少结构化任务分解

复杂任务直接交给 LLM：

> → 超出上下文承载能力

---

## 3. 缺乏闭环优化机制

当前流程是：

```text
一次生成 → 结束
```

不是：

```text
生成 → 评估 → 修正 → 再生成
```

---

# 三、新方案（Proposed Harness System）

Anthropic 提出的核心是：

> ❗ 将 agent 从“模型”升级为“系统（harness）”

---

## 1. 总体架构

核心结构：

```text
        ┌───────────────┐
        │   Planner     │
        └──────┬────────┘
               ↓
        ┌───────────────┐
        │  Generator    │
        └──────┬────────┘
               ↓
        ┌───────────────┐
        │  Evaluator    │
        └──────┬────────┘
               ↓
         feedback loop
               ↑
```

---

## 2. Planner（任务拆解层）

### 职责：

* 理解用户目标
* 拆解子任务
* 定义约束与验收标准

---

### 本质：

> 把“模糊问题”变成“可执行 specification”

---

## 3. Generator（执行层）

### 职责：

* 按子任务逐步执行
* 生成代码 / UI / 文件 / 操作

---

### 特点：

* incremental（渐进式）
* sprint-based（迭代式）
* 强约束执行

---

## 4. Evaluator（评估层）

### 职责：

* 运行代码 / UI test
* 检查正确性
* 给出结构化反馈

---

### 评估来源：

* rule-based test
* LLM judge
* environment execution

---

# 四、关键机制（System Loop）

系统核心是闭环：

```text
Plan → Execute → Evaluate → Fix → Repeat
```

---

## ⭐ 关键变化：优化对象改变

| 传统 LLM | Harness |
| ------ | ------- |
| 输出答案   | 优化执行轨迹  |
| 单次生成   | 多轮迭代    |
| 无反馈    | 强反馈系统   |

---

# 五、解决的问题（What This Solves）

---

## 1. 解决长任务崩溃

通过：

* 任务拆解（Planner）
* 分阶段执行（Generator）
* 持续评估（Evaluator）

👉 长任务变成“多个短任务链”

---

## 2. 解决自评偏差

Evaluator 独立于 Generator：

> 引入外部审计机制

---

## 3. 解决不可控输出

通过：

* tool execution
* environment verification

👉 输出变成“可验证行为”

---

## 4. 解决不可复现问题

通过：

* trace logging
* step-level state tracking

👉 每一步可回放

---

# 六、系统增强能力（Emergent Properties）

当 harness 引入后，系统出现新能力：

---

## 1. 稳定的长链执行能力

可以完成：

* 多小时任务
* 多步骤开发
* UI + backend 联动

---

## 2. 自动纠错能力

错误不是终点，而是：

> feedback signal

---

## 3. 可观测性（Observability）

所有行为：

* 可记录
* 可分析
* 可复盘

---

# 七、遗留问题（Limitations）

虽然增强明显，但仍有系统性问题：

---

## 1. Evaluator 成为瓶颈

### 风险：

* evaluator 太弱 → 系统失效
* evaluator 太强 → 无法收敛

---

## 2. 成本显著增加

原因：

* 多轮 LLM 调用
* tool execution
* environment testing

👉 比单 agent 贵一个量级

---

## 3. reward hacking 风险

模型可能：

> 针对 evaluator “刷分”

而不是解决真实问题

---

## 4. Planner drift

如果 planner 错误：

> 后续所有模块都会在错误目标上优化

---

# 八、未来方向（Future Evolution）

---

## 1. 多评估器系统（Multi-evaluator）

从：

> 单 evaluator

升级为：

* correctness evaluator
* UX evaluator
* security evaluator
* performance evaluator

---

## 2. 轨迹级评估（Trajectory-level）

不仅看结果：

* 看决策路径
* 看错误传播
* 看修复过程

---

## 3. 环境强化评估（Grounded evaluation）

Evaluator 不只是 LLM：

* browser
* runtime
* system tests

👉 与现实绑定

---

## 4. Memory as system state

未来 memory 不再是：

> prompt context

而是：

* event log
* execution graph
* decision history

---

# 九、核心总结（一句话版本）

> Harness 的本质不是让 LLM 更聪明，而是用系统结构把 LLM 变得“可控、可评估、可迭代”。

---

# 十、GitHub 使用建议

建议你 repo 结构：

```text
/harness-notes/
  README.md   ← 本文
  diagram.png ← 架构图
  refs.md     ← 文章引用
```

---

如果你下一步想继续升级这个 repo，我可以帮你做三件“GitHub 加分项”：

1. 👉 加一版 **中英双语 README（更容易 star）**
2. 👉 帮你做 **Claude Code / LangGraph / AutoGen 对比章节**
3. 👉 或者帮你直接扩展成 **“AI Agent System Study Series（可连载）”**

这个已经可以做成一个不错的 AI system research repo 了。
