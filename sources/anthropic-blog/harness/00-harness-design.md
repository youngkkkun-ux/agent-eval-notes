# Harness Design for Long-Running Application Development

**原文**：https://www.anthropic.com/engineering/harness-design-long-running-apps
**作者**：Prithvi Rajasekaran（Anthropic Labs）
**发布时间**：2026年3月

---

## 文章定位

这篇文章从具体工程实践出发，讲的是作者如何突破两个不同领域（前端设计质量、长时自主编码）的能力天花板。两个问题表面上不同，最终收敛到同一个结构性解法：**生成-评估分离的双 agent 架构**。

近年来，大语言模型（LLM）的能力快速提升，越来越多的 AI Agent 能够调用工具、编写代码、执行复杂任务。然而，在真实的软件开发场景中，一个新的问题逐渐暴露出来：

> **为什么模型已经足够聪明，却仍然难以连续工作数小时并稳定完成一个大型项目？**

Anthropic 在《Harness design for long-running application development》一文中，分享了他们在构建 Claude Code 过程中积累的大量工程经验。从具体工程实践出发，讲的是作者如何突破两个不同领域（前端设计质量、长时自主编码）的能力天花板。两个问题表面上不同，最终收敛到同一个结构性解法：**生成-评估分离的双 agent 架构**。


---

# 什么是 Harness？

在很多介绍中，Harness 往往被简单理解为：

> Agent 框架。

实际上，这种理解并不准确。

Harness 更接近传统软件工程中的 Runtime。

它负责管理整个 Agent 生命周期，例如：

* 任务拆分
* 状态管理
* 工具调用
* 上下文组织
* Evaluation
* Retry
* Artifact 管理

因此，一个完整的 Agent 可以简单表示为：

```
Agent = Model + Harness 
```

模型负责思考。

Harness 负责组织工作。

真正决定一个 Agent 是否能够连续工作数小时的，并不是模型本身，而是 Harness。

---

# 本系列将讨论什么？

整个系列将围绕 Anthropic 的文章展开，共分为八篇。

## 第一篇：为什么 Agent 需要 Harness

介绍 Harness 的概念。

分析 Prompt 为什么无法解决复杂工程问题。

理解 Runtime 在 Agent 中扮演的角色。

---

## 第二篇：Long-running Agent 为什么会失败

重点分析 Anthropic 提出的几个核心问题：

* Context Anxiety
* Self Evaluation Bias
* Context Drift
* Session Collapse

理解为什么 Agent 工作时间越长，反而越容易失败。

---

## 第三篇：Anthropic 的 Harness 设计思想

分析文章提出的几个核心原则：

* Outcome over Trajectory
* Artifact Communication
* Independent Evaluation
* Contract First

理解 Anthropic 如何重新定义 Agent Engineering。

---

## 第四篇：Planner、Generator、Evaluator

拆解 Claude Code 中三个主要角色。

分别分析：

* Planner
* Generator
* Evaluator

理解三者如何形成闭环。

---

## 第五篇：Evaluation 为什么才是真正核心

很多人认为 Generator 是系统核心。

Anthropic 的实践恰恰相反。

本篇重点分析：

* Playwright
* Visual QA
* Acceptance Criteria
* Functional Evaluation

以及为什么 Generator 不应该评价自己。

---

## 第六篇：Harness 如何持续演进

Anthropic 提出了一个非常重要的观点：

> 每增加一个 Harness 组件，都意味着你认为模型做不到某件事情。

随着模型能力提升，Harness 应该越来越简单，而不是越来越复杂。

---

## 第七篇：经典观点逐句解析

逐句分析文章中的经典语句，包括：

* Context Anxiety
* Outcome over Trajectory
* Grade Results
* Harness Components Encode Assumptions

理解这些观点背后的真正含义。

---

## 第八篇：如何借鉴 Anthropic 设计自己的 Harness

最后总结整篇文章。

结合自己的理解，讨论：

如果设计一套自己的 Harness，应当保留哪些思想？

哪些地方值得进一步探索？

---

# 参考资料

* Anthropic：《Harness design for long-running application development》
* Claude Code 官方文档
* Anthropic Engineering Blog






