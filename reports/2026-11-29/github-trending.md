# GitHub 开源趋势晨报｜2026-11-29

## 时间与证据口径

检索于北京时间 2026-11-29 06:00。官方 Trending 页面未作为本期数值来源；项目由 GitHub Search（2026-11-22--28 创建）发现，并以 Repository API 复核当前 stars、forks、语言、许可证、创建/更新时间和描述。下表“增量依据”仅是**创建至查询的累计增长下界**，不是 24 小时星增；走红原因均为编辑推断。

| 项目 | 当前 stars | 增量依据 | 语言／类别 |
| --- | ---: | --- | --- |
| [100x-engineer-skill](https://github.com/DeadInternetStudios/100x-engineer-skill) | 1,723 | 11-23 创建至查询累计 | JavaScript／工程 Skill |
| [safe-anything](https://github.com/erkamyaman/safe-anything) | 852 | 11-22 创建至查询累计 | Rust／安全扫描 |
| [Captae](https://github.com/sol1560/Captae) | 590 | 11-26 创建至查询累计 | Rust／本地媒体/MCP |
| [inkworks-skill](https://github.com/Moh4696/inkworks-skill) | 570 | 11-25 创建至查询累计 | JavaScript／创作 Skill |
| [clipy](https://github.com/clipy-recorder/clipy) | 570 | 11-22 创建至查询累计 | Rust／AI 屏幕记录 |
| [v2](https://github.com/agentnativeinc/v2) | 337 | 11-23 创建至查询累计 | Go／视频版本控制 |

## 精选项目

### 1. [DeadInternetStudios/100x-engineer-skill](https://github.com/DeadInternetStudios/100x-engineer-skill)

- **确认信息：** API：1,723 stars、243 forks，JavaScript、MIT，11-23 创建、11-28 更新；自述将 prompt 变成带形式化验证的生产级代码。
- **用途／适合人群：** 把编码 Agent 的设计、实现、验证流程包装为 Skill；适合已有测试/规格、希望把审查前移的团队。
- **走红原因（推断）与提醒：** “可验证产出”回应了对 vibe coding 不可控的焦虑；形式化声明不等于完整安全证明，应审计所覆盖性质、工具链、依赖与生成代码。

### 2. [erkamyaman/safe-anything](https://github.com/erkamyaman/safe-anything)

- **确认信息：** 852 stars、100 forks，Rust、MIT，11-22 创建；自述扫描 XSS、SQL 注入、泄漏 secrets、依赖 CVE 与 AI-agent 配置。
- **用途／适合人群：** 在 CI 或本地为 Web、依赖和 Agent 配置做快速安全筛查；适合需要先做基线清单的小型工程团队。
- **走红原因（推断）与提醒：** Agent 外部工具权限扩大，使“一次扫描多层风险”更易传播；不能替代 SAST、渗透测试或人工威胁建模，勿上传生产 secrets。

### 3. [sol1560/Captae](https://github.com/sol1560/Captae)

- **确认信息：** 590 stars、71 forks，Rust、AGPL-3.0，11-26 创建；本地跨平台媒体下载/库管理，含浏览器扩展与供 AI assistant 使用的 MCP server。
- **用途／适合人群：** 管理个人媒体库并向本地 agent 暴露受控检索/下载接口。
- **走红原因（推断）与提醒：** 本地优先媒体工作流和 MCP 接口同时满足创作者与 Agent 使用；须核对内容授权、服务条款、AGPL 义务及 MCP 的文件/网络权限。

### 4. [Moh4696/inkworks-skill](https://github.com/Moh4696/inkworks-skill)

- **确认信息：** 570 stars、55 forks，JavaScript、MIT，11-25 创建；用于生成工程图纸风格、可交互的 3D “how it works” 页面。
- **用途／适合人群：** 将产品/工程原理转为网页互动讲解；适合教育、开发者文档和产品原型。
- **走红原因（推断）与提醒：** 能立刻产出可分享的视觉工件；应检验移动端性能、可访问性、3D 资源版权及生成代码的依赖安全。

### 5. [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)

- **确认信息：** 570 stars、2,670 forks，Rust、Apache-2.0，11-22 创建；自述为可让 AI agent 消费录屏和语音说明的屏幕录制器。
- **用途／适合人群：** 将 bug 复现、演示或流程说明转为可由人和 agent 检索的多模态记录。
- **走红原因（推断）与提醒：** 屏幕上下文是 Agent 理解真实操作的缺口；录屏可能含凭据、客户信息和通知，需默认脱敏、访问控制与保留期限。

### 6. [agentnativeinc/v2](https://github.com/agentnativeinc/v2)

- **确认信息：** 337 stars、27 forks，Go、MIT，11-23 创建；自述为由 coding agent 制作的视频项目提供版本控制。
- **用途／适合人群：** 给 prompt、素材、timeline 与产出视频建立可回查版本关系；适合多轮 AI 视频制作。
- **走红原因（推断）与提醒：** Agent 创作从单文件转向需要回滚/比较的项目资产；仍需验证大文件存储成本、素材版权、可重复 render 和团队权限模型。

## 技术趋势与社区偏好

- **从生成到可验证交付。** 100x-engineer-skill 与 safe-anything 将约束/扫描前移，但声称的验证范围必须独立审计。
- **Agent 正消费真实工作证据。** clipy、Captae 和 v2 分别把屏幕、媒体和视频版本开放给 agent，隐私、授权与可撤销访问成为默认设计项。
- **Skill 偏好可见工件。** inkworks-skill 显示能直接生成互动展示的窄技能仍具传播力，热度不能替代维护质量或生产可用性。

## 证据链接

- [GitHub Search API](https://docs.github.com/rest/search/search#search-repositories) 与 [Repository API](https://docs.github.com/rest/repos/repos#get-a-repository)：用于发现并复核 metadata；本期未宣称官方 Trending 日增。
