# Agent 评估完整体系

## M1：评估的基础认知

- 为什么 agent eval 和普通 LLM eval 根本不同
- 核心术语：outcome / trajectory / trial / harness
- 评估的认识论边界（eval 能做什么，不能做什么）

## M2：评估对象的分类体系

- 按验证类型：确定性 vs 语义判断
- 按评估层次：outcome / trajectory / tool call / 中间状态
- 按时序：单步 vs 多步 vs 完整 episode

## M3：Grader 设计

- 三类 grader 的选择逻辑
- Tool call 验证的具体实现（你说"不知道怎么写"的部分）
- LLM-as-Judge 的工程细节
- 防 bypass / 防 hack 的设计

## M4：测试用例设计

- 从哪里来（生产日志、专家构造、自动生成）
- 好用例的标准（无歧义、可验证、平衡）
- 测试集的覆盖策略
- 用例的生命周期管理

## M5：Harness 设计与评估

- Harness 本身怎么评估（你提到的 harness 评估）
- 生成-评估分离架构
- Sprint Contract 机制
- Harness 随模型演进的简化原则

## M6：线上监控与闭环

- 发布前 / 发布后的评估分工
- 线上问题如何及时发现（你的问题）
- 问题发现后如何沉淀为测试用例
- Swiss Cheese Model：多层防御体系

## M7：抽象问题的评估

- "推理质量下降"这类主观感知怎么评估
- 分布漂移的检测
- Eval 饱和的识别与应对
- 没有标注数据时怎么办

## M8：前沿研究与建设性观点

- τ-Bench / SWE-Bench / BrowseComp 等的设计思想
- 当前方法的局限与开放问题
- 你自己的优化方向和思考
