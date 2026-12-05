# 自动驾驶、机器人与开源趋势日报

## 最新一期｜2026-12-06

- [arXiv 独立报告](reports/2026-12-06/arxiv.md)
- [GitHub Trending 独立报告](reports/2026-12-06/github-trending.md)
- [分类趋势总结](CATEGORY_SUMMARY.md)

以下直接展示本期报告正文。

# arXiv 自动驾驶、机器人与具身智能晨报｜2026-12-06

## 日期与证据口径

检索截至北京时间 2026-12-06 06:00。原计划覆盖 **2026-12-04 UTC** 的新提交，并按题目、作者、摘要和实验数据精选 5–8 篇。`export.arxiv.org` API、`arxiv.org` 检索页和月度检索在本轮均超时；因此未取得可以逐篇核验的当日元数据。为避免把 12-03 已报道论文重标为新稿，也避免根据搜索摘要臆造作者、机制或数字，本期不补写未经核验的论文条目。

## 自动驾驶／移动自治

本轮无可核验的新条目。最近一次可核验的 12-03 UTC 批次已在 [2026-12-05 报告](reports/2026-12-05/arxiv.md) 完整收录，不重复计入本期。

## 机器人／具身智能

本轮无可核验的新条目。待 API 恢复后，应优先筛查 12-04 UTC 的 `cs.RO`、`cs.AI`、`cs.CV` 中 robot learning、manipulation、navigation 与 embodied AI，并仅在确认 v1 日期后补入。

## 交叉方向（SLAM／3D／世界模型）

本轮无可核验的新条目。后续补检会单列 3D/SLAM、世界模型和规划论文，不能将检索失败解释为该方向没有新工作。

## 趋势判断

- 本期没有新增论文证据，故不改变跨期的技术判断。
- **待跟进：** 恢复后优先补齐 12-04 UTC 批次，逐篇确认提交日期、版本、作者／机构、摘要中的方法与作者报告数字；若没有足够新稿，明确标注回溯日期和选择原因。

## 检索入口与异常

- [arXiv API](https://export.arxiv.org/api/query?search_query=cat%3Acs.RO%20OR%20cat%3Acs.CV&start=0&max_results=100&sortBy=submittedDate&sortOrder=descending)：本轮连接超时。
- [arXiv 高级检索](https://arxiv.org/search/advanced)：本轮连接超时。

# GitHub 开源趋势晨报｜2026-12-06

## 时间与证据口径

检索截至北京时间 2026-12-06 06:00。以下“今日增星”来自 GitHub `Trending / daily` 页面同一时点的显示，当前 stars、语言、许可证和项目简介来自 GitHub Repository API 快照；二者时点可能略有差异。项目走红原因均为编辑推断，不把它当作平台归因或质量证明。

| 项目 | 当前 stars | Trending 今日增星 | 语言／类别 |
| --- | ---: | ---: | --- |
| [awesome-design-md](https://github.com/VoltAgent/awesome-design-md) | 134,678 | +1,682 | 未声明／设计系统与 Agent 工件 |
| [mattpocock/skills](https://github.com/mattpocock/skills) | 340,416 | +1,117 | Shell／工程 Skills |
| [openui](https://github.com/thesysdev/openui) | 18,115 | +969 | TypeScript／生成式 UI |
| [Niko1221/Strata](https://github.com/Niko1221/Strata) | 见 Trending 页面 | +787 | 未核验／开发工具 |
| [Infisical](https://github.com/Infisical/infisical) | 31,900 | +513 | TypeScript／密钥与 Agent 安全 |
| [chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) | 60,944 | +346 | TypeScript／浏览器调试 MCP |
| [cursor/plugins](https://github.com/cursor/plugins) | 21,878 | +276 | TypeScript／Agent 插件规范 |
| [unsloth](https://github.com/unslothai/unsloth) | 81,164 | +175 | Python／本地训练与推理 |

> `Strata` 的今日增星来自官方 Trending 页面；本轮未将其纳入下述精选，以免在 API 元数据未复核时推断用途和许可。

## 精选项目

### [awesome-design-md](https://github.com/VoltAgent/awesome-design-md)｜134,678 stars，+1,682

MIT；仓库汇集品牌设计系统的 `DESIGN.md` 分析，供 coding agent 生成匹配 UI。适合将视觉规范版本化交给前端 Agent 的团队。走红原因（推断）是它把设计上下文变成可复制工件；但品牌资产、版权、无障碍与安全审查仍需独立把关。

### [mattpocock/skills](https://github.com/mattpocock/skills)｜340,416 stars，+1,117

Shell、MIT；自述为来自 `.agents` 目录的工程 Skills。适合固化重复工程流程；引入前应审计命令、副作用、依赖、网络/凭据范围与许可证兼容性。

### [openui](https://github.com/thesysdev/openui)｜18,115 stars，+969

TypeScript、MIT；生成式 UI 的开放标准，topics 包括 agent、React 与 AG-UI。适合为 Agent 输出构建可交互、可测试 UI 的团队；需评估 schema 演进、数据暴露、组件注入和可访问性回归。

### [Infisical](https://github.com/Infisical/infisical)｜31,900 stars，+513

TypeScript，API 标记 `NOASSERTION`；覆盖 secrets、证书和 AI Agent 安全。适合将 Agent 凭据、服务身份和审计纳入统一治理；生产接入前核验许可证、轮换、最小权限、脱敏与隔离。

### [chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp)｜60,944 stars，+346

TypeScript、Apache-2.0；面向 coding agent 的 Chrome DevTools MCP。适合 Agent 调试 Web 应用；须限制站点、登录态、下载、表单提交和 DevTools 敏感数据外泄。

### [cursor/plugins](https://github.com/cursor/plugins)｜21,878 stars，+276

TypeScript；Cursor 插件规范及官方插件，API 未声明许可证。适合研究插件分发与扩展接口；应审查插件权限、供应链和升级策略。

### [unsloth](https://github.com/unslothai/unsloth)｜81,164 stars，+175

Python、Apache-2.0；本地运行/训练 LLM 与 diffusion 模型的 UI，覆盖 GGUF、MLX 等。适合本地实验、微调和推理；应确认权重/数据许可、资源、供应链、网络行为和 benchmark 复现性。

### [omlx](https://github.com/jundot/omlx)｜24,444 stars，+75

Python、Apache-2.0；带 continuous batching 与 SSD cache 的 Apple Silicon LLM 推理服务器，提供 macOS 菜单栏和 OpenAI API。适合本地共享推理；应压测并发、缓存、模型完整性、LAN 暴露和资源上限。

## 技术趋势与社区偏好

- **Skills、设计规范和界面协议正在同样成为 Agent 输入资产。** 它们需要版本、审查、评测与回滚，而不只是收藏。
- **真实执行面扩大，权限治理前移。** 浏览器 MCP、插件接口与密钥平台要求对登录态、秘密、外部输入和写操作实行最小权限、审计与撤销。
- **本地部署持续受欢迎。** 可控成本和数据边界很重要，但本地不自动等于安全或可复现。

## 证据链接

- [GitHub Trending（daily）](https://github.com/trending?since=daily)：今日增星依据。
- [GitHub Repository API](https://api.github.com/repos/VoltAgent/awesome-design-md)：当前元数据依据；其他项目使用对应 `/repos/{owner}/{repo}` 端点。

## 分类趋势、历史归档与内容标准

- [跨期分类总结](CATEGORY_SUMMARY.md)：按自动驾驶、机器人／具身智能、SLAM/3D/长期自治、GitHub Agent/Skills/基础设施/生产力维护。
- [历史报告目录](reports/)：按 `reports/YYYY-MM-DD/` 归档每期两份独立报告。
- 内容标准：arXiv 只写入可核验的版本、日期、方法和作者报告实验；GitHub 将 Trending 增星、API 当前快照和编辑推断明确分开。来源不可达时记录异常和待补检范围，不以旧稿冒充当天新稿。
