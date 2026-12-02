# GitHub 开源趋势晨报｜2026-12-03

## 时间与证据口径

检索截至北京时间 2026-12-03 06:00。下列“日增”来自 GitHub Trending **Today** 页面，非 REST API 字段；当前 stars、forks、语言、许可证和描述由 GitHub Repository API 复核。Trending 页面和 API 的抓取时点不同，不能把两者相减当作精确增量。走红原因均为编辑推断，不代表安全或生产采用背书。

| 项目 | 当前 stars | Trending 当日星增 | 语言／类别 |
| --- | ---: | ---: | --- |
| [Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) | 33,057 | +1,593 | Python／安全 Skills |
| [superpowers](https://github.com/obra/superpowers) | 331,362 | +975 | Shell／Agent 工程方法 |
| [CLI-Anything](https://github.com/HKUDS/CLI-Anything) | 69,918 | +578 | Python／Agent-native CLI |
| [Firecrawl](https://github.com/firecrawl/firecrawl) | 215,320 | +842 | TypeScript／网页知识基础设施 |
| [diagram-design](https://github.com/cathrynlavery/diagram-design) | 77,831 | +807 | HTML／可编辑图表 Skill |
| [last30days-skill](https://github.com/mvanhorn/last30days-skill) | 79,515 | +691 | Python／跨源研究 Skill |
| [stitch-skills](https://github.com/google-labs-code/stitch-skills) | 15,663 | +399 | TypeScript／设计 Agent Skills |
| [opensre](https://github.com/Tracer-Cloud/opensre) | 17,569 | +303 | Python／CI/CD 可靠性 Agent |

## 精选项目

### 1. [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter)

- **确认信息：** 33,057 stars、3,303 forks，Python、MIT；Trending Today **+1,593**。仓库自述为 bug hunting/red-team 的 Claude Code Skill 包，含 85 Skills、16 slash commands 与漏洞报告模式。
- **用途／适合人群：** 需要把安全审查流程系统化的应用安全和平台团队。
- **走红原因（推断）与提醒：** 将公开漏洞知识封装为可调度步骤；使用前须隔离目标范围、网络/凭据、扫描速率和输出留存，且不可将 Skill 结果替代人工授权测试。

### 2. [obra/superpowers](https://github.com/obra/superpowers)

- **确认信息：** 331,362 stars、29,652 forks，Shell、MIT；Trending Today **+975**；定位为 Agentic Skills 框架与软件开发方法。
- **用途／适合人群：** 希望把规格、计划、TDD、复核接入 coding agent 的个人/团队。
- **走红原因（推断）与提醒：** 工程仪式被做成可安装路径，降低重复协作成本；应审核执行命令、模板来源、规则绕过、版本固定与审批边界。

### 3. [HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything)

- **确认信息：** 69,918 stars、6,558 forks，Python、Apache-2.0；Trending Today **+578**。项目目标是让软件具备 Agent 可操作 CLI。
- **用途／适合人群：** 要把 GUI/专业软件流程转为脚本和 Agent 工具合同的开发者。
- **走红原因（推断）与提醒：** 抓住 Agent 难进入真实软件操作面的瓶颈；必须用参数 allowlist、路径限制、子进程/网络控制及 destructive action 确认来约束生成接口。

### 4. [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl)

- **确认信息：** 215,320 stars、11,480 forks，TypeScript、AGPL-3.0；Trending Today **+842**。自述为将 web 与资料库接入 Agent 的知识基础设施。
- **用途／适合人群：** 搜索、抓取、RAG 与研究型 Agent 团队。
- **走红原因（推断）与提醒：** 生产 Agent 更缺可靠外部输入而非单次模型调用；应处理 robots/条款、版权、提示注入、抓取凭据、留存和 AGPL 义务。

### 5. [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design)

- **确认信息：** 77,831 stars、5,423 forks，HTML、MIT；Trending Today **+807**。提供面向多种 coding agent 的 54 类 self-contained HTML/SVG 图表设计。
- **用途／适合人群：** 希望由 Agent 产出可编辑技术图、流程图和设计交付物的团队。
- **走红原因（推断）与提醒：** “能编辑的成品”比纯文字建议更容易融入工作流；仍需审查品牌资产、SVG/HTML 内嵌脚本、可访问性及来源版权。

### 6. [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill)

- **确认信息：** 79,515 stars、7,252 forks，Python、MIT；Trending Today **+691**。自述从 Reddit、X、YouTube、HN、Polymarket 与 web 调研并综合摘要。
- **用途／适合人群：** 需要多源时效研究和可回查线索的分析人员。
- **走红原因（推断）与提醒：** 迎合“把检索变成可复用工作流”的需求；输出应保留原始来源、时间窗和冲突证据，并防范网页提示注入、平台条款与事实拼接。

### 7. [google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills)

- **确认信息：** 15,663 stars、1,854 forks，TypeScript、Apache-2.0；Trending Today **+399**。这是为 Stitch MCP 设计、遵循 Agent Skills 开放标准的 Skills 库。
- **用途／适合人群：** 使用设计/界面 MCP 并希望跨 coding agent 复用能力的开发者。
- **走红原因（推断）与提醒：** 标准化 Skill 分发降低跨工具迁移成本；仍要按 Skill 逐项审计远程调用、文件写入、遥测、模型/素材许可与供应链版本。

### 8. [Tracer-Cloud/opensre](https://github.com/Tracer-Cloud/opensre)

- **确认信息：** 17,569 stars、2,392 forks，Python、Apache-2.0；Trending Today **+303**。自述为开源 CI/CD 可靠性 Agent。
- **用途／适合人群：** 需要把构建/部署故障诊断接入可审计自动化的 SRE 与开发效能团队。
- **走红原因（推断）与提醒：** 将 agent 从编码扩展到 CI/CD 反馈环；接入前应最小化 token/密钥、限制写操作、隔离不可信日志提示、设置变更审批及回滚。

## 技术趋势与社区偏好

- **Skills 从提示集合升级为受治理的执行与交付单元。** superpowers、BugHunter、stitch-skills 和 diagram-design 覆盖工程流程、安全、设计工件；安装便利不替代权限、版本、许可证与证据审计。
- **Agent 的瓶颈继续外移到输入与操作面。** Firecrawl、last30days-skill 解决外部信息，CLI-Anything 和 opensre 进入软件/CI 执行；因此网页注入、凭据、写权限、外部副作用和回滚是共同验收项。
- **热度偏好“立即接入工作流”的组件。** 今日高增项目大多给出直接可调用的接口或模板；star 增长只说明关注度，不说明成熟度、维护质量或适用性。

## 证据链接

- [GitHub Trending Today](https://github.com/trending)：本期日增依据。
- [GitHub Repository API 文档](https://docs.github.com/rest/repos/repos#get-a-repository)：当前 metadata 复核依据。
