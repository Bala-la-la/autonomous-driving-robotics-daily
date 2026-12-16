# GitHub 开源趋势晨报｜2026-12-17

## 时间与证据口径

检索截至北京时间 2026-12-17。GitHub 官方 Trending 页本轮请求超时，故**不把无法获取的实时页面伪称为官方日榜**。入榜和 `stars today` 采用 [jastfan/github-trending 的 2026-12-16 UTC 归档](https://github.com/jastfan/github-trending/blob/main/archives/2026-12/2026-12-16.md)（第三方快照、覆盖过去约 24 小时）；当前 stars、语言、许可证和描述以 [GitHub REST API](https://api.github.com/) 于本轮逐仓库快照核验。两种时点不同，不能用当前累计 stars 倒推日增；“走红原因”为编辑推断。

| 项目 | 当前 stars（API） | 归档日增 | 语言／类别 |
| --- | ---: | ---: | --- |
| [openai/plugins](https://github.com/openai/plugins) | 10,000 | +621 | JavaScript／插件目录 |
| [mattpocock/skills](https://github.com/mattpocock/skills) | 349,498 | +1,313 | Shell／工程 Skills |
| [Zaneris/passenger](https://github.com/Zaneris/passenger) | 1,855 | +521 | C#／Agent-native IDE |
| [vllm-project/vllm-ascend](https://github.com/vllm-project/vllm-ascend) | 3,344 | +6 | Python／推理硬件插件 |
| [commaai/openpilot](https://github.com/commaai/openpilot) | 64,831 | +314 | Python／驾驶辅助软件栈 |
| [aquasecurity/trivy](https://github.com/aquasecurity/trivy) | 40,451 | +77 | Go／供应链与云安全 |
| [promptfoo/promptfoo](https://github.com/promptfoo/promptfoo) | 28,514 | +52 | TypeScript／Agent/RAG 评测安全 |
| [wshobson/agents](https://github.com/wshobson/agents) | 43,833 | +203 | Python／跨 harness 能力包 |

## 精选项目

### [openai/plugins](https://github.com/openai/plugins)

- **确认信息：** API 快照为 10,000 stars、JavaScript、许可证 `NOASSERTION`；第三方 12-16 归档记录当日 +621，官方描述为 OpenAI Plugins。
- **用途／推断／适合人群：** 适合研究和维护插件集成的开发者。**推断：** 短时高增反映可安装连接器仍是 agent 分发入口；应先明确仓库维护状态、每个插件的网络／数据权限、密钥范围和许可证，不能仅凭组织名或 star 采纳。

### [mattpocock/skills](https://github.com/mattpocock/skills)

- **确认信息：** 349,498 stars、Shell、MIT；归档日增 +1,313，项目称为来自 `.agents` 目录的工程 Skills。
- **用途／推断／适合人群：** 面向希望把工程习惯封装给 coding agent 的个人与团队。**推断：** 社区正奖励“可复制的工程步骤”而非只奖励 prompt；采用前应逐项审查脚本、副作用、文件根、外部调用和版本锁定，并用干净环境验证可复现性。

### [Zaneris/passenger](https://github.com/Zaneris/passenger)

- **确认信息：** 1,855 stars、C#、MIT；归档日增 +521。项目是基于 Avalonia 的跨平台 C#/.NET IDE，含 Roslyn 编辑器、调试器、Hot Reload、CPU/内存 profiler、XAML 工具和面向 coding agent 的 MCP server。
- **用途／推断／适合人群：** 适合 .NET 工程师试验将 agent 直接接入 IDE 语义、调试与性能工具。**推断：** MCP 的价值在于把真实工程观测交给 agent；风险也随之扩大，应隔离工作区、审计工具调用、限制调试器／进程访问和验证 MCP 身份边界。

### [vllm-project/vllm-ascend](https://github.com/vllm-project/vllm-ascend)

- **确认信息：** 3,344 stars、Python、Apache-2.0；归档日增 +6。官方描述为面向华为 Ascend 的社区维护 vLLM 硬件插件。
- **用途／推断／适合人群：** 适合在 Ascend 上部署 vLLM 的推理与平台团队。**推断：** 增量虽小但出现在总榜，说明模型 serving 的硬件适配仍是基础层需求；上线应基准 token 吞吐、显存／内存、算子覆盖、驱动矩阵、故障降级和模型许可，而非只验通样例。

### [commaai/openpilot](https://github.com/commaai/openpilot)

- **确认信息：** 64,831 stars、Python、MIT；归档日增 +314。项目自述为支持 300+ 车型驾驶辅助升级的 robotics operating system。
- **用途／推断／适合人群：** 对车端感知、控制与开源驾驶辅助工程感兴趣的团队可用于研究。**推断：** 自动驾驶相关项目持续入榜说明完整可运行栈的传播力强；这不是道路安全或合规背书，应严格依项目支持车型、硬件版本、地区法规和人工监督要求评估。

### [aquasecurity/trivy](https://github.com/aquasecurity/trivy)

- **确认信息：** 40,451 stars、Go、Apache-2.0；归档日增 +77。项目扫描容器、Kubernetes、代码仓、云环境中的漏洞、错误配置、秘密和 SBOM。
- **用途／推断／适合人群：** 适合把供应链和部署检查纳入 CI/CD 的平台／安全团队。**推断：** agent 扩大依赖与执行面后，传统扫描器重新成为关键护栏；应固定数据库更新时间、处理误报例外、保护扫描日志中的秘密，并把修复审批与 agent 写入权限分开。

### [promptfoo/promptfoo](https://github.com/promptfoo/promptfoo)

- **确认信息：** 28,514 stars、TypeScript、MIT；归档日增 +52。项目提供 prompt、agent、RAG 的评测、red-team／漏洞扫描与模型比较，支持 CLI 和 CI/CD。
- **用途／推断／适合人群：** 适合将 LLM 应用质量与安全测试自动化的产品和平台团队。**推断：** 社区偏好已从“接入 agent”推进到可持续评测；测试集本身应做版本化、脱敏和来源标注，且攻击测试必须获得授权、隔离凭据和外部目标。

### [wshobson/agents](https://github.com/wshobson/agents)

- **确认信息：** 43,833 stars、Python、MIT；归档日增 +203。项目将 plugins、agents、skills、commands 用 Markdown 编写，再以生成器、校验和 evals 适配多种 coding harness。
- **用途／推断／适合人群：** 适合维护多种 coding-agent 入口的开发者体验／平台团队。**推断：** 可移植能力包正在要求“写一次、多端验证”；仍须分别测试各 harness 的权限模型、提示注入边界、版本漂移和生成器供应链，不能将格式统一误当作行为等价。

## 技术趋势与社区偏好

- 本轮高增集中于把 agent 能力变成工程资产：`skills`／`agents` 提供可移植流程，`passenger` 提供真实 IDE 观测，`promptfoo` 把评测与安全放入 CI，`plugins` 承担连接器分发。
- 基础设施与安全没有退场：Ascend 推理适配、Trivy 的供应链扫描及 openpilot 的完整车端栈，说明社区仍需要可部署、可测量的运行底座，而非仅关注模型交互层。
- 对组织采纳而言，新增的统一准入问题是：能力包、MCP、插件与测试工具都可能扩展文件、网络、进程和密钥边界；每个项目应有可复现构建、许可证复核、最小权限和明确的人工审批／回滚路径。

## 证据链接与异常

- [第三方 Trending 12-16 归档](https://github.com/jastfan/github-trending/blob/main/archives/2026-12/2026-12-16.md)：入榜与增量唯一依据；并非 GitHub 官方历史 API。
- [GitHub REST API](https://api.github.com/)：本轮当前 stars、语言、许可证与描述依据。
- 官方 [GitHub Trending（日榜）](https://github.com/trending?since=daily)在本轮请求中 30 秒超时，故未引用其无法核验的 12-17 实时增量。
