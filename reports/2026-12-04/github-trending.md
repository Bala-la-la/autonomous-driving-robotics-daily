# GitHub 开源趋势晨报｜2026-12-04

## 时间与证据口径

检索截至北京时间 2026-12-04 06:00。下列“日增”来自 [GitHub Trending Today](https://github.com/trending) 页面，非 REST API 字段；stars、forks、语言和简介为同页抓取时可见值。抓取时点不同，不将日增与当前 star 相减。走红原因均为编辑推断，不代表安全、维护质量或生产采用背书。

| 项目 | 当前 stars | Trending 当日星增 | 语言／类别 |
| --- | ---: | ---: | --- |
| [superpowers](https://github.com/obra/superpowers) | 332,077 | +906 | Shell／Agent 工程方法 |
| [CLI-Anything](https://github.com/HKUDS/CLI-Anything) | 70,383 | +588 | Python／Agent-native CLI |
| [Firecrawl](https://github.com/firecrawl/firecrawl) | 216,060 | +969 | TypeScript／网页知识基础设施 |
| [diagram-design](https://github.com/cathrynlavery/diagram-design) | 78,424 | +761 | HTML／可编辑图表 Skill |
| [last30days-skill](https://github.com/mvanhorn/last30days-skill) | 80,081 | +687 | Python／跨源研究 Skill |
| [stitch-skills](https://github.com/google-labs-code/stitch-skills) | 16,032 | +493 | TypeScript／设计 Agent Skills |
| [opensre](https://github.com/Tracer-Cloud/opensre) | 17,923 | +366 | Python／CI/CD 可靠性 Agent |
| [AFFiNE](https://github.com/toeverything/AFFiNE) | 82,031 | +448 | TypeScript／本地优先知识工作 |

## 精选项目

### 1. [obra/superpowers](https://github.com/obra/superpowers)

- **确认信息：** Trending Today 显示 332,077 stars、29,707 forks、Shell，日增 **+906**；项目定位为 Agentic Skills 框架及软件开发方法。
- **用途／适合人群：** 希望把规格、计划、测试和复核接入 coding agent 的个人或团队。
- **走红原因（推断）与提醒：** 将工程流程封装为可安装入口；仍须审查命令、副作用、规则来源、版本固定和审批边界。

### 2. [HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything)

- **确认信息：** 70,383 stars、6,604 forks、Python，Trending Today **+588**；自述为使软件 Agent-native 的 CLI 工具。
- **用途／适合人群：** 需将 GUI／专业软件能力暴露给脚本或 Agent 的开发者。
- **走红原因（推断）与提醒：** Agent 对真实软件操作面需求持续上升；需设置参数 allowlist、路径边界、子进程/网络隔离及破坏性操作确认。

### 3. [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl)

- **确认信息：** 216,060 stars、11,524 forks、TypeScript，Trending Today **+969**；仓库称其连接 Agent 与 web/资料库。
- **用途／适合人群：** 做检索、抓取、RAG 或研究型 Agent 的团队。
- **走红原因（推断）与提醒：** 外部输入质量已是 Agent 可靠性的主瓶颈；须处理 robots/条款、版权、提示注入、凭据和 AGPL 义务。

### 4. [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design)

- **确认信息：** 78,424 stars、5,452 forks、HTML，Trending Today **+761**；提供 54 类面向 coding agent 的 self-contained HTML/SVG 图表设计。
- **用途／适合人群：** 想让 Agent 交付可编辑技术图、流程图和设计资产的团队。
- **走红原因（推断）与提醒：** 可编辑交付物比纯文本建议更易接入工作流；应复核 SVG/HTML 脚本、可访问性、品牌资产和版权来源。

### 5. [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill)

- **确认信息：** 80,081 stars、7,373 forks、Python，Trending Today **+687**；项目自述为跨 Reddit、X、YouTube、HN、Polymarket 等来源的研究 Skill。
- **用途／适合人群：** 需多源时效调研并保留回查线索的分析人员。
- **走红原因（推断）与提醒：** 研究步骤可复用降低了信息搜集门槛；输出必须保留原始来源、时间窗、冲突证据，并防网页提示注入和事实拼接。

### 6. [google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills)

- **确认信息：** 16,032 stars、1,846 forks、TypeScript，Trending Today **+493**；为 Stitch MCP 提供遵循 Agent Skills 开放标准的 Skills 库。
- **用途／适合人群：** 使用设计／界面 MCP 并希望跨 coding agent 复用能力的开发者。
- **走红原因（推断）与提醒：** 标准化分发正在取代私有 prompt 配方；应逐项审核远程调用、文件写入、遥测和模型/素材许可。

### 7. [Tracer-Cloud/opensre](https://github.com/Tracer-Cloud/opensre)

- **确认信息：** 17,923 stars、2,415 forks、Python，Trending Today **+366**；自述为 CI/CD 可靠性开源 Agent。
- **用途／适合人群：** 希望将构建、部署故障诊断接入可审计自动化的 SRE/平台团队。
- **走红原因（推断）与提醒：** Agent 从编写代码延伸至反馈和恢复环；应最小化 token/密钥、隔离不可信日志、限制写操作，并设置审批和回滚。

### 8. [toeverything/AFFiNE](https://github.com/toeverything/AFFiNE)

- **确认信息：** 82,031 stars、6,151 forks、TypeScript，Trending Today **+448**；自述为隐私优先、可定制的知识库，覆盖计划、整理与创作。
- **用途／适合人群：** 需要开放格式、本地优先知识工作台的个人或团队。
- **走红原因（推断）与提醒：** AI 工具之外，用户也在寻找可掌控的长期知识底座；部署前应明确同步端、访问控制、导出备份、插件权限和数据驻留。

## 技术趋势与社区偏好

- **Skills 正成为软件交付的标准包装。** superpowers、stitch-skills、diagram-design 和 last30days-skill 覆盖工程、设计与研究，真正的分水岭是可审计的权限、版本和证据而非安装速度。
- **Agent 的输入与操作面并行扩张。** Firecrawl 解决外部信息，CLI-Anything 和 opensre 进入软件与 CI 执行，要求把网页注入、密钥、写权限和回滚作为默认验收项。
- **本地/开放知识底座仍受欢迎。** AFFiNE 的增长显示生产力需求并不只指向 Agent 本身，还指向用户可拥有、可迁移的内容状态。

## 证据链接

- [GitHub Trending Today](https://github.com/trending)：本期日增、可见 stars/forks、语言与简介依据。
- [GitHub Repository API 文档](https://docs.github.com/rest/repos/repos#get-a-repository)：后续应以 API 复核抓取时点的元数据。
