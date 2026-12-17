# GitHub 开源趋势晨报｜2026-12-18

## 时间与证据口径

检索截至北京时间 2026-12-18。入榜和 `stars today` 来自 [jastfan/github-trending 的 2026-12-17 UTC 归档](https://github.com/jastfan/github-trending/blob/main/archives/2026-12/2026-12-17.md)，是**第三方约 24 小时快照，不是 GitHub 官方历史 API**；当前 stars、语言、许可证和描述来自本轮 [GitHub REST API](https://api.github.com/) 逐仓库快照。两类数据的时点不同，绝不以当前累计 star 倒推日增；“走红原因”为编辑推断。

| 项目 | 当前 stars（API） | 归档日增 | 语言／类别 |
| --- | ---: | ---: | --- |
| [openai/plugins](https://github.com/openai/plugins) | 11,148 | +1,238 | JavaScript／插件目录 |
| [mattpocock/skills](https://github.com/mattpocock/skills) | 350,759 | +1,341 | Shell／工程 Skills |
| [google-gemini/gemini-skills](https://github.com/google-gemini/gemini-skills) | 5,900 | +242 | Python／Gemini Skills |
| [obra/superpowers](https://github.com/obra/superpowers) | 339,742 | +576 | Shell／agent 方法与 Skills |
| [commaai/openpilot](https://github.com/commaai/openpilot) | 65,254 | +264 | Python／驾驶辅助软件栈 |
| [aquasecurity/trivy](https://github.com/aquasecurity/trivy) | 40,786 | +366 | Go／供应链与云安全 |
| [Zaneris/passenger](https://github.com/Zaneris/passenger) | 2,143 | +388 | C#／Agent-native IDE |
| [truefoundry/trueforge](https://github.com/truefoundry/trueforge) | 7,232 | +263 | TypeScript／agent runtime |

## 精选项目

### [openai/plugins](https://github.com/openai/plugins)

- **确认信息：** API 快照 11,148 stars、JavaScript、许可证 `NOASSERTION`；第三方归档的当日增量为 +1,238，描述为 OpenAI Plugins。
- **用途／推断／适合人群：** 面向研究或维护插件集成的开发者。**推断：** 连接器的分发需求仍在快速增长；使用前须逐插件核查维护状态、网络／数据访问、密钥范围和许可，组织名与 star 都不是安全背书。

### [mattpocock/skills](https://github.com/mattpocock/skills)

- **确认信息：** 350,759 stars、Shell、MIT；归档 +1,341。项目自述为来自 `.agents` 目录的“Skills for Real Engineers”。
- **用途／推断／适合人群：** 适合希望把工程步骤封装给 coding agent 的个人和团队。**推断：** 可复制工作流是本轮最强信号之一；应逐项审计脚本副作用、文件根、外部调用与版本锁定，在干净环境重放后再接入生产。

### [google-gemini/gemini-skills](https://github.com/google-gemini/gemini-skills)

- **确认信息：** 5,900 stars、Python、Apache-2.0；归档 +242；描述为 Gemini API、SDK 和模型／agent 交互的 Skills。
- **用途／推断／适合人群：** 适合基于 Gemini 生态封装任务模板的开发者。**推断：** 模型供应商也正将可安装能力包作为开发者接口；跨模型移植前须重新验证 API 行为、工具权限、数据驻留和版本兼容，不能默认 Skill 语义通用。

### [obra/superpowers](https://github.com/obra/superpowers)

- **确认信息：** 339,742 stars、Shell、MIT；归档 +576；描述为 agentic skills framework 与软件开发方法论。
- **用途／推断／适合人群：** 适合需要流程约束、测试和交付纪律的 coding-agent 团队。**推断：** 社区热度偏向将“如何做工程”资产化；但命令执行、依赖安装和改写范围要由 harness 逐项约束并保留人工审批／撤销。

### [commaai/openpilot](https://github.com/commaai/openpilot)

- **确认信息：** 65,254 stars、Python、MIT；归档 +264；项目称其为支持 300+ 车型驾驶辅助升级的 robotics operating system。
- **用途／推断／适合人群：** 对车端感知、控制和开源驾驶辅助感兴趣的研究／工程团队可作研究参考。**推断：** 完整可运行车端栈的传播力持续存在；这不是道路安全或合规背书，必须按支持车型、硬件版本、地区法规和人工监督要求独立评估。

### [aquasecurity/trivy](https://github.com/aquasecurity/trivy)

- **确认信息：** 40,786 stars、Go、Apache-2.0；归档 +366。可扫描容器、Kubernetes、代码仓、云环境中的漏洞、错误配置、秘密和 SBOM。
- **用途／推断／适合人群：** 适合平台／安全团队接入 CI/CD。**推断：** agent 扩张依赖与执行面后，传统供应链检查正在回到工作流前端；需固定漏洞库时点、保护扫描日志中的秘密，并让例外／修复审批独立于 agent 写权限。

### [Zaneris/passenger](https://github.com/Zaneris/passenger)

- **确认信息：** 2,143 stars、C#、MIT；归档 +388。该跨平台 .NET IDE 包含 step-back debugging、Hot Reload、CPU／内存 profiler、数据库和 XAML 工具，并为 AI coding agent 提供工具。
- **用途／推断／适合人群：** 适合 .NET 工程师试验让 agent 使用真实 IDE 语义、调试和性能观测。**推断：** agent-native IDE 的吸引力来自更接近真实工程状态；风险也扩大到工作区、调试器、进程与数据库，应隔离目标、审计工具调用并限制凭据。

### [truefoundry/trueforge](https://github.com/truefoundry/trueforge)

- **确认信息：** 7,232 stars、TypeScript、MIT；归档 +263；描述为将 LLM 转化为工作 agent 的开源 runtime layer。
- **用途／推断／适合人群：** 适合搭建或评估 agent harness 的平台团队。**推断：** 热度显示关注点从单次对话转到可运行的控制面；上线前应固定模型／工具版本、设置成本和取消上限、为网络／文件／进程配置最小权限，并保留可回放审计日志。

## 技术趋势与社区偏好

- 归档榜首由 `skills`、`plugins`、`superpowers` 和 `gemini-skills` 占据：社区正在把提示与经验压缩成可安装、可复用的能力包，同时也放大了供应链和跨 harness 行为差异。
- `passenger` 和 `trueforge` 表明能力包正下沉到 IDE 观测与运行时控制面；`trivy` 的增长则说明安全检查必须跟随该执行面前移。
- `openpilot` 继续提醒：完整、可运行的真实系统有很强传播性，但“可下载”不等于安全可部署。所有项目的共同准入项仍是许可证、可复现构建、最小权限、审计与人工回滚。

## 证据链接与异常

- [第三方 Trending 12-17 归档](https://github.com/jastfan/github-trending/blob/main/archives/2026-12/2026-12-17.md)：入榜和日增唯一依据；不是官方历史接口。
- [GitHub REST API](https://api.github.com/)：本轮当前 stars、语言、许可证和项目描述依据。
