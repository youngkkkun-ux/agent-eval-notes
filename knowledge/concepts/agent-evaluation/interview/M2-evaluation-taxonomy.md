# M2 | 评估对象的分类体系

> 面试定位：能清晰描述"评估什么"的完整分类，不只是说"评估结果"和"评估流程"

---

## 2.1 按验证类型分类

### 确定性验证
输出可以被客观、可复现地判断正确/错误。

**典型方法**：
- 字符串精确匹配 / 正则表达式
- 数据库状态比较（τ-Bench 的 r_action）
- 单元测试运行（SWE-Bench 的 FAIL_TO_PASS / PASS_TO_PASS）
- 文件系统状态检查（OSWorld）
- Tool call 参数验证
- 数值范围检查

**适用**：有唯一正确答案的任务，结果可被环境状态验证的任务

### 语义判断
输出需要理解语义才能评判，没有唯一正确答案。

**典型方法**：
- LLM-as-Judge（rubric 评分）
- 成对比较（A vs B 哪个更好）
- 参考答案相似度（BrowseComp 的短答案验证）
- 人工评审

**适用**：有主观性的任务（沟通质量、代码风格、综合分析）

**关键原则**：能用确定性验证的，绝不用语义判断。确定性验证的可靠性远高于 LLM grader。

---

## 2.2 按评估层次分类（核心）

```
评估层次（从高到低）
│
├── Outcome 层：最终环境状态
│   "数据库里真的有这条记录吗？"
│   最重要，最接近真实价值
│
├── Trajectory 层：完整运行轨迹的质量
│   "整体路径合理吗？有没有不必要的兜圈子？"
│   次重要，捕捉效率和过程质量
│
├── Tool Call 层：具体工具调用的正确性
│   "调用了正确的工具吗？参数对吗？顺序合理吗？"
│   关键细节，可定位具体失败原因
│
└── 中间状态层：某一步之后的环境状态
    "在第 3 步 tool call 之后，数据库状态正确吗？"
    调试用，定位错误传播的起点
```

**面试常问**：为什么要区分这几层？

因为 outcome 通过不代表过程好，outcome 失败不代表每一步都错。分层评估可以精确定位失败原因：outcome 失败 → 看 trajectory → 找第一个出错的 tool call → 检查那一步的中间状态。

---

## 2.3 按时序分类

**单步评估**：对单次 tool call 或单次输出评分。最简单，可以独立测试特定能力。

**多步片段评估**：对某个子序列（如"身份验证流程"）评分。可以测试特定场景的正确性。

**完整 Episode 评估**：对整个 agent 运行的最终结果评分。最接近真实价值，但失败时定位原因最难。

**实践建议**：三个层次都需要。单步测试发现细粒度 bug，完整 episode 测试发现组合效应，片段测试覆盖关键业务流程。

---

## 2.4 Tool Call 验证的具体实现

这是面试里最容易被追问的具体技术点。

### 记录格式
每次 tool call 记录：
```json
{
  "call_id": "call_001",
  "step": 2,
  "tool_name": "search_flights",
  "parameters": {
    "origin": "PEK",
    "destination": "SHA",
    "date": "2026-07-01"
  },
  "result": {...},
  "timestamp": "..."
}
```

### 三种验证策略

**Set matching（无序集合匹配）**：
```python
# 只验证必须调用的工具集合，不验证顺序
required_tools = {"verify_identity", "check_balance", "process_refund"}
actual_tools = {call["tool_name"] for call in trajectory}
assert required_tools.issubset(actual_tools)
```
适用于：工具必须被调用，但顺序可以灵活。

**Sequence matching（序列匹配）**：
```python
# 验证关键工具的调用顺序
key_sequence = ["verify_identity", "process_refund"]
actual_sequence = [c["tool_name"] for c in trajectory]
# 检查 key_sequence 是 actual_sequence 的子序列
assert is_subsequence(key_sequence, actual_sequence)
```
适用于：有明确的前置条件依赖关系（必须先验证身份才能退款）。

**参数模糊验证**：
```python
# 参数可以有一定的等价表达
def verify_flight_params(params):
    assert params["origin"] in ["PEK", "北京", "Beijing"]
    assert parse_date(params["date"]) == expected_date
    assert params["cabin_class"] in ["economy", "Y"]
```
适用于：参数有多种等价表达方式。

### 什么时候用 set matching vs sequence matching

**用 set matching**：当你关心的是"这些工具都被调用了"，不关心顺序。比如验证 agent 在回答前查询了数据库和调用了身份验证——两者没有严格的先后顺序要求。

**用 sequence matching**：当有业务逻辑上的顺序约束。比如支付场景里必须先验证余额再扣款，或者退款场景里必须先验证身份再退款。

**Anthropic 的建议**：不要死扣顺序，优先验证"必要工具被调用了"和"最终 outcome 正确"，把路径分析留给 transcript review。

---

## 2.5 测试用例设计

### 来源

1. **从真实失败中提取**：bug tracker、support queue、线上监控报警
2. **专家构造**：领域专家手工设计覆盖边界情况的用例
3. **LLM 辅助生成**：用 LLM 生成用例草稿，人工验证
4. **对抗性用例**：专门构造容易让 agent 出错的场景

**优先级**：从真实失败里提取的用例最有价值——它们代表用户真实踩到的坑，天然按照影响程度排序。

### 好用例的标准

"两个领域专家独立得出相同 pass/fail 判断"——这是可操作的检验标准。

**具体要求**：
- 输入明确（不依赖隐含假设）
- 成功标准明确（grader 检查的所有内容，都在任务描述里明确要求）
- 有参考解（证明任务可解，验证 grader 正确配置）
- 0% pass rate 通常是任务有问题，不是 agent 有问题

### 测试集平衡

**必须同时覆盖正反两个方向**：
- 应该触发某行为的场景
- 不应该触发某行为的场景

只测一个方向会产生单向优化。比如只测"应该搜索"的场景，会得到一个什么都去搜索的 agent。

**比例应反映真实使用分布**，而不是强制 50/50。

**来源**：demystifying-evals · tau-bench · swe-bench
