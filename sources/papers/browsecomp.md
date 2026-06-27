# BrowseComp: A Simple Yet Challenging Benchmark for Browsing Agents

**论文**：https://arxiv.org/abs/2504.12516
**作者**：Jason Wei, Zhiqing Sun, Spencer Papay 等（OpenAI）
**发布时间**：2025年4月
**代码**：https://github.com/openai/simple-evals

---

## 解决的问题

现有信息检索 benchmark 已经饱和——最新语言模型在 TriviaQA、NaturalQuestions 等 benchmark 上几乎满分，但这些测的都是"容易找到的信息"。

BrowseComp 的核心主张：**测量 agent 持续搜索、多跳推理、综合信息的能力，同时保持答案的可自动验证性。**

设计哲学：**容易验证，难以找到。**

---

## 任务设计原则

### 核心标准（缺一不可）

**① 答案简短且明确**
答案是一个短字符串（人名、日期、数字等），不是长篇综合性内容。这使得 grading 可以自动化，不需要人工判断。

**② 答案难以找到**
需要浏览大量网站，综合来自多个不同来源的信息。不能通过单次搜索或直接访问权威来源得到答案。

**③ 答案容易验证**
给定答案，验证正确性要远比找到答案容易。这是关键设计——可以用 LLM grader 做语义等价检查，而不需要精确字符串匹配。

**④ 答案稳定**
不会随时间变化的历史事实，避免 eval 随时间失效。

**⑤ 防泄露设计**
不在数据集里公开展示问题，防止被纳入训练数据；答案是具体事实而非常见知识，降低被预训练记忆的概率。

### 任务构建方式

训练者用以下方式构建任务：
1. 找到一个难以搜索到的具体事实
2. 确认该事实在公开可搜索的网页上有支撑证据
3. 将事实转化为问题
4. 验证问题的答案用现有工具难以直接找到

---

## Grader 设计

**不用精确字符串匹配，用 LLM grader 做语义等价判断。**

原因：答案的表达方式可能多样（"John Smith" vs "J. Smith"，"1992年" vs "1992"），精确匹配会错误拒绝等价答案。

**Grading prompt 设计**（来自论文附录）：
```
Given a question, a gold answer, and a predicted answer, 
determine if the predicted answer is correct.
The predicted answer does not need to match the gold answer exactly,
but it should convey the same information.
Output only "correct" or "incorrect".
```

这是一个极简的 LLM grader：单一判断，二元输出，不需要多维度评分。适合于答案有明确对错的任务。

**Grader 的可靠性**：因为答案是短且明确的事实，LLM grader 在这里的判断可靠性远高于主观质量评估场景。这是 BrowseComp 设计的一个关键优势——用 LLM grader 却避开了 LLM grader 最不可靠的场景。

---

## 主要实验结果

| 模型 | 准确率 |
|------|-------|
| GPT-4o（无浏览） | 0.6% |
| GPT-4o（有浏览） | 1.9% |
| OpenAI o1（无浏览，强推理） | ~8% |
| Deep Research | ~50% |

**关键发现**：
- 浏览能力本身带来的提升很有限（0.6% → 1.9%）
- 推理能力带来的提升比浏览工具更大（o1 无浏览 > GPT-4o 有浏览）
- 两者必须结合才能在 BrowseComp 上取得好成绩
- Deep Research（专门训练的持续浏览 agent）远超其他模型，约 50%

**人类表现**：有经验的研究者有充足时间也只能解决约 50% 的问题，说明这是一个真正具有挑战性的任务，不是简单的工程问题。

**Test-time compute scaling**：增加推理预算显著提升性能，说明这是一个需要深度思考而非快速检索的任务。

---

## 数据集特征

**1,266 个问题**，覆盖多个主题域：
- 人物（历史、科学、艺术、体育）
- 事件（历史事件、发现、创作）
- 组织、地点、作品等

**"纠缠信息"（entangled information）**：答案需要同时满足多个约束条件，任何单一约束都无法确定答案，只有交叉验证多个信息来源才能得出结论。

---

## 对 knowledge/ 的补充

**→ concepts/02-grader-design.md**："容易验证但难以找到"是 grader 设计的黄金原则；LLM grader 在短答案验证场景比主观质量判断可靠得多

**→ concepts/04-agent-types.md**：研究 agent 评估范式的核心参考；持续浏览 + 深度推理的评估难点

**→ knowledge/learning-path/M7-abstract-problems.md**：BrowseComp 的任务设计方法可以迁移——把抽象的能力要求转化为"容易验证但难以完成"的具体任务

**→ knowledge/benchmarks/overview.md**：更新对比表
