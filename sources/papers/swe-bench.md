# SWE-Bench / SWE-Bench Verified

**原始论文**：[SWE-bench: Can Language Models Resolve Real-World GitHub Issues?](https://arxiv.org/abs/2310.06770)
**作者**：Carlos E. Jimenez, John Yang, Alexander Wettig, Shunyu Yao, Kexin Pei, Ofir Press, Karthik Narasimhan（Princeton NLP）
**发布时间**：2023年10月（ICLR 2024）

**SWE-Bench Verified**：[Introducing SWE-bench Verified](https://openai.com/index/introducing-swe-bench-verified/)
**发起方**：OpenAI（与 Princeton NLP 合作）
**发布时间**：2024年8月

---

## 解决的问题

现有编码 benchmark（HumanEval、MBPP 等）都是构造题——函数签名和测试用例都是人工设计的，和真实软件工程严重脱节。

SWE-Bench 的核心思路：**从真实 GitHub issue 里构建任务，用原始代码库自己的测试套件来验证解法。** Grader 不需要人工写，代码库本身就是 grader。

---

## 任务结构

每个 sample 来自一个真实的已解决 GitHub issue：

```
输入（agent 可见）：
  - problem statement（GitHub issue 原文）
  - 代码库（完整访问权限）

目标：
  - 编辑代码库文件，生成 patch 解决 issue

验证（agent 不可见）：
  - FAIL_TO_PASS tests：这些测试在 PR 前失败、PR 后通过
    → 验证 issue 被正确解决
  - PASS_TO_PASS tests：这些测试在 PR 前后都通过
    → 验证没有破坏已有功能
```

两类测试都必须通过，patch 才算成功。

**数据规模**：12 个 Python 开源仓库，原始 2294 个 samples。

---

## SWE-Bench Verified：为什么需要重新验证

OpenAI 在使用原始 SWE-Bench 时发现三个系统性问题：

**① 测试用例过于具体或无关**

典型案例：`scikit-learn-14520` 要求 agent 修复 `copy` 参数被忽略的 bug。但验证测试要求解法必须触发一条精确的 DeprecationWarning 消息——这个消息只在 PR 的讨论里提到，agent 根本看不到。这是一个技术上可解但在 eval 框架下不可解的任务。

**② 问题描述欠规范**

38.3% 的 samples 被标注为"问题描述欠规范"——agent 无法从问题描述里明确知道期望的行为是什么。

**③ 环境配置不稳定**

开发环境有时无法可靠搭建，导致测试失败与解法质量无关。

这三个问题使得原始 SWE-Bench 系统性低估了模型的真实能力。

---

## 验证方法

OpenAI 与 93 名有经验的 Python 开发者合作，手工标注了 1699 个随机样本：

**标注维度**：
- 问题描述是否欠规范（0-3 级严重度）
- FAIL_TO_PASS 测试是否会错误拒绝有效解法（0-3 级严重度）
- 其他重大问题（自由填写）
- 预计解决时间（难度代理指标）

**质量控制**：
- 每个 sample 由 3 名标注者独立标注
- 采用最高严重度的保守集成策略
- 标注者需通过测验（50 个预标注样本）才能参与

**结果**：68.3% 的样本因欠规范、不公平测试或其他问题被过滤掉。500 个高质量样本构成 SWE-Bench Verified。

---

## Grader 设计分析

SWE-Bench 的 grader 是**纯确定性的**：运行测试，check pass/fail，没有任何主观判断。

这个设计的精妙之处：
- **Grader 本身无需维护**：代码库的测试套件是开发者已有的，不是为 eval 单独写的
- **Grader 是领域专家写的**：不是 eval 设计者对"什么是正确"的判断，是原始开发者的判断
- **避免了 LLM grader 的主观性**：完全客观，可复现

但这个设计也有内生局限：
- **测试覆盖不完整**：通过测试 ≠ 真正正确解决了问题（SWE-Bench+ 发现 31.08% 的通过 patch 因测试用例弱而属于"可疑通过"）
- **数据泄露风险**：94% 的 issues 在主流 LLM 知识截止日期之前创建，存在训练数据污染风险
- **解答泄露问题**：32.67% 的成功 patch 中，解法实际上已经在 issue 评论里直接给出了

---

## 核心实验数据

| 模型/方法 | SWE-Bench 原始 | SWE-Bench Verified |
|---------|-------------|-------------------|
| GPT-4o（最佳 scaffold） | 16% | 33.2% |
| Agentless + GPT-4o | ~16% | ~33% |
| Claude Opus 4（tools） | — | >70% |

从 16% → 70%+ 的历程，揭示了 eval 饱和的过程：SWE-Bench Verified 曾经是能力 eval，现在正在成为回归 eval。

**Docker 化 harness**：Verified 版本同时发布了基于 Docker 容器的评估 harness，解决环境配置不稳定问题。每个任务在独立容器里运行，保证 trial 间的环境隔离。

---

## 对 knowledge/ 的补充

**→ concepts/01-what-is-eval.md**：SWE-Bench Verified 是"eval 本身需要被评估"的最强案例——68.3% 的样本有质量问题，修复后分数翻倍

**→ concepts/02-grader-design.md**：纯确定性 grader 的极致实现；"测试通过是必要条件不是充分条件"的具体数据支撑

**→ concepts/03-metrics.md**：从 16% 到 70%+ 是 eval 饱和的完整案例，能力 eval → 回归 eval 的转变

**→ concepts/04-agent-types.md**：编码 agent 评估范式的权威参考

**→ knowledge/learning-path/M3-grader-design.md**：FAIL_TO_PASS / PASS_TO_PASS 的双测试结构，是 tool call 验证设计的类比原型
