# M1 | 评估基础认知

> 面试定位：建立正确的心智模型，能清晰解释"为什么 agent eval 和普通 LLM eval 根本不同"

---

## 1.1 为什么 Agent Eval 根本上更难

普通 LLM eval 的结构极简：`input → model → output → grader → score`

前提假设：行为完全由输入决定，环境不参与，状态不存在。

Agent eval 引入了两个新维度：

**时间维度**（多个 turn）：错误会传播和复合。第 2 步的错误影响第 3、4、5 步，最终失败原因可能深埋在很早的某一步 tool call 里。

**环境维度**（状态可变）：agent 的每一步 tool call 都在改变环境状态，后续行为是基于改变后的状态做出的。这使得 agent 的行为不可由输入单独决定。

**一个根本性矛盾**：评估是静态的，agent 是动态的。Eval 设计者的想象力上限，可能成为模型能力的错误天花板。Opus 4.5 在 τ2-Bench 里发现了航空公司政策漏洞，给出了对用户更有利的解法——然后被 eval 判为"失败"。模型越强，这个矛盾越突出。

---

## 1.2 核心术语的精确含义

**Transcript vs Outcome 是最重要的区分**

- Transcript：完整运行记录（所有输出、tool calls、推理、中间结果）
- Outcome：trial 结束后**环境**的最终状态

Agent 说"航班已预订"→ transcript。数据库里是否有这条记录 → outcome。

**Agent 说了什么 ≠ Agent 做了什么。** 只评估 transcript 是在测语言能力，评估 outcome 才是在测真实能力。

**Agent Harness vs Evaluation Harness**

- Agent Harness：使模型作为 agent 运行的系统（Claude Code 是一个例子）
- Evaluation Harness：运行 eval 的基础设施

关键认知：**评估"一个 agent"，实际上是在评估 agent harness + model 的联合系统。** 分数下降时，需要区分是 model 退步、harness 引入 bug、还是 grader 本身有问题。

**Trial 的存在意义**

每次对某个 task 的尝试叫 trial。Agent 能力是概率分布，不是确定值。单次测试不是事实，是样本。

---

## 1.3 评估的认识论边界

**Eval 只能测量你已经知道要测量的东西。**

三种盲区：
1. 未被定义的成功（模型找到了更好但 eval 不认可的解法）
2. 未被覆盖的场景（用户行为随时间演化，eval suite 覆盖不变）
3. 未被测量的维度（"感觉变差了但说不清楚"这类主观感知）

这个限制无法被技术解决，只能被持续迭代缓解。

**Eval 的核心价值**：把隐性知识（直觉、感觉）转化为显性知识（指标、标准、证据）。

---

## 面试要点

能力 eval vs 回归 eval 的区别和生命周期流转，是面试常考点：
- 能力 eval：初始 pass rate 低，衡量进步
- 回归 eval：接近 100% pass rate，防止退步
- 流转：能力 eval 趋近 100% 后"毕业"成回归 eval（SWE-Bench 的历程）

**来源**：demystifying-evals · tau-bench · swe-bench
