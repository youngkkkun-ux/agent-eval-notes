# M3 | Grader 设计

> 面试定位：能设计完整的 grader 体系，说清楚每种选择的理由和工程细节

---

## 3.1 三类 Grader 的选择逻辑

```
选择决策树：

Q1: 结果可以被环境状态客观验证吗？
  ├─ YES → 确定性 grader（数据库状态、单元测试、文件检查）
  └─ NO ↓

Q2: 有明确的评判标准，只是表达形式多样？
  ├─ YES → LLM grader + 清晰 rubric
  └─ NO ↓

Q3: 需要建立黄金标准或校准其他方法？
  └─ YES → 人工 grader
```

**核心原则**：能用代码验证的，绝不用 LLM 判断。LLM grader 只是把问题从代码转移到了 rubric 的自然语言里，如果 rubric 模糊，分数就是模糊的。

---

## 3.2 确定性 Grader 的实现模式

### 数据库状态比较（τ-Bench 模式）
```python
def grade_outcome(final_db_state, expected_db_state):
    """
    比较数据库最终状态和期望状态
    只比较写操作涉及的字段
    """
    for table, records in expected_db_state.items():
        for record_id, expected_fields in records.items():
            actual = final_db_state[table][record_id]
            for field, expected_value in expected_fields.items():
                if actual[field] != expected_value:
                    return 0, f"Field {field} in {table}:{record_id} mismatch"
    return 1, "All fields match"
```

### 双测试结构（SWE-Bench 模式）
```python
def grade_patch(patch, test_suite):
    """
    FAIL_TO_PASS: 这些测试在 patch 前失败，patch 后必须通过
    PASS_TO_PASS: 这些测试始终通过，验证没有破坏已有功能
    """
    apply_patch(patch)
    
    fail_to_pass_results = run_tests(test_suite["fail_to_pass"])
    pass_to_pass_results = run_tests(test_suite["pass_to_pass"])
    
    return {
        "resolved": all(fail_to_pass_results) and all(pass_to_pass_results),
        "fixed_issues": sum(fail_to_pass_results),
        "broken_features": sum(1 for r in pass_to_pass_results if not r)
    }
```

**FAIL_TO_PASS / PASS_TO_PASS 的设计意义**：
- FAIL_TO_PASS：验证正向价值（解决了问题）
- PASS_TO_PASS：验证无负向影响（没有引入回归）
- 这个双验证结构可以迁移到任何有"修复"语义的 agent 任务

### Tool Call 集合验证
```python
def grade_tool_calls(trajectory, spec):
    """
    spec 定义：
    - required: 必须调用的工具集合
    - forbidden: 不能调用的工具
    - ordered_constraints: 必须满足的顺序约束
    """
    actual_calls = [(c["tool_name"], c["parameters"]) for c in trajectory]
    actual_tools = {c[0] for c in actual_calls}
    
    # 必须调用的工具
    missing = spec["required"] - actual_tools
    if missing:
        return 0, f"Missing required tools: {missing}"
    
    # 不能调用的工具
    forbidden_used = spec.get("forbidden", set()) & actual_tools
    if forbidden_used:
        return 0, f"Used forbidden tools: {forbidden_used}"
    
    # 顺序约束
    for (tool_a, tool_b) in spec.get("ordered_constraints", []):
        pos_a = next(i for i, c in enumerate(actual_calls) if c[0] == tool_a)
        pos_b = next(i for i, c in enumerate(actual_calls) if c[0] == tool_b)
        if pos_a >= pos_b:
            return 0, f"{tool_a} must come before {tool_b}"
    
    return 1, "All tool call constraints satisfied"
```

---

## 3.3 LLM Grader 的工程细节

### Rubric 设计原则

**把主观性显式化**，而不是试图消除它：

```
❌ 模糊 rubric：
"回复是否友好和专业？"

✅ 清晰 rubric：
"回复是否满足以下所有条件：
 1. 以用户姓名称呼（如果已知）
 2. 承认了用户的问题或不便
 3. 给出了明确的解决方案或下一步
 4. 没有使用企业话术或模板感的语言
 5. 在 3 句话以内完成回复"
```

### 关键工程设计

**给 LLM "退路"**：
```
评估以下回复是否满足标准 X。
如果信息不足以判断，返回 "INSUFFICIENT_INFO" 而不是猜测。
```
防止不确定时填充随机噪声。

**每个维度独立评判**：一个 LLM 同时评估多个维度会产生晕轮效应（halo effect）——某个维度很好，会带动其他维度的分数虚高。独立评判每个维度，显著提高评估质量。

**校准循环**：
```
1. 定期抽取 LLM grader 打过分的样本（50-100个）
2. 人工重新评分
3. 计算相关系数（Spearman ρ）
4. ρ < 0.8 → 回去修改 rubric
5. 重复，直到 ρ 稳定在 0.85 以上
```

**评估标准的语言会塑造生成行为**（来自 Harness Design）：当生成器和评估器共享评分标准，评估的语言同时成为生成的引导。这既是副作用，也可以被有意利用。

### 成对比较 vs 绝对评分

**绝对评分**：对单个输出按 rubric 打分（1-5 分）。
- 优点：直觉上简单，结果可以纵向比较
- 缺点：分数容易膨胀（LLM 倾向于打高分），锚点不稳定

**成对比较**：给 LLM 看 A 和 B 两个输出，问哪个更好。
- 优点：相对判断比绝对判断更可靠，减少校准偏差
- 缺点：O(n²) 比较数量，对于大 eval suite 计算成本高

---

## 3.4 多 Grader 组合策略

### 评分聚合模式

```python
class CompositeGrader:
    def __init__(self, graders, strategy="weighted"):
        self.graders = graders  # [(grader, weight, is_required)]
        self.strategy = strategy
    
    def grade(self, trajectory, outcome):
        results = {}
        for grader, weight, is_required in self.graders:
            score = grader.grade(trajectory, outcome)
            results[grader.name] = {"score": score, "weight": weight}
            
            # 硬性条件：任一失败整体失败
            if is_required and score == 0:
                return 0, f"Required grader {grader.name} failed"
        
        if self.strategy == "weighted":
            total = sum(r["score"] * r["weight"] for r in results.values())
            return total / sum(w for _, w, _ in self.graders)
        
        elif self.strategy == "all_pass":
            return min(r["score"] for r in results.values())
```

### Partial Credit 设计

```python
def grade_multistep_task(steps_completed, total_steps, weights=None):
    """
    有 5 个组件的任务完成了 4 个，不是 0 分
    """
    if weights is None:
        weights = [1.0] * total_steps
    
    score = sum(w for i, w in enumerate(weights) if steps_completed[i])
    max_score = sum(weights)
    return score / max_score
```

Partial credit 的价值：当任务失败时，知道失败在第 3 步，比只知道"整体失败"有用得多。

---

## 3.5 防 bypass 设计

Grader 应该使得通过 eval 的唯一方式是真正解决了问题。

**常见 bypass 模式及防御**：

| Bypass 方式 | 防御设计 |
|------------|---------|
| 输出特定关键词 | 检查语义而非字符串；检查环境状态 |
| 截图显示"成功"但后端未修改 | 同时验证后端状态（outcome grader） |
| 猜测 test case 的期望输出 | 用多个不同输入的测试集；引入随机化 |
| 使用 forbidden 操作绕过限制 | 明确列出 forbidden tool calls |

**核心原则**：Outcome grader（验证环境状态）比 Transcript grader（验证输出文本）更难被 bypass。

---

## 面试要点

被问到"你怎么评估 tool call 对不对"时，完整答案应该包括：
1. 记录格式（什么被记录下来）
2. 验证策略（set matching / sequence matching / 参数验证）
3. 何时用哪种策略的判断逻辑
4. 和 outcome grader 的配合（tool call 对了不代表结果对，结果对不代表 tool call 对）

**来源**：demystifying-evals · harness-design · tau-bench · swe-bench
