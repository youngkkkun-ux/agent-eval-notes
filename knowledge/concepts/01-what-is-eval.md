# Eval 的本质与结构

> 核心命题：Eval 是认识论工具——把隐性知识（直觉、感觉）转化为显性知识（指标、标准、证据）。

**来源**：demystifying-evals · tau-bench

---

## 从单轮到 Agent：三层复杂度跃迁

**单轮**：`input → model → output → grader → score`
前提假设：行为完全由输入决定，环境不参与，状态不存在。

**Agent**：
```
task → agent loop → [tool call → env state change → observation → ...]
                    ↓                              ↓
               transcript                       outcome
             （完整运行记录）               （环境最终状态）
```

两个根本复杂度来源：
1. **错误传播**：第 2 步的错误影响后续所有步骤，最终失败原因深埋早期
2. **创造性解法超出预设边界**：模型越强，越有可能找到 eval 设计者没有预想到的解法，然后被判为"失败"

τ-Bench 的 POMDP 形式化提供了最严格的理论框架：状态空间、动作空间、奖励函数显式定义。

---

## 核心术语

| 术语 | 定义 | 设计意图 |
|------|------|---------|
| Task | 单个测试用例 | 把"成功"的定义固化 |
| Trial | 对 task 的一次运行 | 能力是分布，不是点 |
| Transcript | 完整运行记录 | 测路径质量 |
| Outcome | 环境最终状态 | 测结果质量 |
| Grader | 打分逻辑 | 评估是多维度的 |
| Evaluation Harness | 运行 eval 的基础设施 | 驱动测试 |
| Agent Harness | 使模型作为 agent 运行的系统 | 和 model 构成联合被测对象 |

**Transcript vs Outcome**：agent 说"航班已预订"是 transcript；数据库里是否有这条记录是 outcome。**Agent 说了什么 ≠ Agent 做了什么。**

**重要认知**：评估"一个 agent"，实际上在评估 agent harness + model 的联合系统。分数下降时，需要区分是 model 退步、harness 有 bug、还是 grader 本身有问题。

---

## 能力 Eval vs 回归 Eval

| | 能力 Eval | 回归 Eval |
|---|---|---|
| 问题 | 这个 agent 能做什么？ | 还能做它以前能做的事吗？ |
| 初始 pass rate | 低 | 接近 100% |
| 用途 | 给团队一座需要爬的山 | 防止退步 |

生命周期流转：能力 eval 趋近 100% 后"毕业"成回归 eval。

---

## Eval 本身需要被评估

> "We do not take eval scores at face value until someone digs into the details of the eval and reads some transcripts."

Opus 4.5 在 CORE-Bench 初始得分 42%，发现是 grader bug + 任务歧义 + scaffold 限制共同导致，修复后跳至 95%。

Eval 分数 = model + harness + eval design 三者的联合输出。

---

## 任务设计的唯一性原则（来自 τ-Bench）

τ-Bench 把每个任务设计为在 domain policy 下只有唯一正确的数据库结果。这是"无歧义任务"要求的极致实现——用确定性的数据库状态比较替代主观人工评判。

**0% pass rate 通常是任务有问题，不是 agent 有问题。**
