# M4 | Harness 设计与评估

> 面试定位：能解释 harness 的本质，说清楚如何评估 harness 本身，以及 harness 和 eval 的关系

---

## 4.1 Harness 是什么，为什么要评估它

**Harness 的本质**：每个 harness 组件都在隐式声明"模型目前无法自己处理这件事"。这是一个关于当前模型局限的假设。

**为什么 harness 本身需要被评估**：
- eval 分数 = model × harness × eval design 的联合输出
- 当分数下降，无法直接归因于 model，必须排查 harness
- 随着模型进步，昨天的必要组件今天可能是不必要的开销

---

## 4.2 如何评估 Harness

### 隔离评估（控制变量）

```
步骤1：固定 model，变 harness
  - 保持相同 model，去掉一个 harness 组件
  - 在同一 eval suite 上运行
  - 分数下降幅度 = 该组件的实际价值

步骤2：固定 harness，变 model
  - 升级 model，保持相同 harness
  - 如果分数大幅提升，可能某些组件已经不再需要
  - Opus 4.5→4.6：上下文重置和 sprint 结构变得不必要
```

### Harness 一致性检查

**关键原则**：eval 中的 agent 必须和生产中的 agent 基本一致。

常见违反场景：
- eval 环境用了不同的 system prompt
- eval 环境禁用了某些工具
- eval 环境的 tool call 超时设置不同
- eval 环境没有连接真实的外部服务

### 环境隔离验证

```python
def verify_trial_isolation(trial_a, trial_b):
    """
    验证两次 trial 之间没有状态污染
    """
    # 检查关键状态是否被重置
    checks = [
        check_database_reset(),
        check_filesystem_clean(),
        check_tool_call_history_empty(),
        check_no_cached_state()
    ]
    return all(checks)
```

如果多个 trial 因同一个基础设施原因失败（如内存不足），这些失败是相关的，不是独立样本，会系统性低估 agent 真实能力。

---

## 4.3 生成-评估分离架构

### 为什么需要分离

自我评估偏差：生成和评估共享同一个模型的偏见。倾向于产生某种风格的模型，也倾向于认为这种风格是好的。

**让评估者怀疑，比让生成者自我批评，要容易得多。**

分离后获得两个独立的调节旋钮：
- 生成器的创造方向（通过生成 prompt 调整）
- 评估器的判断标准（通过评估 rubric 调整）

### 评估器的调优

开箱即用的 LLM 是糟糕的 QA agent——它会识别问题，然后说服自己这些问题不重要，最终批准有问题的工作。

**调优循环**：
```
1. 运行评估器
2. 读评估器的详细日志
3. 找到评估器判断与人工判断分歧的具体例子
4. 更新评估器 prompt（具体化标准，加强"怀疑"倾向）
5. 重复 3-4 轮，直到评估器评分与人工判断高度一致
```

### Sprint Contract 机制

生成前对齐期望：在任何代码被写之前，Generator 和 Evaluator 协商"完成意味着什么"。

```
Sprint Contract 示例结构：
{
  "sprint_goal": "实现用户身份验证流程",
  "acceptance_criteria": [
    "AC1: 用户可以用邮箱+密码登录，成功后返回 JWT token",
    "AC2: 密码错误时返回 401，不泄露用户是否存在",
    "AC3: 连续 5 次失败后账户锁定 30 分钟",
    "AC4: token 有效期 24 小时，过期后返回 401",
    ...（27个验收标准）
  ],
  "verification_method": {
    "AC1": "POST /auth/login 返回 200 和有效 JWT",
    "AC2": "POST /auth/login 错误密码返回 401",
    ...
  }
}
```

验收标准的粒度决定了反馈的可操作性。27 个标准的 Sprint Contract，让评估器的反馈能直接指向需要修复的具体代码。

---

## 4.4 Harness 简化原则

每当新模型发布，重新审视每个组件的假设是否依然成立：

```
评估清单（新模型发布时）：
□ 上下文重置：新模型还有上下文焦虑吗？
□ Sprint 分解：新模型能在单次运行里完成吗？
□ 独立评估器：对这类任务，新模型能自我评估了吗？
□ 工具调用重试：新模型的成功率提高了，重试逻辑还需要吗？
```

**评估器价值的动态性**：

```
评估器的价值 = f(任务复杂度, 模型当前能力边界)

任务在边界内 → 评估器是开销
任务在边界上 → 评估器价值最大
任务远超边界 → 评估器也帮不上忙
```

**来源**：harness-design · demystifying-evals
