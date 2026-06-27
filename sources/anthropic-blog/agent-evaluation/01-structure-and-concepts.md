# 01 | 评估的结构与核心概念

> "The capabilities that make agents useful also make them difficult to evaluate."
> — 文章开篇

这句话是整篇文章的核心张力，也是理解后续所有内容的钥匙。

---

## 一、从单轮到多轮到 Agent：复杂度的跃迁

### 单轮评估的结构

早期 LLM 的评估结构极为简单：

```
input → model → output → grader → score
```

输入固定，输出一次，打分完毕。这种结构的前提假设是：**模型的行为完全由输入决定，环境不参与，状态不存在。**

### Agent 评估的结构

Agent 的评估结构是完全不同的东西：

```
task
  └─→ agent loop
        ├─→ tool call → env state change → observation
        ├─→ tool call → env state change → observation
        └─→ ... (n turns)
              └─→ outcome (环境最终状态)
              └─→ transcript (完整运行记录)
```

这个结构引入了两个单轮 eval 里不存在的东西：**时间维度**（多个 turn）和**环境维度**（状态可变）。

### 两个根本性的复杂度来源

**① 错误传播与复合（Error Propagation）**

单轮 eval 里，一次错误就是一次错误，它对最终分数的影响是局部的。

Agent eval 里，第 2 步的错误会影响第 3、4、5 步。Agent 根据错误的中间状态调整后续行为，错误在多轮交互中放大。等你看到最终失败的时候，真正的原因可能已经深埋在很早的某一步 tool call 里。

这对调试产生了深远影响：你需要读完整的 transcript，不能只看结果。

**② 创造性解法超出 Eval 的预设边界**

文章给出了一个真实案例：Opus 4.5 在 τ2-bench 的航班预订任务里，发现了航空公司政策里的一个漏洞，给出了对用户更有利的解决方案——但它"失败"了这个 eval，因为 eval 的 grader 只认特定的解题路径。

这揭示了一个根本矛盾：**eval 是静态的，而 agent 是动态的。** Eval 设计者的想象力上限，可能成为模型能力的错误天花板。

一个模型能力越强，它就越有可能找到 eval 设计者没有预料到的解法，然后被判定为"失败"。这是 agent eval 设计者需要持续面对的悖论。

---

## 二、术语体系：每个定义都藏着设计决策

文章定义了一套术语。表面上是名词解释，实际上每个定义都在传递一个设计观点。

### Transcript vs Outcome：最重要的区分

**Transcript**（trace / trajectory）：完整的运行记录，包含所有输出、tool calls、推理过程、中间结果。在 API 层面就是运行结束时完整的 messages array。

**Outcome**：trial 结束后，**环境**的最终状态。

文章用航班预订举例：agent 说"您的航班已预订"属于 transcript，而 outcome 是 SQL 数据库里是否真的存在这条预订记录。

这个区分背后的设计意图是：**agent 说了什么 ≠ agent 做了什么。**

语言模型天然善于产生听起来正确的表述。如果只评估 transcript，你在测语言能力。只有评估 outcome，才在测真实能力。一个 agent 可以在每一步都说出完美的解释，但最终没有在环境里完成任何事情。

这个区分也决定了 grader 的设计方向：需要同时覆盖 transcript（路径质量）和 outcome（结果质量），两者缺一不可。

### Trial：能力不是一个点，而是一个分布

每次对某个 task 的尝试叫做一个 trial。文章说需要多次 trial 来得到一致的结果，这背后隐含了一个更深的认知转变：

**对 agent 能力的评估，本质上是在估计一个概率分布，而不是测量一个确定值。**

"这个 agent 能完成这个任务吗？"是个错误的问题。
正确的问题是："这个 agent 以多大概率能完成这个任务？"

这直接引出了后面的 pass@k 和 pass^k，也解释了为什么 eval 结果要用分布而非点估计来表达。

### Grader：评估是多维度的

一个 task 可以有多个 grader，每个 grader 可以包含多个 assertions。

层级结构是：

```
task
  └─→ grader 1 (e.g., 功能正确性)
        ├─→ assertion 1
        └─→ assertion 2
  └─→ grader 2 (e.g., 代码质量)
        └─→ assertion 1
  └─→ grader 3 (e.g., 交互质量)
        └─→ assertion 1
```

这意味着"通过"不是二元的。一个 agent 可以在功能正确性上满分，在交互质量上不及格。评估是多维度的，分数是一个向量，不是一个标量。

### Evaluation Harness vs Agent Harness

这是文章里最容易被忽略、但实践上最重要的区分之一：

- **Agent Harness（scaffold）**：使模型能够作为 agent 运行的系统，负责处理输入、编排 tool calls、返回结果。Claude Code 就是一个 agent harness。
- **Evaluation Harness**：运行 eval 的基础设施，负责提供指令和工具、并发运行 tasks、记录步骤、打分、汇总结果。

**当我们说"评估一个 agent"，我们实际上是在评估 agent harness 和 model 的联合系统。**

这带来了一个实践难题：当 eval 分数下降时，你怎么判断是 model 退步了，还是 harness 引入了 bug，还是 eval 本身的 grader 出了问题？

文章在这里没有展开，但这是每个 eval 工程师都会碰到的核心问题。排查方向通常是：先固定 model，变 harness；再固定 harness，变 model；然后读 transcript 找证据。

---

## 三、能力 Eval vs 回归 Eval：两种不同的使用意图

这个区分在实践中极为重要，文章给出了清晰的定义：

**能力 Eval（Capability Eval）**：
- 问题：这个 agent 能做什么？
- 初始状态：低通过率，有大量 agent 还不能做到的任务
- 用途：给团队一座需要爬的山，衡量进步

**回归 Eval（Regression Eval）**：
- 问题：agent 还能做它以前能做的事吗？
- 初始状态：接近 100% 通过率
- 用途：防止退步，任何分数下降都是警报

两者之间存在一个自然的生命周期流转：当某个能力 eval 随着模型迭代逐渐趋近 100%，它就"毕业"成为回归 eval。

文章提到 SWE-Bench Verified 就是这样——从 30% 到现在接近 80%，正在接近饱和。一旦饱和，它作为能力 eval 的价值就消失了，只剩下回归价值。

---

## 四、一个值得深思的问题

文章里有一句话几乎是夹带私货地插进去的：

> "We do not take eval scores at face value until someone digs into the details of the eval and reads some transcripts."

这是整篇文章最重要的一句实践建议，但它藏在后面的章节里，很容易被忽略。

它在说：**eval 分数不可直接信任，eval 本身也需要被评估。**

Anthropic 给出了一个极端案例：Opus 4.5 在 CORE-Bench 初始得分 42%，后来发现是 grader 的 bug（把 "96.12" 判为错误，因为期望值是 "96.124991…"）、任务描述歧义、以及 scaffold 限制共同导致的。修复后分数跳至 95%。

这意味着 eval 设计本身是一个需要持续迭代的工程产出，不是一次性的配置文件。

---

## 本章核心命题

1. Agent eval 的复杂度来自**错误传播**和**创造性解法超出预设边界**两个根本原因
2. Transcript 和 Outcome 必须分开评估，前者测路径质量，后者测结果质量
3. Agent 能力是一个**概率分布**，不是一个确定值
4. Eval 分数是 model + harness + eval design 三者的联合输出，下降时需要逐一排查
5. Eval 本身需要被质疑和迭代，transcript 阅读是验证 eval 质量的唯一可靠方法

---

*下一章：[Grader 设计哲学 →](./02-grader-design.md)*
