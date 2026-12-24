<!--
维护约定
1. 「精选贡献」最多保留 4 条，有更硬的 PR 合并后替换最弱的一条。
2. 新合并的 PR 加到对应仓库折叠块里的分类下；新仓库复制一个 <details> 块即可。
3. 合并数、Star 数都是徽章实时统计，正文里不写死数字。
-->

<div align="center">

<h1>Sun Shihao · Agent Engineer</h1>

<p>做 Agent 系统，也给成熟的 Agent 框架修真实的 bug。</p>

<p>
  <a href="mailto:1665738773@qq.com"><img src="https://img.shields.io/badge/Open_to_Work-Agent_实习%20%2F%20全职-2ea44f?style=for-the-badge" alt="Open to Work" /></a>
  <a href="mailto:1665738773@qq.com"><img src="https://img.shields.io/badge/Email-1665738773%40qq.com-d14836?style=for-the-badge" alt="Email" /></a>
</p>

<p>
  <a href="https://github.com/search?q=author%3Asun-sh+is%3Apr+is%3Amerged+-user%3Asun-sh&type=pullrequests"><img src="https://img.shields.io/github/issues-search?query=author%3Asun-sh%20is%3Apr%20is%3Amerged%20-user%3Asun-sh&label=Merged%20PRs&color=2ea44f&style=flat-square" alt="Merged PRs" /></a>
  <img src="https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white" alt="Go" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
</p>

</div>

我关注 Agent 落到生产时最容易出问题的几个地方：流式输出、并发、中断下的正确性，工具与 Skill 的安全边界，以及怎么用评测证明效果。

---

## 精选贡献

| | 问题 | 做法与结果 |
| --- | --- | --- |
| **性能**<br/>[WeKnora #4544](https://github.com/Tencent/WeKnora/pull/4544) | 文档来源定位对每个片段都全文扫描一遍，耗时随「行数 × 文档长度」增长 | 改为单次扫描建立匹配索引，并用差分测试与旧实现逐一比对结果；2,000 行 CSV **395ms → 10.4ms** |
| **并发**<br/>[WeKnora #5328](https://github.com/Tencent/WeKnora/pull/5328) | 并发抽取知识图谱时，两个事务以相反顺序锁住同一批实体，触发 Neo4j 死锁 | 节点和关系按统一规则排序后再合并，从根源消除锁顺序环，而不是靠重试兜底；边的方向保持不变 |
| **安全**<br/>[DeerFlow #7081](https://github.com/bytedance/deer-flow/pull/7081) | Skill 包的可执行文件检测只在文件开头匹配 ELF / PE / Mach-O 标识，前面加一个空白字节就能同时绕过三层检查 | 检测时跳过有限长度的前置填充，三层检查共用同一逻辑，补充 10 个回归用例 |
| **Agent 流式**<br/>[WeKnora #4780](https://github.com/Tencent/WeKnora/pull/4780) | 模型流式回答到一半报错重试，失败的半截草稿和重试结果被拼在一起展示和保存 | 重试前撤回失败草稿；用户主动停止时保留已输出内容 |

## 开源贡献

<details>
<summary>
  <b>Tencent/WeKnora</b> · Go · RAG / Agent 知识库平台 &nbsp;
  <img src="https://img.shields.io/github/stars/Tencent/WeKnora?style=flat-square&label=Stars" alt="Stars" />
  <img src="https://img.shields.io/github/issues-search?query=repo%3ATencent%2FWeKnora%20is%3Apr%20is%3Amerged%20author%3Asun-sh&label=merged&color=2ea44f&style=flat-square" alt="Merged" />
</summary>

<br/>

**性能**
- [#4544](https://github.com/Tencent/WeKnora/pull/4544) 文档来源定位改为单次扫描建索引，2,000 行 395ms → 10.4ms
- [#5373](https://github.com/Tencent/WeKnora/pull/5373) Agent 每轮启动前的知识库元数据读取，从 2N 次串行查询合并为 1 次批量查询
- [#5368](https://github.com/Tencent/WeKnora/pull/5368) 加载 Agent 对话历史时跳过用不到的附件查询
- [#5036](https://github.com/Tencent/WeKnora/pull/5036) Wiki 图谱悬停与布局动画只更新变化的节点和边，不再整图重写 SVG

**并发与可靠性**
- [#5328](https://github.com/Tencent/WeKnora/pull/5328) 统一 Neo4j 合并时的加锁顺序，消除并发图谱写入的死锁
- [#4884](https://github.com/Tencent/WeKnora/pull/4884) 知识图谱查询的并发 worker 加 panic 隔离，单个知识库出错不再导致进程退出
- [#4780](https://github.com/Tencent/WeKnora/pull/4780) 流式回答失败重试前撤回残留草稿
- [#4659](https://github.com/Tencent/WeKnora/pull/4659) 多知识库检索按 Embedding 维度分组，避免同模型不同维度的向量混用

**编码与文件处理**
- [#4609](https://github.com/Tencent/WeKnora/pull/4609) · [#4583](https://github.com/Tencent/WeKnora/pull/4583) 错误信息按 UTF-8 字符边界截断，中文报错不再出现乱码
- [#4647](https://github.com/Tencent/WeKnora/pull/4647) · [#4752](https://github.com/Tencent/WeKnora/pull/4752) 上传时正确转义文件名、IM 附件保留原始文件名

**功能**
- [#4707](https://github.com/Tencent/WeKnora/pull/4707) Wiki 知识库支持「仅手动维护」：关闭自动生成，切换时安全清理排队任务（后端、前端、6 种语言与 API 文档）

<a href="https://github.com/Tencent/WeKnora/pulls?q=is%3Apr+is%3Amerged+author%3Asun-sh">全部已合并 PR →</a>

</details>

<details>
<summary>
  <b>bytedance/deer-flow</b> · Python · 长任务 SuperAgent 框架 &nbsp;
  <img src="https://img.shields.io/github/stars/bytedance/deer-flow?style=flat-square&label=Stars" alt="Stars" />
  <img src="https://img.shields.io/github/issues-search?query=repo%3Abytedance%2Fdeer-flow%20is%3Apr%20is%3Amerged%20author%3Asun-sh&label=merged&color=2ea44f&style=flat-square" alt="Merged" />
</summary>

<br/>

**安全**
- [#7081](https://github.com/bytedance/deer-flow/pull/7081) Skill 包可执行文件检测可被前置空白字节绕过，修复后预检、解压、目录扫描三层同时生效

**可靠性**
- [#7360](https://github.com/bytedance/deer-flow/pull/7360) 项目文档上传被取消时清理暂存文件，且不改变原有的响应语义

<a href="https://github.com/bytedance/deer-flow/pulls?q=is%3Apr+is%3Amerged+author%3Asun-sh">全部已合并 PR →</a>

</details>

<details>
<summary>
  <b>langgenius/dify</b> · Python · LLM 应用与 Agent 平台 &nbsp;
  <img src="https://img.shields.io/github/stars/langgenius/dify?style=flat-square&label=Stars" alt="Stars" />
  <img src="https://img.shields.io/github/issues-search?query=repo%3Alanggenius%2Fdify%20is%3Apr%20is%3Amerged%20author%3Asun-sh&label=merged&color=2ea44f&style=flat-square" alt="Merged" />
</summary>

<br/>

**类型安全**
- [#48753](https://github.com/langgenius/dify/pull/48753) · [#48754](https://github.com/langgenius/dify/pull/48754) CoT Agent 输出解析器与 Agent App 运行时的测试通过 strict pyrefly 检查

<a href="https://github.com/langgenius/dify/pulls?q=is%3Apr+is%3Amerged+author%3Asun-sh">全部已合并 PR →</a>

</details>

---

## 个人项目

### [Forge Agent](https://github.com/sun-sh/forge-agent) · 本机 Coding Agent · TypeScript

> 让 Coding Agent 交付的代码「改了什么、验证过没有、中断后能不能接着做」都有据可查。

- 模型与工具循环基于 [Pi](https://github.com/earendil-works/pi)，我实现上层的**宿主控制**：任务状态机、检查点恢复、五维预算、写时零副作用语法诊断、零配置受影响测试门禁（`DirectEvidenceGate`）、可选 Docker 容器沙箱（`--network none` / `--cap-drop=ALL` / `--read-only`）与防 TOCTOU 保护路径
- 接入 **MCP 四种暴露策略**（`Codemode / Deferred / Direct / Hidden`）、**三层跨会话记忆**（`global / project / session` + `provenance` 审阅队列）与独立 worktree 子 Agent 补丁提案；**1,020 条测试**与独立无头浏览器 CI 全绿
- 保留多轮 **SWE-bench Lite 消融、逐题失败归因与 Forge Direct vs 底层 Bare Pi 对照**：用历史数据证伪默认独立 Reviewer，以 `InspectReadGuard` 将 `planned` 总 Token 降低 **61.6%**；在最新 3 个陌生仓库对照中依据 trace 删除负收益常驻 prompt/重复测试工具，将 Direct Token 压降 **37.3%**（通过率与 Bare Pi 持平 4/6，明确宿主治理与 fail-closed 护栏边界）

### [Atlas BI](https://github.com/sun-sh/atlas-bi-nl2sql) · 电商 NL2SQL 分析平台 · Python

> 用中文问经营数据，得到只读、可核对的 SQL 和结论。

- **LangGraph** 有界自修复编排 + **`semantic.yaml` 单一事实源**（统一驱动 DDL、Prompt、指标表达式与过滤映射），并通过第二套 **B2B SaaS 订阅分析**业务域（`GET /api/domains`）验证跨 Schema 泛化
- **SQL 安全、租户 RLS 与密钥管理**：`sqlglot` 全 AST 与独立 `DBAPIAdapter` 双层拦截写入/DDL/可写 CTE/行锁，支持 `X-Tenant-Id` AST 租户行级权限（防 `OR 1=1` 绕过）与外部 DSN Fernet 认证加密落盘；非超管 PG16 与非 root MySQL 8.0 真实库 CI 验证只读与超时；解读须过 `result_digest` 零误差精度核对
- **工程与评测**：支持 Docker Compose 一键部署，**341 条测试**（含 6 页面 Playwright E2E、SSE 粘帧、可写 CTE、DSN 加密、多租户 RLS 与故障注入）接入 CI；独立 holdout 集答案正确 30/30

<div align="center">
<br />
正在找 <b>Agent 相关的实习 / 全职</b>，欢迎通过 <a href="mailto:1665738773@qq.com">1665738773@qq.com</a> 联系我。
</div>
