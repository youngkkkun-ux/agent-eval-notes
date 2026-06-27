# 05 | 从零到一的实践路线

> "Evals get harder to build the longer you wait."
> — 文章

---

## 引言：为什么这是最难写的一章

这一章的内容看起来是最"实操"的，但实际上是最需要反思的。

文章给出了一个 8 步路线图，每一步背后都有一个"为什么"，而这个"为什么"比步骤本身更重要。如果只记住步骤，你会机械地执行；如果理解了原因，你才能在具体情境里做出正确判断。

---

## Step 0：尽早开始

> "In reality, 20-50 simple tasks drawn from real failures is a great start."

这句话反驳了一个常见的拖延理由：等到有足够多的任务再开始构建 eval。

**为什么 20-50 个就够？**

文章的解释是：agent 开发早期，每次改动的影响往往非常显著（large effect size），小样本就能检测到这种大影响。随着 agent 成熟，改进变得更细微，才需要更大的 eval suite 来检测。

这是一个与信噪比有关的论断：当信号强时，小样本足够；当信号弱时，才需要大样本。

**更重要的是时间窗口问题**

文章说的"越晚越难建"，不只是说工作量，而是说信息可用性：

> "Early on, product requirements naturally translate into test cases."

在开发早期，产品意图是清晰的——你知道这个 agent 应该做什么，所以能写出清晰的测试用例。等到 agent 已经在生产里跑了六个月，你开始从一个复杂的、自我演化的系统里反推"什么是成功"，这要难得多。

**早期构建 eval 的另一个价值**

> "Defining eval tasks is one of the best ways to stress-test whether the product requirements are concrete enough to start building."

如果你写不出一个清晰的测试用例，说明你对产品要求的理解还不够具体。Eval 的构建过程本身，是一种强制把模糊意图转化为可验证标准的机制。

---

## Step 1：从你已经手工测试的东西开始

这一步的核心洞察是：**你已经有了 eval，只是还没有把它自动化。**

开发者在发布前手动验证的那些行为，就是 eval 的种子。把它们写下来，是最低阻力的起点。

**生产环境的 bug 报告是黄金资源**

> "If you're already in production, look at your bug tracker and support queue."

用户报告的失败案例，有两个优点：
1. 它们代表真实的使用模式，不是假想的边界情况
2. 它们按照用户影响已经被自然排序（严重 bug 优先）

把这些转化为 eval 任务，保证了 eval suite 和真实用户关心的问题对齐。

---

## Step 2：写出无歧义的任务和参考解

这是整个路线图里最被低估的一步。

**好任务的标准**

> "A good task is one where two domain experts would independently reach the same pass/fail verdict."

这是一个操作性很强的定标准。如果你不确定一个任务写得好不好，就问：找两个懂这个领域的人，让他们各自评判同一个 agent 的输出，他们会得出相同结论吗？如果不能，任务本身有问题。

**歧义 = 噪声**

任务规格里的每一处歧义，都会转化为 eval 结果里的噪声。你无法区分"agent 理解错了任务"和"grader 解读任务和设计者不一样"。两者在分数上的体现是一样的，但修复方式完全不同。

**参考解的作用**

> "For each task, it's useful to create a reference solution: a known working output that passes all graders."

参考解有两个实用功能：
1. 证明任务是可解的（0% pass 率如果连参考解都跑不过，说明任务有问题）
2. 验证 grader 配置正确（参考解没有通过 grader，说明 grader 有 bug）

这实际上是一个自检机制：在声称 eval 有效之前，先用已知正确答案来验证整个评估流水线。

**一个值得记住的极端案例**

> "With frontier models, a 0% pass rate across many trials is most often a signal of a broken task, not an incapable agent."

这句话应该被贴在每个做 agent eval 的人的显示器上。当你看到 0% pass rate，你的第一反应不应该是"模型不行"，而应该是"我的任务/grader 是不是有 bug？"

---

## Step 3：构建平衡的测试集

这一步是关于避免单向优化的。

文章用 web search eval 举例：如果只测"应该搜索的场景"，最终会得到一个过度触发搜索的 agent；如果只测"不应该搜索的场景"，会得到一个几乎从不搜索的 agent。

**这是优化问题里的一个普遍陷阱**

任何只在一个方向上测试的 eval，都会产生一个在这个方向上过度优化的 agent。平衡的测试集是对抗这种偏差的基本工具。

**类别不平衡的问题**

文章提到要避免 class-imbalanced eval。这是机器学习里的经典问题：如果 90% 的任务是"不应该搜索"，一个"从不搜索"的 agent 会得到 90% 的正确率，但它其实什么有用的事都没做。

平衡不意味着 50/50——它意味着各类情况的比例应该反映真实使用场景的分布，而不是设计者的偏好。

---

## Step 4：构建稳健的 Eval Harness 和干净的环境

这是基础设施层面的要求，但它对 eval 结果的可信度影响极大。

**隔离性是基本要求**

> "Each trial should be 'isolated' by starting from a clean environment."

如果 trial 之间共享状态，失败可能是由环境污染引起的，而不是 agent 本身的问题。文章给出的例子：Claude 因为读取了前一次 trial 留下的 git history 而在某些任务上表现异常好——这是环境污染给 agent 带来了不公平的优势。

**相关失败会污染统计结论**

> "If multiple distinct trials fail because of the same limitation in the environment (like limited CPU memory), these trials are not independent."

用相关失败来估计 agent 能力，会系统性地低估真实性能。Eval harness 的设计必须主动消除这种相关性。

**Eval 中的 agent 应该和生产中的 agent 一致**

> "It's essential that the agent in the eval functions roughly the same as the agent used in production."

这是一个经常被违反的原则。常见的错误：eval 环境使用了不同的 system prompt、不同的工具集、或者禁用了某些功能，导致 eval 和生产的 agent 行为本质上不同。这样的 eval 结果没有迁移价值。

---

## Step 5：深思熟虑地设计 Grader

这一步在 02 章有详细讨论，这里强调几个路线图视角下的补充点。

**Fail 应该看起来公平**

> "Failures should seem fair: it's clear what the agent got wrong and why."

这是一个可用性标准，不只是正确性标准。如果开发者看到一个失败，第一反应是"这是 grader 的问题"而不是"这是 agent 的问题"，eval 就失去了调试价值。

好的 grader 设计，要让每一次失败都是信息丰富的——你能从中知道 agent 在哪里出了问题，而不是只知道它出了问题。

---

## Step 6：阅读 Transcript

这是整篇文章里被反复强调的一个实践，值得单独成步。

> "You won't know if your graders are working well unless you read the transcripts and grades from many trials."

为什么 transcript 阅读是不可替代的？

**① Grader 可能在给错误的东西打分**

LLM grader 可能在评估一个和你意图不同的维度。代码 grader 可能在接受一个形式上正确但逻辑上有漏洞的解法。只有阅读 transcript，你才能发现 grader 是不是在正确评估你关心的东西。

**② Transcript 揭示失败模式**

当分数没有提升时，你需要知道原因：是 agent 的推理有系统性缺陷？是工具调用顺序有问题？是对特定类型的输入失败？这些信息都在 transcript 里，但不在分数里。

**③ 高分也需要审查**

不只是失败需要读 transcript。当分数很高，你要确认 agent 是真正解决了问题，而不是找到了 grader 的漏洞。

文章说 Anthropic 专门投资了查看 eval transcript 的工具，并且定期花时间阅读。这不是临时调试行为，而是日常开发实践。

---

## Step 7：监控 Eval 饱和

在 03 章讨论过饱和的概念，这里补充路线图视角：

当能力 eval 饱和，需要主动引入更难的任务，不能让 eval suite 自然老化。这是一个持续的内容维护工作，不是一次性建设。

文章用 Qodo 的案例说明：他们最初的 one-shot 编码 eval 没有体现出模型在长任务上的能力提升，直到他们意识到 eval 本身已经过时，才构建了新的 agentic eval 框架。

**核心原则**：如果分数长时间没有变化，有两种可能——agent 没有进步，或者 eval 没有能力检测进步。需要主动区分这两种情况。

---

## Step 8：长期维护 Eval Suite

> "An eval suite is a living artifact that needs ongoing attention and clear ownership to remain useful."

这是文章最有组织管理意味的一步。

**Anthropic 学到的教训**

文章说他们尝试了多种维护方式，最后发现有效的是：**专门的 eval 团队负责核心基础设施，领域专家和产品团队负责贡献大多数 eval 任务并运行评估。**

这种分工有其道理：eval 基础设施是通用的工程问题，但 eval 任务需要领域知识，只有最了解产品的人才能写出真正反映产品需求的测试用例。

**Eval 应该像单元测试一样被对待**

> "For AI product teams, owning and iterating on evaluations should be as routine as maintaining unit tests."

这是一个文化层面的要求。Eval 不是一次性交付物，而是与产品共同演化的工程产出。

**贡献门槛应该被降低**

文章提到一个前瞻性的观点：产品经理、客户成功经理、销售人员——这些最了解用户的人，现在可以用 Claude Code 来帮助贡献 eval 任务。应该主动让这些人参与 eval 建设，而不是把 eval 当成纯技术人员的工作。

这是一个关于 eval 民主化的观点：eval 的质量取决于它有多接近真实用户视角，而真实用户视角不是工程师最擅长表达的。

---

## 深层反思：为什么这 8 步本质上是反熵的

整个路线图有一个统一的主题：**对抗评估体系的自然退化。**

- 等待太长 → 需求变模糊
- 任务有歧义 → 分数成噪声
- 测试集不平衡 → agent 被单向优化
- 环境有污染 → 结果不可信
- 不读 transcript → grader 漂移无人察觉
- 不更新任务 → eval 饱和失去价值
- 没有明确所有权 → suite 自然腐化

Eval 体系的敌人不是技术难度，而是时间和懈怠。这 8 步每一步都是在对抗某种形式的熵增。

---

## 本章核心命题

1. 越晚建越难建——不是因为工作量，而是因为产品意图的清晰度会随时间下降
2. 参考解是 eval 流水线的自检工具，0% pass rate 通常是任务有问题，不是 agent 有问题
3. 平衡测试集是对抗单向优化的基本手段
4. 环境隔离性是 eval 结果可信度的基础，相关失败会污染统计结论
5. Transcript 阅读不是调试时的临时手段，而是日常开发实践
6. Eval suite 是活的产出，需要持续维护和明确所有权

---

*上一章：[四类 Agent 的评估范式 ←](./04-agent-type-patterns.md)*
*下一章：[评估的边界与互补体系 →](./06-holistic-view.md)*
