# 自动驾驶、机器人与开源趋势日报

## 最新一期｜2026-12-08

- [arXiv 独立报告](reports/2026-12-08/arxiv.md)
- [GitHub Trending 独立报告](reports/2026-12-08/github-trending.md)
- [分类趋势总结](CATEGORY_SUMMARY.md)

以下直接展示本期两份报告正文。

# arXiv 自动驾驶、机器人与具身智能晨报｜2026-12-08

## 日期与证据口径

检索截至北京时间 2026-12-08 06:00。周末后本应优先核验 **2026-12-04 UTC** 的新提交，并在不足时回溯 12-03 至 12-01。实际运行中，`export.arxiv.org` 在 8 秒连接窗口内超时；搜索索引亦未返回可逐篇核验、且未在 12-05 报告中出现的 v1 元数据。

因此本期不以搜索片段拼接论文，也不把 [12-03 UTC 已报道的七篇](../2026-12-05/arxiv.md)伪装成新稿。未能列出 5–8 篇不是研究为空，而是原始证据不可达；恢复后先补 12-04 UTC 并逐项核对 v1 日期、作者／机构、摘要方法与作者报告实验数值。

## 自动驾驶／移动自治

没有新增、可核验且未报道的论文。后续筛查将覆盖 autonomous/self-driving、planning、perception、multi-agent driving 与 navigation；只有原始摘要能支持时，才写入问题、结构、闭环指标与局限。

## 机器人／具身智能

没有新增、可核验且未报道的论文。恢复后优先 robot learning、VLA、manipulation、humanoid 与 embodied AI；真机／仿真边界、失败成本、时延和作者报告的数字将分开记录。

## 交叉方向（SLAM／3D／世界模型）

没有新增、可核验且未报道的论文。补检将单列 SLAM、3D reconstruction、world model、多传感器定位和长期记忆，不能把接口故障解释为技术空白。

## 趋势总结与待办

- 没有新的原始论文证据，因此不修改已有跨期判断。
- 下一轮先补核 **2026-12-04 UTC**，再按日期倒序补 12-03 至 12-01；旧稿会显式标为回溯，绝不重标为当日新稿。
- 写入门槛：可访问的 arXiv 原始链接、v1 日期、作者／机构、摘要支持的机制及实验数字；缺项一律标注“未披露”。

## 检索入口与异常

- [arXiv API](https://export.arxiv.org/api/query?search_query=cat%3Acs.RO%20OR%20cat%3Acs.CV&start=0&max_results=100&sortBy=submittedDate&sortOrder=descending)：本轮连接超时。
- [arXiv 高级检索](https://arxiv.org/search/advanced)：恢复后的逐篇复核入口。

# GitHub 开源趋势晨报｜2026-12-08

## 时间与证据口径

检索截至北京时间 2026-12-08 06:00。日榜数据来自 [GitHub Trending 2026-12-07 归档](https://githubtrending.today/archive/2026-12-07/)在 **2026-12-07 07:13:57 UTC** 的采集，归档明确说明其复制 GitHub Trending；当前 stars、fork、语言、许可证和简介来自本轮 GitHub Repository API。日榜 stars 与当前 API stars 时间点不同，不能相减为严格 24 小时变化；“走红原因”为编辑推断。

| 项目 | 当前 stars | 日榜增星（12-07） | 语言／类别 |
| --- | ---: | ---: | --- |
| [Strata](https://github.com/Niko1221/Strata) | 54,829 | +1,170 | C++／跨硬件本地推理 |
| [OpenWorker](https://github.com/andrewyng/openworker) | 21,608 | +427 | Python／Agent worker |
| [omlx](https://github.com/jundot/omlx) | 24,995 | +306 | Python／Apple Silicon 推理 |
| [basalt](https://github.com/jesdga95/basalt) | 3,975 | +304 | C++／Blackwell 本地推理 |
| [Infisical](https://github.com/Infisical/infisical) | 33,031 | +702 | TypeScript／秘密与 Agent 访问控制 |
| [chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) | 61,735 | +405 | TypeScript／浏览器 MCP |
| [icm-architect](https://github.com/RinDig/icm-architect) | 7,662 | +2,723 | Python／Agent Skill／工作区 |
| [OpenUI](https://github.com/thesysdev/openui) | 20,476 | +1,056 | TypeScript／生成式 UI 标准 |

## 精选项目

### 1. [Niko1221/Strata](https://github.com/Niko1221/Strata)

- **确认信息：** 当前 54,829 stars、6,327 forks，C++、MIT；日榜 +1,170。项目定位为覆盖 Intel、AMD、NVIDIA、Apple 的一键本地大模型推理。
- **用途／适合人群：** 需跨 CPU/GPU/Apple Silicon 部署本地模型的个人、实验室与小团队。
- **走红原因（推断）／提醒：** 把硬件分化折叠到一个部署面契合本地优先需求；仍要压测量化、驱动、内存上限、权重许可与网络暴露。

### 2. [andrewyng/openworker](https://github.com/andrewyng/openworker)

- **确认信息：** 当前 21,608 stars、3,182 forks，Python、MIT；日榜 +427；API 简介为空，不能据名称扩写能力。
- **用途／适合人群：** 研究开放 Agent worker／任务编排实现的开发者。
- **走红原因（推断）／提醒：** “worker”抽象贴近可持续执行的真实任务；上线前须检查执行入口、工具权限、重试／取消语义与许可证。

### 3. [jundot/omlx](https://github.com/jundot/omlx)

- **确认信息：** 当前 24,995 stars、2,526 forks，Python、Apache-2.0；日榜 +306。自述为带 continuous batching 与 SSD cache、由 macOS 菜单栏管理的 Apple Silicon LLM server。
- **用途／适合人群：** Apple Silicon 上需要本地多请求推理服务的开发者。
- **走红原因（推断）／提醒：** 将吞吐优化和桌面管理合并降低了本地服务门槛；应测并发尾延迟、SSD 缓存数据残留、模型许可和监听地址。

### 4. [jesdga95/basalt](https://github.com/jesdga95/basalt)

- **确认信息：** 当前 3,975 stars、756 forks，C++、MIT；日榜 +304，且为归档新入榜项目。自述为针对 NVIDIA Blackwell 优化的本地推理引擎。
- **用途／适合人群：** 拥有 Blackwell 硬件并希望评估专用本地推理栈的工程团队。
- **走红原因（推断）／提醒：** 新硬件周期会推动专用推理优化；先固定模型、量化、驱动与功耗口径，再比较性能，避免只看峰值 token/s。

### 5. [Infisical/infisical](https://github.com/Infisical/infisical)

- **确认信息：** 当前 33,031 stars、2,890 forks，TypeScript、`NOASSERTION`；日榜 +702。项目自述用于保护 secrets、证书、访问与 AI Agents。
- **用途／适合人群：** 需要集中管理应用／Agent 凭据与访问政策的自托管团队。
- **走红原因（推断）／提醒：** Agent 接入外部系统放大凭据治理需求；必须核实版本对应许可证、密钥轮换、审计、最小权限和故障时的撤销能力。

### 6. [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp)

- **确认信息：** 当前 61,735 stars、5,182 forks，TypeScript、Apache-2.0；日榜 +405；项目描述为 coding agents 的 Chrome DevTools。
- **用途／适合人群：** 要让编码 Agent 观测、调试浏览器行为的前端团队。
- **走红原因（推断）／提醒：** 浏览器可观测性是网页 Agent 的关键缺口；生产会话、Cookie、表单写入、远程调试端口和不可信页面提示都应隔离。

### 7. [RinDig/icm-architect](https://github.com/RinDig/icm-architect)

- **确认信息：** 当前 7,662 stars、686 forks，Python、MIT；日榜 +2,723。自述将流程／想法／问题组织为 ICM workspace，并把目录结构作为 Agent 架构。
- **用途／适合人群：** 希望将复杂工作转化为可审阅、可版本化目录与上下文的 Agent 用户。
- **走红原因（推断）／提醒：** 显式工作区提供了可见记忆和协作边界；模板来源、文件写入、shell 调用和目录逃逸需逐项审计。

### 8. [thesysdev/openui](https://github.com/thesysdev/openui)

- **确认信息：** 当前 20,476 stars、1,579 forks，TypeScript、MIT；日榜 +1,056；项目自述为生成式 UI 的开放标准。
- **用途／适合人群：** 构建由模型驱动、仍需可控渲染与组件契约的产品团队。
- **走红原因（推断）／提醒：** 将生成结果落为 UI 协议而非裸文本，便于接入真实产品；仍须限制组件、参数校验、数据呈现、可访问性与前端注入面。

## 技术趋势与社区偏好

- **本地推理从“能跑”转向硬件／缓存／服务化。** `Strata`、`omlx`、`basalt` 分别针对异构硬件、Apple SSD 缓存和 Blackwell 优化；比较应同时报告尾延迟、资源隔离、权重许可和数据残留。
- **Agent 运行面正在连接工作区、浏览器与秘密。** `icm-architect`、DevTools MCP 与 Infisical 的组合意味着目录、页面状态、凭据都能影响行动；资源类型不同，权限、审计、确认与回滚就不能使用泛化规则。
- **生成式交付开始需要稳定协议。** OpenUI 表明社区偏好可组合工件而非仅 prompt；组件白名单、结构化验证与变更评测应和模型能力一起交付。

## 证据链接

- [2026-12-07 Trending 归档](https://githubtrending.today/archive/2026-12-07/)：排名、归档 stars、fork 与日榜增星依据。
- [GitHub Repository API](https://api.github.com/repos/Niko1221/Strata)：当前元数据依据；其余项目使用相应 `/repos/{owner}/{repo}` 端点。

## 分类趋势、历史归档与内容标准

- [跨期分类总结](CATEGORY_SUMMARY.md)：按自动驾驶、机器人／具身智能、SLAM/3D/长期自治、GitHub Agent/Skills/基础设施/生产力维护。
- [历史报告目录](reports/)：按 `reports/YYYY-MM-DD/` 归档每期两份独立报告。
- 内容标准：arXiv 只写入可核验的版本、日期、方法和作者报告实验；GitHub 将 Trending 增星、API 当前快照和编辑推断明确分开。来源不可达时记录异常和待补检范围，不以旧稿冒充当天新稿。
