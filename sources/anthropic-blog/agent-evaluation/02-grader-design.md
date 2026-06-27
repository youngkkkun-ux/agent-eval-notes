# 02 | Grader 设计哲学

> "It's often better to grade what the agent produced, not the path it took."
> — 文章

---

## 一、三类 Grader 的本质差异

文章列出了三类 grader，但它不是在做功能介绍，而是在描述三种不同的**认识论立场**。

### 代码/确定性 Grader

```
字符串匹配、正则、模糊匹配
二元测试（fail-to-pass, pass-to-pass）
静态分析（lint、type check、security scan）
Outcome 验证（数据库状态、文件系统）
Tool call 验证（使用了哪些工具、参数是什么）
Transcript 分析（轮数、token 用量）
```

**核心优势**：快、便宜、客观、可复现、易调试。

**核心局限**：脆弱。一个语义等价但格式不同的输出会被判为失败。

这里有一个重要的认知：脆弱不等于无用。确定性 grader 的脆弱性是它客观性的代价。你能精确控制它判断什么，就意味着它只能判断你明确指定的东西，其他的一律不管。

**适用场景**：有明确正确答案的任务，结果可以被环境状态验证的任务，需要高速大批量运行的场景。

### 模型/LLM Grader

```
基于 Rubric 的评分
自然语言断言
成对比较（Pairwise comparison）
基于参考答案的评估
多评判者共识（Multi-judge consensus）
```

**核心优势**：灵活、可扩展、能捕捉细微差异、处理开放式任务。

**核心局限**：不确定性、成本、需要持续校准。

LLM grader 的本质是：**用另一个语言模型来判断一个语言模型的输出好不好。** 这引入了一个递归问题——评判者的质量和偏见直接决定了评估的质量。这正是为什么文章反复强调"需要和人工评分者校准"。

有一个常见的误区是把 LLM grader 当成"什么都能评"的万能工具。实际上，LLM grader 只是把"评估什么"这个问题的答案，从 grader 的代码里转移到了 rubric 的自然语言里。如果 rubric 模糊，LLM grader 给出的就是模糊的分数。

**适用场景**：有主观性的任务（沟通质量、代码风格、综合分析），输出格式多样的任务，需要捕捉细微差异的场景。

### 人工 Grader

```
领域专家评审
众包评判
抽样 spot-check
A/B 测试
评分者间一致性（Inter-annotator agreement）
```

**核心优势**：黄金标准，匹配真实用户判断，可用于校准模型评分者。

**核心局限**：贵、慢、难规模化。

文章对人工 grader 的定位很清晰：它不是日常评估工具，而是校准其他评估方法的基准。当你不确定 LLM grader 是否在正确评估某件事，人工评审是唯一的地基。

---

## 二、选择与组合的原则

文章给出了一个明确的优先顺序：

> "We recommend choosing deterministic graders where possible, LLM graders where necessary or for additional flexibility, and using human graders judiciously for additional validation."

翻译成实操逻辑：

```
能用代码验证的 → 用代码验证
代码验证不了、但有明确标准的 → 用 LLM + 清晰 rubric
涉及主观判断或校准 → 引入人工
```

### 为什么要组合多种 grader？

单一 grader 有视角盲区。以代码修复任务为例：

- 单元测试通过 → 说明功能正确，但不说明代码质量
- LLM rubric 评分高 → 说明代码可读，但不说明安全性
- 静态分析干净 → 说明无明显漏洞，但不说明测试是否覆盖了边界情况

文章中那个 YAML 例子展示了一个任务同时使用：确定性测试 + LLM rubric + 静态分析 + 状态检查 + tool call 验证。这不是炫技，而是每种 grader 在覆盖其他 grader 的盲区。

### 评分策略的三种模式

**加权（Weighted）**：多个 grader 分数加权后需超过阈值。适合有主次之分的多维评估。

**二元（Binary）**：所有 grader 必须通过。适合有硬性要求的任务（例：安全测试）。

**混合（Hybrid）**：部分 grader 是必须通过的硬性条件，部分是加权的软性条件。

---

## 三、LLM Grader 的工程细节

文章在 LLM grader 的设计上给了几条具体建议，值得逐条解读。

### 给 LLM 一个"退路"

> "To avoid hallucinations, give the LLM a way out, like providing an instruction to return 'Unknown' when it doesn't have enough information."

这是一个重要的工程设计。LLM 在不确定时有倾向于生成"看起来合理"的答案而非承认不确定。如果不显式允许它返回"不知道"，它会给出一个虚假的置信度。在 grader 的场景里，这意味着把一个本该空白的评估结果填成了随机噪声。

### 每个维度用独立的 LLM 评判

> "It can help to create clear, structured rubrics to grade each dimension of a task, and then grade each dimension with an isolated LLM-as-judge rather than using one to grade all dimensions."

这条建议有坚实的实践基础。当你让一个 LLM 同时评估"准确性 + 沟通质量 + 工具使用合理性"，它的注意力会在维度之间分散，各维度之间还会产生晕轮效应（halo effect）。独立评判每个维度，可以显著提高每个维度评估的质量。

### 人工校准是持续工作，不是一次性任务

文章说"紧密校准"，但没有说清楚校准的具体机制。实践中常见的做法是：定期抽取一批 LLM grader 打过分的样本，由人工重新评分，计算两者的相关系数（Spearman 或 Pearson），如果相关性低于某个阈值，就回去修改 rubric。

这是一个持续运行的闭环，不是"调好一次就完事"。

---

## 四、最容易犯的设计错误

### 错误一：评估路径而非结果

文章明确说：

> "There is a common instinct to check that agents followed very specific steps like a sequence of tool calls in the right order. We've found this approach too rigid."

固定 tool call 顺序的 grader 会惩罚那些找到了更好路径的 agent。这是把"你期望的解法"而非"任务的目标"当成了评估标准。

更合理的设计：验证必要的 tool 被调用了（不管顺序），验证结果状态正确，把路径的分析留给 transcript review。

### 错误二：没有构建平衡的测试集

> "Test both the cases where a behavior should occur and where it shouldn't. One-sided evals create one-sided optimization."

只测"应该触发搜索"的场景，你会得到一个什么都去搜索的 agent。只测"不应该触发搜索"的场景，你会得到一个从不搜索的 agent。

文章用 Claude.ai 的 web search eval 举例：需要同时覆盖"应该搜索（查天气）"和"不应该搜索（谁创立了苹果）"两类场景，才能找到正确的触发平衡点。这个平衡"需要多轮迭代才能找到"，说明它在实践中比预想的更难。

### 错误三：允许 Eval 被绕过（Bypass）

> "Make your graders resistant to bypasses or hacks. The agent shouldn't be able to easily 'cheat' the eval."

如果 grader 只检查某个字符串是否出现在输出里，agent 可能学会在任何情况下都输出这个字符串。这不是在测能力，而是在测记忆。Eval 的设计要使得通过 eval 的唯一方式是真正解决了问题。

### 错误四：任务规格留有歧义

文章给出了一个具体案例：Terminal-Bench 里有个任务要求 agent 写一个脚本，但没有指定文件路径，而 grader 假定了一个特定路径。Agent 如果把脚本写到其他路径就会失败，但这并不是 agent 的错，而是任务设计的错。

**原则**：grader 检查的所有内容，都应该在任务描述里被明确要求。Agent 不应该因为猜错了设计者的隐含假设而失败。

---

## 五、Partial Credit：失败不是二元的

> "For tasks with multiple components, build in partial credit."

这是一个经常被忽略的设计细节，但对结果的可解释性影响很大。

文章的例子：一个客服 agent 正确识别了问题、验证了客户身份，但退款环节失败——这比一个在第一步就完全出错的 agent 强很多。如果两者都记为"0分"，你丢失了这个梯度信息。

Partial credit 的设计让 eval 结果能反映能力的连续谱，而不是一个粗暴的通过/失败二分。这对调试特别有价值：知道 agent 在哪一步开始出错，比只知道"它失败了"有用得多。

---

## 本章核心命题

1. 三类 grader 代表三种认识论立场：确定性（明确可验证）、模型（灵活可扩展）、人工（黄金基准）
2. 选择顺序：能用代码的用代码，代码不够的用 LLM，人工只用于校准
3. LLM grader 的质量取决于 rubric 的质量，它只是把问题转移了，没有消除问题
4. 评估结果，不评估路径；构建平衡测试集；为 LLM grader 提供退路；设计 partial credit
5. Eval 本身可以被 bypass，grader 设计需要主动防御

---

*上一章：[评估的结构与核心概念 ←](./01-structure-and-concepts.md)*
*下一章：[非确定性与度量指标 →](./03-nondeterminism-and-metrics.md)*
