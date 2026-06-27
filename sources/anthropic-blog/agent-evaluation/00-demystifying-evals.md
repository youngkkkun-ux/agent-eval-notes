# Demystifying Evals for AI Agents

**原文**：https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents
**作者**：Mikaela Grace, Jeremy Hadfield, Rodrigo Olivares, Jiri De Jonghe（Anthropic）
**发布时间**：2026年1月

---

## 文章定位

这不是学术论文，也不是产品宣传，而是 Anthropic 内部多个团队从大规模 agent 部署现场总结的工程经验。它的价值在于第一人称叙述：我们实际上是怎么做的，踩了什么坑，学到了什么。

---

## 一、为什么 Agent Eval 根本上更难

文章开篇的核心张力：

> "The capabilities that make agents useful also make them difficult to evaluate."

**单轮 eval 的结构**：
```
input → model → output → grader → score
```
前提假设：行为完全由输入决定，环境不参与，状态不存在。

**Agent eval 的结构**：
```
task → agent loop → [tool call → env state change → observation → ...]
                                                    ↓
                                    transcript（完整运行记录）
                                    outcome（环境最终状态）
```

两个根本性的复杂度来源：

**① 错误传播与复合**：第 2 步的错误影响第 3、4、5 步，最终失败原因深埋在早期某一步 tool call 里。→ 必须读完整 transcript，不能只看结果。

**② 创造性解法超出预设边界**：Opus 4.5 在 τ2-bench 航班预订任务里发现政策漏洞，给出了对用户更有利的解法——但被 eval 判为"失败"，因为 grader 只认特定路径。Eval 是静态的，agent 是动态的。模型越强，这个矛盾越突出。

---

## 二、核心术语体系

每个定义都藏着设计决策：

| 术语 | 定义 | 深层含义 |
|------|------|---------|
| **Task** | 单个测试用例，有明确输入和成功标准 | 把"成功"的定义固化下来 |
| **Trial** | 对某个 task 的一次运行尝试 | 能力是分布，不是点 |
| **Transcript** | 完整运行记录（输出、tool calls、推理、中间结果） | 测路径质量 |
| **Outcome** | Trial 结束后环境的最终状态 | 测结果质量 |
| **Grader** | 对 agent 某方面表现打分的逻辑 | 评估是多维度的 |
| **Evaluation Harness** | 运行 eval 的基础设施 | 驱动测试，不参与判断 |
| **Agent Harness** | 使模型作为 agent 运行的系统 | 和 model 共同构成被测对象 |
| **Evaluation Suite** | 一组 tasks 的集合，共享宏观目标 | 按能力域组织测试 |

**Transcript vs Outcome 的关键区分**：

航班预订 agent 说"您的航班已预订"→ transcript 里的内容。SQL 数据库里是否真的有这条记录 → outcome。**Agent 说了什么 ≠ Agent 做了什么。**

**Agent Harness vs Evaluation Harness**：

评估"一个 agent"，实际上是在评估 agent harness + model 的联合系统。eval 分数下降时，需要区分是 model 退步、harness 引入 bug、还是 grader 本身有问题。

---

## 三、三类 Grader

### 代码/确定性 Grader
字符串匹配、二元测试、静态分析、outcome 验证、tool call 验证、transcript 分析

优势：快、便宜、客观、可复现。局限：脆弱，语义等价但格式不同的输出会被判为失败。

### 模型/LLM Grader
Rubric 评分、自然语言断言、成对比较、参考答案评估、多评判者共识

优势：灵活，捕捉细微差异，处理开放式任务。局限：不确定性，需要持续校准。

本质：把"评估什么"从代码转移到了 rubric 的自然语言里。rubric 模糊 → 分数模糊。

### 人工 Grader
专家评审、众包、spot-check、A/B 测试

定位：不是日常工具，是校准其他方法的黄金基准。

### 组合原则
```
能用代码验证 → 用代码
代码不够、有明确标准 → LLM + 清晰 rubric
涉及主观判断或校准 → 引入人工
```

**评分模式**：加权（分数超过阈值）/ 二元（全部通过）/ 混合。

### LLM Grader 的工程细节
- 给 LLM "退路"：允许返回 "Unknown"，防止不确定时填充噪声
- 每个维度独立评判：避免注意力分散和晕轮效应
- 人工校准是持续工作：定期抽样对比，计算相关系数，低于阈值就修改 rubric

### 最常见的设计错误
1. **评估路径而非结果**：固定 tool call 顺序的 grader 惩罚了找到更好路径的 agent
2. **测试集不平衡**：只测"应该触发"或只测"不应该触发"，导致单向优化
3. **允许 eval 被 bypass**：agent 学会了在任何情况下输出某个字符串来通过检查
4. **任务规格有歧义**：grader 检查的所有内容，都应该在任务描述里明确要求

**Partial credit**：有多个组件的任务要设计部分得分，失败不是二元的。

---

## 四、能力 Eval vs 回归 Eval

| | 能力 Eval | 回归 Eval |
|---|---|---|
| 问题 | 这个 agent 能做什么？ | 还能做它以前能做的事吗？ |
| 初始 pass rate | 低 | 接近 100% |
| 用途 | 给团队一座山 | 防止退步 |

生命周期流转：能力 eval 趋近 100% 后"毕业"成回归 eval。SWE-Bench 从 30% 到 >80%，正在经历这个过程。

---

## 五、四类 Agent 的评估范式

### 编码 Agent
天然优势：软件正确性可被自动验证，确定性 grader 天然适合。

**SWE-Bench Verified**：给真实 GitHub issue，用原始代码库测试套件验证——必须修复失败测试，不能破坏已通过的测试。grader 就是代码库本身的测试。

**Terminal-Bench**：端到端技术任务（从源码编译 Linux kernel、训练 ML 模型）。

测试通过是必要条件，不是充分条件。Transcript 评估补充代码质量、工具使用合理性等维度。

### 对话 Agent
根本区别：交互质量本身是产品价值的一部分，不只是通向结果的路径。

通常需要第二个 LLM 模拟用户（τ-Bench / τ2-Bench 的思路）。多维度成功标准：状态检查（outcome）+ LLM rubric（transcript 质量）+ tool call 验证（合规性）+ 轮数约束（效率）。

### 研究 Agent
三重挑战：主观性（什么叫全面？）、动态性（参考内容会变）、开放性（长篇输出有更多出错空间）。

**BrowseComp** 的设计哲学："容易验证但难以找到答案"——解决了研究 eval 核心矛盾：太容易无法区分能力，太难无法验证答案。

推荐 grader 组合：Groundedness check（防幻觉）+ Coverage check（防遗漏）+ Source quality check（防低质量引用）+ Exact match（可验证子问题）+ LLM judge（综合分析）。

### 计算机使用 Agent
通过截图、鼠标、键盘与 GUI 交互，必须有真实或沙盒环境。

**WebArena**：浏览器任务，URL + 页面状态验证导航，后端状态验证数据修改。
**OSWorld**：完整操作系统控制，检查文件系统、应用配置、数据库、UI 元素属性。

效率权衡：DOM 交互执行快但 token 多，截图更 token 高效但执行慢。Claude for Chrome 专门构建 eval 验证 agent 在正确场景选择正确交互方式。

---

## 六、pass@k vs pass^k

Agent 能力是概率分布，不是确定值。

**pass@k**：k 次中至少一次成功的概率 = `1 - (1-p)^k`。k 增大趋近 1。适用于"一次成功就够"的场景（代码生成）。

**pass^k**：k 次全部成功的概率 = `p^k`。k 增大趋近 0。适用于"每次都必须成功"的生产 agent。

k=1 时两者相同，k 增大后方向相反——同一个 agent 的两个不同侧面：潜力上限 vs 稳定性下限。

**Eval 饱和**：pass rate 接近 100%，eval 失去区分度。Goodhart's Law 的体现。不是宣告胜利，而是需要引入更难任务。

---

## 七、从零到一的 8 步路线图

**Step 0：尽早开始**
20-50 个从真实失败中提取的任务就够。越晚建越难——不是工作量问题，是产品意图的清晰度随时间下降。

**Step 1：从已经手工测试的东西开始**
bug tracker 和 support queue 是金矿。用户报告的失败 → 转化为 eval task。

**Step 2：写出无歧义的任务和参考解**
好任务标准：两个领域专家独立得出相同 pass/fail 判断。参考解证明任务可解，验证 grader 配置正确。**0% pass rate 通常是任务有问题，不是 agent 有问题。**

**Step 3：构建平衡测试集**
正反两个方向都要覆盖。比例应反映真实使用分布，不是 50/50。

**Step 4：构建稳健的 eval harness 和干净的环境**
每次 trial 必须从干净环境开始。相关失败（共同基础设施原因）会污染统计结论。

**Step 5：深思熟虑地设计 grader**
评估结果，不评估路径。有多个组件的任务设计 partial credit。

**Step 6：阅读 transcript**
不是调试时的临时手段，是日常开发实践。数字告诉你"通过了多少"，transcript 告诉你"通过意味着什么"。失败应该看起来公平——清楚地知道 agent 哪里出了问题。

**Step 7：监控 eval 饱和**
分数长时间不变：agent 没有进步，还是 eval 没有能力检测进步？需要主动区分。

**Step 8：长期维护 eval suite**
Eval suite 是活的产出，需要持续维护和明确所有权。专门的 eval 团队负责核心基础设施，领域专家和产品团队贡献大多数 eval 任务。

---

## 八、Eval 与其他方法的互补体系

Swiss Cheese Model：每一层防御都有漏洞，多层叠加后大多数问题会被某一层捕获。

| 方法 | 最大优势 | 最大风险 | 最佳时机 |
|------|---------|---------|---------|
| Automated eval | 快速迭代，不影响用户 | 虚假信心（不匹配真实使用） | 发布前 / CI/CD |
| 生产监控 | 真实用户行为的地面真相 | 被动，问题先到达用户 | 发布后持续 |
| A/B 测试 | 衡量真实用户结果 | 慢，无法解释"为什么" | 有足够流量后 |
| 用户反馈 | 发现未预料的问题 | 稀疏且自选偏差 | 持续收集 |
| 人工 transcript review | 建立失败模式直觉 | 耗时，不可规模化 | 每周抽样 |
| 系统性人工研究 | 黄金标准质量判断 | 贵，慢 | 关键校准节点 |

---

## 九、文章核心论点

> "Teams without evals get bogged down in reactive loops. Teams that invest early find the opposite: development accelerates as failures become test cases, test cases prevent regressions, and metrics replace guesswork."

Eval 的本质价值：把隐性知识（直觉、感觉）转化为显性知识（指标、标准、证据）。

一个被忽视但最重要的实践建议：

> "We do not take eval scores at face value until someone digs into the details of the eval and reads some transcripts."

Eval 分数不可直接信任，eval 本身也需要被评估。Opus 4.5 在 CORE-Bench 初始得分 42%，发现是 grader bug + 任务歧义 + scaffold 限制共同导致，修复后跳至 95%。

---

## 关联

**knowledge/concepts/** 中的补充：
- 01-what-is-eval · 02-grader-design · 03-metrics · 04-agent-types · 06-nondeterminism · 07-holistic-methods

**sources/papers/** 中提到的 benchmark：
- τ-Bench（pass^k 的出处）· SWE-Bench Verified · BrowseComp · WebArena
