<!--
维护约定
1. 「精选贡献」最多保留 4 条，有更硬的 PR 合并后替换最弱的一条。
2. 新合并的 PR 加到对应仓库折叠块里的分类下；新仓库复制一个 <details> 块即可。
3. 合并数、Star 数、最新版本均为徽章实时统计，正文不写死动态数字。
-->

<div align="center">

<h1>Sun Shihao · Agent Engineer</h1>

<p>专注 Agent 运行时、知识检索（RAG / 记忆）、工具系统与评测工程</p>

<p>
  <a href="mailto:1665738773@qq.com"><img src="https://img.shields.io/badge/Open_to_Work-Agent_实习%20%2F%20全职-2ea44f?style=for-the-badge" alt="Open to Work" /></a>
  <a href="mailto:1665738773@qq.com"><img src="https://img.shields.io/badge/Email-1665738773%40qq.com-d14836?style=for-the-badge" alt="Email" /></a>
  <a href="https://github.com/search?q=author%3Asun-sh+is%3Apr+is%3Amerged+-user%3Asun-sh&type=pullrequests"><img src="https://img.shields.io/github/issues-search?query=author%3Asun-sh%20is%3Apr%20is%3Amerged%20-user%3Asun-sh&label=Merged%20PRs&color=2ea44f&style=for-the-badge" alt="Merged PRs" /></a>
</p>

<p>
  <img src="https://img.shields.io/badge/Coding_Agent-24292f?style=flat-square" alt="Coding Agent" />
  <img src="https://img.shields.io/badge/RAG_%26_Knowledge_Graph-24292f?style=flat-square" alt="RAG & Knowledge Graph" />
  <img src="https://img.shields.io/badge/MCP_%26_Skills-24292f?style=flat-square" alt="MCP & Skills" />
  <img src="https://img.shields.io/badge/Context_%26_Memory-24292f?style=flat-square" alt="Context & Memory" />
  <img src="https://img.shields.io/badge/LangGraph_%26_NL2SQL-24292f?style=flat-square" alt="LangGraph & NL2SQL" />
  <img src="https://img.shields.io/badge/Agent_Eval-24292f?style=flat-square" alt="Agent Eval" />
</p>

</div>

---

## 精选贡献

| 项目 / PR | 问题 | 做法与结果 |
| --- | --- | --- |
| **性能**<br/>[WeKnora](https://github.com/Tencent/WeKnora) · [#4544](https://github.com/Tencent/WeKnora/pull/4544) | 文档来源定位对每个片段都全文扫一遍，耗时随「行数 × 文档长度」增长 | 改为单次扫描建索引，并用差分测试比对旧实现；2,000 行 CSV **395ms → 10.4ms** |
| **并发**<br/>[WeKnora](https://github.com/Tencent/WeKnora) · [#5328](https://github.com/Tencent/WeKnora/pull/5328) | 并发抽取知识图谱时，两个事务以相反顺序锁同一批实体，触发 Neo4j 死锁 | 合并前对节点和关系按统一规则排序，消除锁顺序环，同时保持边的方向不变 |
| **安全**<br/>[DeerFlow](https://github.com/bytedance/deer-flow) · [#7081](https://github.com/bytedance/deer-flow/pull/7081) | Skill 包可执行文件检测只看文件开头魔数，前面加空白字节就能绕过三层检查 | 跳过有限长度前置填充，三层检查统一逻辑，补 10 个回归用例 |
| **流式**<br/>[WeKnora](https://github.com/Tencent/WeKnora) · [#4780](https://github.com/Tencent/WeKnora/pull/4780) | 流式回答中途报错重试时，残缺草稿和重试结果被拼在一起展示和入库 | 重试前撤回失败草稿；用户主动停止时保留已输出内容 |

## 开源贡献

<details>
<summary>
  <a href="https://github.com/Tencent/WeKnora"><b>Tencent/WeKnora</b></a> · RAG / Agent 知识库平台 &nbsp;
  <a href="https://github.com/Tencent/WeKnora"><img src="https://img.shields.io/github/stars/Tencent/WeKnora?style=flat-square&label=Stars" alt="Stars" /></a>
  <a href="https://github.com/Tencent/WeKnora/pulls?q=is%3Apr+is%3Amerged+author%3Asun-sh"><img src="https://img.shields.io/github/issues-search?query=repo%3ATencent%2FWeKnora%20is%3Apr%20is%3Amerged%20author%3Asun-sh&label=merged&color=2ea44f&style=flat-square" alt="Merged" /></a>
</summary>

<br/>

**性能**
- [#4544](https://github.com/Tencent/WeKnora/pull/4544) 文档来源定位改为单次扫描建索引，2,000 行 395ms → 10.4ms
- [#5373](https://github.com/Tencent/WeKnora/pull/5373) Agent 每轮启动前的知识库元数据读取，从 2N 次串行查询合并为 1 次批量查询
- [#5368](https://github.com/Tencent/WeKnora/pull/5368) 加载 Agent 对话历史时跳过用不到的附件查询
- [#5036](https://github.com/Tencent/WeKnora/pull/5036) Wiki 图谱悬停与布局动画只更新变化的节点和边，不再整图重写 SVG

**并发与可靠性**
- [#5328](https://github.com/Tencent/WeKnora/pull/5328) 统一 Neo4j 合并时的加锁顺序，消除并发图谱写入死锁
- [#4884](https://github.com/Tencent/WeKnora/pull/4884) 知识图谱查询并发 worker 加 panic 隔离，单库出错不再拖垮进程
- [#4780](https://github.com/Tencent/WeKnora/pull/4780) 流式回答失败重试前撤回残留草稿
- [#4659](https://github.com/Tencent/WeKnora/pull/4659) 多知识库检索按 Embedding 维度分组，避免同模型不同维度向量混用

**编码与文件处理**
- [#4609](https://github.com/Tencent/WeKnora/pull/4609) · [#4583](https://github.com/Tencent/WeKnora/pull/4583) 错误信息按 UTF-8 字符边界截断，避免中文乱码
- [#4647](https://github.com/Tencent/WeKnora/pull/4647) · [#4752](https://github.com/Tencent/WeKnora/pull/4752) 上传时转义文件名、IM 附件保留原始文件名

**功能**
- [#4707](https://github.com/Tencent/WeKnora/pull/4707) Wiki 知识库支持「仅手动维护」，关闭自动生成并安全清理排队任务

<a href="https://github.com/Tencent/WeKnora">仓库主页</a> · <a href="https://github.com/Tencent/WeKnora/pulls?q=is%3Apr+is%3Amerged+author%3Asun-sh">全部已合并 PR →</a>

</details>

<details>
<summary>
  <a href="https://github.com/bytedance/deer-flow"><b>bytedance/deer-flow</b></a> · 长任务 SuperAgent 框架 &nbsp;
  <a href="https://github.com/bytedance/deer-flow"><img src="https://img.shields.io/github/stars/bytedance/deer-flow?style=flat-square&label=Stars" alt="Stars" /></a>
  <a href="https://github.com/bytedance/deer-flow/pulls?q=is%3Apr+is%3Amerged+author%3Asun-sh"><img src="https://img.shields.io/github/issues-search?query=repo%3Abytedance%2Fdeer-flow%20is%3Apr%20is%3Amerged%20author%3Asun-sh&label=merged&color=2ea44f&style=flat-square" alt="Merged" /></a>
</summary>

<br/>

**安全**
- [#7081](https://github.com/bytedance/deer-flow/pull/7081) 修复 Skill 包可执行文件检测可被前置空白字节绕过，预检、解压、目录扫描三层同步生效

**可靠性**
- [#7360](https://github.com/bytedance/deer-flow/pull/7360) 项目文档上传取消时清理暂存文件，保持原有响应语义

<a href="https://github.com/bytedance/deer-flow">仓库主页</a> · <a href="https://github.com/bytedance/deer-flow/pulls?q=is%3Apr+is%3Amerged+author%3Asun-sh">全部已合并 PR →</a>

</details>

<details>
<summary>
  <a href="https://github.com/langgenius/dify"><b>langgenius/dify</b></a> · LLM 应用与 Agent 平台 &nbsp;
  <a href="https://github.com/langgenius/dify"><img src="https://img.shields.io/github/stars/langgenius/dify?style=flat-square&label=Stars" alt="Stars" /></a>
  <a href="https://github.com/langgenius/dify/pulls?q=is%3Apr+is%3Amerged+author%3Asun-sh"><img src="https://img.shields.io/github/issues-search?query=repo%3Alanggenius%2Fdify%20is%3Apr%20is%3Amerged%20author%3Asun-sh&label=merged&color=2ea44f&style=flat-square" alt="Merged" /></a>
</summary>

<br/>

**类型安全**
- [#48753](https://github.com/langgenius/dify/pull/48753) · [#48754](https://github.com/langgenius/dify/pull/48754) CoT Agent 输出解析器与 Agent App 运行时测试通过 strict pyrefly 检查

<a href="https://github.com/langgenius/dify">仓库主页</a> · <a href="https://github.com/langgenius/dify/pulls?q=is%3Apr+is%3Amerged+author%3Asun-sh">全部已合并 PR →</a>

</details>

---

## 个人项目

### [Forge Agent](https://github.com/sun-sh/forge-agent) · 本机 Coding Agent

<p>
  <a href="https://github.com/sun-sh/forge-agent"><img src="https://img.shields.io/github/stars/sun-sh/forge-agent?style=flat-square&label=Stars" alt="Stars" /></a>
  <a href="https://github.com/sun-sh/forge-agent/releases/latest"><img src="https://img.shields.io/github/v/release/sun-sh/forge-agent?style=flat-square&label=Release" alt="Release" /></a>
  <a href="https://github.com/sun-sh/forge-agent/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/sun-sh/forge-agent/ci.yml?branch=master&style=flat-square&label=CI" alt="CI" /></a>
</p>

- 基于 [Pi](https://github.com/earendil-works/pi) 做的本机 Web Coding Agent，重点放在上层宿主控制：任务状态机、检查点恢复、受保护文件基线、五维预算、写时语法检查、测试门禁和可选 Docker 沙箱。
- 接入 MCP（stdio / Streamable HTTP 与四种暴露模式）、三层跨会话记忆和基于 Git Worktree 的子任务补丁隔离；4 矩阵 CI（1,026+ 测试）与无头浏览器烟测全绿。
- 配套 SWE-bench Lite 外部 Docker 评测与对照流水线，依据真实执行数据收敛工作流和成本开销。

[项目主页](https://github.com/sun-sh/forge-agent) · [架构说明](https://github.com/sun-sh/forge-agent/blob/master/docs/architecture.md) · [评测记录](https://github.com/sun-sh/forge-agent/blob/master/docs/evaluation.md) · [最新版本](https://github.com/sun-sh/forge-agent/releases/latest)

### [Atlas BI](https://github.com/sun-sh/atlas-bi-nl2sql) · NL2SQL 数据分析平台

<p>
  <a href="https://github.com/sun-sh/atlas-bi-nl2sql"><img src="https://img.shields.io/github/stars/sun-sh/atlas-bi-nl2sql?style=flat-square&label=Stars" alt="Stars" /></a>
  <a href="https://github.com/sun-sh/atlas-bi-nl2sql/releases/latest"><img src="https://img.shields.io/github/v/release/sun-sh/atlas-bi-nl2sql?style=flat-square&label=Release" alt="Release" /></a>
  <a href="https://github.com/sun-sh/atlas-bi-nl2sql/actions"><img src="https://img.shields.io/github/actions/workflow/status/sun-sh/atlas-bi-nl2sql/ci.yml?branch=main&style=flat-square&label=CI" alt="CI" /></a>
</p>

- 中文问业务数据，自动生成只读 SQL 并给出图表和解读；用 LangGraph 做有界自修复，`semantic.yaml` 统一管理 Schema 和指标口径，已跑通电商和 SaaS 两套业务域。
- 通过 `sqlglot` AST 与底层适配器双层拦截写操作和可写 CTE，支持租户行级权限与 DSN 加密落盘，并配有非超管 PostgreSQL 16 和非 root MySQL 8.0 真库 CI。
- 支持 Docker Compose 一键启动，341 条测试（含 Playwright E2E 与故障注入）接入 CI，独立 holdout 集 30/30。

[项目主页](https://github.com/sun-sh/atlas-bi-nl2sql) · [评测文档](https://github.com/sun-sh/atlas-bi-nl2sql/blob/main/docs/EVALUATION.md) · [最新版本](https://github.com/sun-sh/atlas-bi-nl2sql/releases/latest)

<div align="center">
<br />
正在找 <b>Agent 相关的实习 / 全职</b>，欢迎通过 <a href="mailto:1665738773@qq.com">1665738773@qq.com</a> 联系我。
</div>
