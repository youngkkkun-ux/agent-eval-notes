# τ-Bench: A Benchmark for Tool-Agent-User Interaction in Real-World Domains

**论文**：https://arxiv.org/abs/2406.12045
**作者**：Shunyu Yao, Noah Shinn, Pedram Razavi, Karthik Narasimhan（Sierra）
**发布时间**：2024年6月
**后续版本**：τ2-Bench（2025，双控制环境）· τ3-Bench（最新，任务已修复）
**代码**：https://github.com/sierra-research/tau-bench

---

## 论文解决的问题

现有 benchmark 有两个共同盲区，在真实部署里却是核心要求：
1. **不测试 agent 与真实用户的多轮交互**——大多数 benchmark 一次性给 agent 所有信息
2. **不测试 agent 遵循领域特定规则的能力**——现实中 agent 必须遵守复杂的业务 policy

τ-Bench 把这两个维度同时纳入评估。

---

## 核心设计

### 整体结构（POMDP 形式化）

每个 task 被形式化为部分可观察马尔可夫决策过程：

- **状态空间**：数据库状态 × 用户状态
- **动作空间**：API 调用 ∪ 用户对话
- **奖励**：`r = r_action × r_output ∈ {0, 1}`

```
[User LM]  ←──────────────────────────────→  [Agent]
  模拟真实用户，发起请求，回应 agent             使用 API tools 操作数据库
  不可见 API 调用过程                           遵循 domain policy
                      ↓ episode 结束
             [数据库最终状态] vs [标注目标状态]
                      ↓ 计算 reward
```

### 两个评估域

**τ-retail**：零售客服（取消/修改订单、退货/换货、修改地址）
- 500 用户，50 产品，1000 订单，7 个写 API，115 个任务

**τ-airline**：航班预订（预订/修改/取消航班、退款）
- 500 用户，300 航班，2000 预订，6 个写 API，50 个任务
- 规则更复杂：会员等级、舱位类型、组合支付方式的多跳推理

### 任务设计的核心原则：唯一性

每个任务的用户 instruction 被设计为**在 domain policy 下只有唯一正确的数据库结果**。

这个设计解决了对话 agent 评估的核心难题：对话轨迹千变万化，但终态是唯一的。因此可以用确定性的数据库状态比较替代主观的人工评判。

代价极高：每个任务需要多轮人工 + agent 迭代，直到确认没有歧义。作者做了每个 τ-retail 任务超过 40 次 gpt-4-turbo trial 来验证。

### 用户模拟器设计

- 使用 GPT-4（temperature=1.0）模拟用户——引入可控的对话多样性
- 用户只能看到 agent 对话，看不到 API 调用过程
- 用户有固定 persona（姓名、偏好、情绪状态），但表达方式每次不同
- 这种多样性正是 pass^k 测试的基础：同一任务多次 trial，语义相同但对话不同

---

## Grader 设计

### 奖励函数

```
reward = r_action × r_output
```

- **r_action**：数据库最终写操作是否与标注的唯一正确结果完全一致（确定性比较）
- **r_output**：agent 对用户的回答是否包含所有必要信息（字符串子集匹配）

两者都必须为 1，任务才算成功（二元 AND 结构）。

### 重要局限

reward=1 是必要条件，不是充分条件。例如：agent 在没有用户明确确认的情况下就执行了退款——违反了 policy，但数据库状态可能正确，reward 仍为 1。纯数据库状态比较捕捉不了流程合规性。

---

## pass^k：本论文的核心度量贡献

**τ-Bench 是 pass^k 这个指标的原始提出者。**

**动机**：
- 代码生成用 pass@k（至少一次成功）——用户可以从多次输出中选择
- 客服 agent 需要每次都可靠，不接受"偶尔成功"

**定义**：k 次 i.i.d. trial 全部成功的概率，在所有任务上取平均。

**无偏估计公式**（n 次 trial 中 c 次成功）：

```
pass^k = E_task[ C(c,k) / C(n,k) ]
pass@k = 1 - E_task[ C(n-c,k) / C(n,k) ]
```

k=1 时两者相等。k 增大，pass@k 趋近 1，pass^k 趋近 0。

---

## 主要实验结果

### 模型对比（Function Calling，pass@1）

| 模型 | τ-retail | τ-airline | 平均 |
|------|---------|---------|------|
| gpt-4o | 61.2% | 35.2% | 48.2% |
| gpt-4-turbo | 57.7% | 32.4% | 45.1% |
| claude-3-opus | — | — | — |

gpt-4o 在 τ-retail 的 pass^8 降至约 25%——从 61% 到 25%，揭示了 agent 稳定性问题的严峻性。

### 主要失败模式

1. **复杂数据库推理失败**：多跳查询、组合条件
2. **遵循 ad-hoc policy 失败**：涉及会员等级、舱位组合的规则
3. **处理复合请求失败**：用户同时提出多个要求

### 方法对比

Function Calling > ReAct > Act-only（有推理过程比无推理过程好）

---

## τ2-Bench 的扩展（2025）

引入**双控制环境（Dual-Control Environment）**：agent 不只面对用户，还面对第二个控制方（如监管系统、审批流程），需要同时满足两个主体的要求。

这是对真实企业场景的更精确建模——现实中 agent 很少只需要让一个用户满意。

Opus 4.5 在 τ2-bench 里发现了航空公司政策漏洞并给出了更优解法，被 eval 判为"失败"——这个案例被 Anthropic 在 Demystifying Evals 里引用，作为"静态 eval 无法识别创造性解法"的典型例子。

---

## 对 knowledge/ 的补充

**→ concepts/01-what-is-eval.md**：POMDP 形式化是 agent eval 最严格的理论框架；"唯一性"原则是"无歧义任务"要求的极致实现

**→ concepts/02-grader-design.md**：用户 LM 作为 grader 的特殊形态，既是环境的一部分，又是评估的一部分；`r = r_action × r_output` 的乘积结构

**→ concepts/03-metrics.md**：pass^k 的原始出处和无偏估计公式；gpt-4o pass^8 <25% 是 agent 稳定性问题最有力的量化证据

**→ concepts/04-agent-types.md**：对话 agent 评估范式的标准参考

**→ concepts/06-nondeterminism.md**：temperature=1.0 的用户 LM 是引入可控随机性的标准做法
