# 四类 Agent 评估范式

> 核心命题：不同类型 agent 的"成功"有本质差异，这决定了评估基础设施和 grader 组合的不同。

**来源**：demystifying-evals · tau-bench

---

## 编码 Agent

天然优势：软件正确性可被自动验证，确定性 grader 天然适合。

**SWE-Bench Verified**：给真实 GitHub issue，用原始代码库测试套件验证，必须修复失败测试且不破坏已通过测试。LLM 一年内从 40% → >80%，接近饱和。

**Terminal-Bench**：端到端技术任务（编译 Linux kernel、训练 ML 模型），关注系统级执行能力。

测试通过是必要条件，不是充分条件。Transcript 评估补充代码质量、工具使用合理性等维度。

---

## 对话 Agent

根本区别：**交互质量本身是产品价值的一部分**，不只是通向结果的路径。

通常需要第二个 LLM 模拟用户（τ-Bench 的核心设计）。当分数低时，需要区分是 agent 表现差，还是用户模拟不真实。

**多维度成功标准**：
- 状态检查（outcome）：ticket 是否 resolved，退款是否 processed
- LLM rubric（transcript 质量）：同理心、解释清晰度、工具使用
- Tool call 验证（合规性）：身份验证、金额范围
- 轮数约束（效率）：max_turns

τ-Bench 的设计：用数据库状态比较替代主观评判，但只能捕捉结果正确性，无法捕捉流程合规性。

---

## 研究 Agent

三重挑战：主观性（什么叫全面？）、动态性（参考内容会变）、开放性（长篇输出更多出错空间）。

**BrowseComp 设计哲学**："容易验证但难以找到答案"——解决核心矛盾：太容易无法区分能力，太难无法验证答案。

推荐 grader 组合：Groundedness check（防幻觉）+ Coverage check（防遗漏）+ Source quality check + Exact match（可验证子问题）+ LLM judge（综合分析）。

---

## 计算机使用 Agent

必须在真实或沙盒环境里验证后端状态，前端显示不可信。

**WebArena**：浏览器任务，URL + 页面状态验证导航，后端状态验证数据修改。
**OSWorld**：完整操作系统控制，检查文件系统、应用配置、数据库、UI 元素属性。

效率权衡：DOM 交互执行快但 token 多；截图更 token 高效但执行慢。Claude for Chrome 专门构建 eval 验证 agent 是否在正确场景选择正确交互方式。

---

## 跨类型共同规律

1. Outcome 验证 > Transcript 验证：所有类型都强调后端状态验证
2. 确定性 + LLM 的组合是标配
3. 参考 benchmark 是起点，不是终点
