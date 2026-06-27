# Benchmark 横向对比

**更新说明**：随着读完更多论文持续补充。已读：τ-Bench。待读：SWE-Bench · BrowseComp · WebArena。

---

## 已知 Benchmark 对比

| 维度 | τ-Bench | SWE-Bench Verified | BrowseComp | WebArena / OSWorld |
|------|---------|-------------------|------------|-------------------|
| **Agent 类型** | 对话 | 编码 | 研究/搜索 | 计算机使用 |
| **用户交互** | ✅ 多轮对话 | ❌ | ❌ | ❌ |
| **Policy 遵循** | ✅ 核心考察 | ❌ | ❌ | 部分 |
| **Grader** | 数据库状态比较 | 单元测试 | 精确匹配 | URL/状态检查 |
| **稳定性度量** | pass^k（首提） | pass@k | 单次 | 单次 |
| **任务数量** | 165（两域） | 500+ | 1266 | 812 |
| **环境** | 模拟数据库 | 真实 GitHub repo | 开放网络 | 真实浏览器/OS |
| **来源文件** | [tau-bench.md](../../sources/papers/tau-bench.md) | 待读 | 待读 | 待读 |

---

## 各 Benchmark 的核心设计贡献

**τ-Bench**：提出 pass^k 指标；用户 LM 模拟；数据库状态验证替代主观评判；"唯一性"任务设计原则

**SWE-Bench Verified**：用真实代码库的测试套件作为 grader，测的是真实工程问题，不是构造题

**BrowseComp**："容易验证但难以找到答案"——解决研究 agent eval 的核心矛盾

**WebArena / OSWorld**：GUI 环境的后端状态验证；DOM vs 截图的效率权衡
