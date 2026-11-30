# GitHub 开源趋势晨报｜2026-12-01

## 时间与证据口径

检索于北京时间 2026-12-01 06:00。官方 GitHub Trending 页面本轮请求超时，因此本期**不声称**“stars today/this week”。候选由 GitHub Search（2026-11-25--30 创建）发现，并以 Repository API 复核当前 stars、forks、语言、许可证、创建和更新时间；下表“增量依据”仅是创建至查询时的累计增长下界。与 11-30 报告同名项目的 `+` 值是两次 API 快照差，不等同官方日榜。走红原因是编辑推断；排除了明显复制/疑似灌星、营销或安全用途不适合本期范围的仓库。

| 项目 | 当前 stars | 增量依据 | 语言／类别 |
| --- | ---: | --- | --- |
| [llm.asm](https://github.com/alesha-pro/llm.asm) | 4,162 | 较 11-30 快照 +503 | Assembly／极简本地 AI |
| [opengame](https://github.com/nexu-io/opengame) | 4,091 | 较 11-30 快照 +594 | TypeScript／Agent 游戏制作 |
| [Captae](https://github.com/sol1560/Captae) | 1,515 | 11-26 创建至查询累计 | Rust／本地媒体＋MCP |
| [inkworks-skill](https://github.com/Moh4696/inkworks-skill) | 690 | 11-25 创建至查询累计 | JavaScript／设计 Skill |
| [unprompted](https://github.com/mocasus/unprompted) | 464 | 11-29 创建至查询累计 | JavaScript／网页设计质量 Skill |
| [agent-desktop-fleet](https://github.com/CodeGeek04/agent-desktop-fleet) | 227 | 11-27 创建至查询累计 | Go／Agent 沙箱基础设施 |
| [ratchet](https://github.com/itsthecsguy/ratchet) | 213 | 11-28 创建至查询累计 | Rust／Skill 规则检查 |
| [open-robotics-plugin](https://github.com/eust-w/open-robotics-plugin) | 179 | 较 11-30 快照 +25 | Python／机器人 Skill 包 |

## 精选项目

### 1. [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm)

- **确认信息：** API：4,162 stars、636 forks，主语言 Assembly、MIT；11-25 创建、11-30 更新。自述提供 12KB Qwen3-0.6B inference、22KB 可启动 OS 与 32KB 纯 x86-64 NASM Mini-GPT trainer，无 C/libc 依赖；较昨日 API 快照 **+503**。
- **用途／适合人群：** 研究受限运行时、模型推理最小依赖或汇编级教学实现的开发者。
- **走红原因（推断）与提醒：** “模型能跑到多小”兼具技术演示和学习传播性；尺寸/性能主张须独立复现，示例不能直接替代生产服务，还应核查模型权重许可、数值精度与硬件适配。

### 2. [nexu-io/opengame](https://github.com/nexu-io/opengame)

- **确认信息：** 4,091 stars、627 forks，TypeScript、Apache-2.0；11-25 创建、11-30 更新。自述为面向 coding agent 的游戏制作平台，含 100+ 可 remix 游戏，目标覆盖 Unity/Unreal 与多个发布渠道；较昨日快照 **+594**。
- **用途／适合人群：** 要快速原型、改编并发布轻量/3D 游戏的创作者和小团队。
- **走红原因（推断）与提醒：** 将 Agent、模板与分发出口打包，缩短可试玩作品路径；“100K/viral”等为项目自述，须审查模板和素材许可、账号凭据、渠道规则及不受信任代码执行面。

### 3. [sol1560/Captae](https://github.com/sol1560/Captae)

- **确认信息：** 1,515 stars、200 forks，Rust、AGPL-3.0；11-26 创建、11-30 更新。自述为跨 macOS/Windows/Linux 的本地媒体下载与资料库，配浏览器扩展和给 AI assistant 的 MCP server。
- **用途／适合人群：** 希望在本地归档媒体、又要将检索/下载能力受控接入 Agent 的个人或工具开发者。
- **走红原因（推断）与提醒：** 本地优先媒体工作流与 MCP 接口组合直接贴近 Agent 生产力；下载来源的条款/版权、扩展权限、MCP 暴露范围、文件落盘位置与 AGPL 合规必须先明确。

### 4. [Moh4696/inkworks-skill](https://github.com/Moh4696/inkworks-skill)

- **确认信息：** 690 stars、81 forks，JavaScript、MIT；11-25 创建、11-30 更新。自述为让 Agent 绘制“工程图纸风”交互式 3D how-it-works 页面的一项 Skill。
- **用途／适合人群：** 需要把产品机制、流程或空间结构做成可交互解释网页的设计/前端团队。
- **走红原因（推断）与提醒：** 可直接产出视觉可验收工件，且风格定位明确；应评估生成 SVG/WebGL 的性能、无障碍、移动端降级、字体/图标来源和设计系统一致性。

### 5. [mocasus/unprompted](https://github.com/mocasus/unprompted)

- **确认信息：** 464 stars、3 forks，JavaScript、MIT；11-29 创建、11-30 更新。自述为供 AI coding agent 使用的网页“anti-slop”设计规则、reference tokens 与自动 UI linter。
- **用途／适合人群：** 想在 Agent 生成页面时固定视觉基线、减少千篇一律 UI 的前端团队。
- **走红原因（推断）与提醒：** 将审美要求转成 tokens/检查器，适合纳入 CI 或 Agent harness；“好设计”仍有主观与场景性，需检查 lint 规则可配置性、误报，以及品牌/无障碍约束是否能优先。

### 6. [CodeGeek04/agent-desktop-fleet](https://github.com/CodeGeek04/agent-desktop-fleet)

- **确认信息：** 227 stars、22 forks，Go、Apache-2.0；11-27 创建、11-30 更新。自述用 microVM、MCP tools 和 live console 在自有计算机上运行多台轻量、沙箱化 Linux desktop 供 Agent 使用。
- **用途／适合人群：** 需要并行浏览器/桌面任务、并重视隔离与可视化运维的 Agent 平台工程师。
- **走红原因（推断）与提醒：** 把多 Agent 的 GUI 执行面与隔离打包为本地基础设施；microVM 配置不自动保证安全，仍应审计网络 egress、挂载、剪贴板、凭据、资源上限和销毁/取证策略。

### 7. [itsthecsguy/ratchet](https://github.com/itsthecsguy/ratchet)

- **确认信息：** 213 stars、7 forks，Rust、MIT；11-28 创建、11-30 更新。项目将 `CLAUDE.md`、`AGENTS.md`、`SKILL.md` 中的 guardrail 转为跨 coding-agent harness 的确定性规则检查。
- **用途／适合人群：** 希望将 Agent 指令中的可机器判定约束前移到提交/CI 阶段的工程团队。
- **走红原因（推断）与提醒：** 对“仅靠 prompt 约束不稳定”的痛点给出 lint 式接口；规则覆盖不是安全证明，需评估解析边界、规则逃逸、版本化例外与对实际工具调用的强制程度。

### 8. [eust-w/open-robotics-plugin](https://github.com/eust-w/open-robotics-plugin)

- **确认信息：** 179 stars、0 forks，Python、Apache-2.0；11-25 创建、11-30 更新。自述提供 MuJoCo、感知、规划、sim2real 与 bring-up 的机器人 Agent Skills，并说明改编自 `google-deepmind/robotics-antigravity-plugin`；较昨日快照 **+25**。
- **用途／适合人群：** 想在 Codex/Claude Code 等环境串联机器人仿真、感知与部署步骤的研究/工程用户。
- **走红原因（推断）与提醒：** 将跨学科机器人常用流程包装为可调用资产，降低入口成本；来源、维护、许可证兼容和任何 ROS/设备命令的最小权限、急停与干跑机制必须逐项验证。

## 技术趋势与社区偏好

- **Skill 正从提示模板演化为可检查的交付层。** inkworks-skill、unprompted、ratchet 与 robotics plugin 分别覆盖视觉产物、设计规则、确定性 guardrail 和物理工作流；社区偏好可嵌入日常开发的能力包，而不只是 prompt 集合。
- **Agent 执行面同时下沉到本地资源与上升到可发布工件。** agent-desktop-fleet 提供隔离桌面，Captae 暴露本地媒体 MCP，opengame 直达可玩作品；每一层都需显式的文件、网络、账号与版权边界。
- **最小可运行实现仍有强号召力。** llm.asm 的持续增长说明开发者仍重视可理解的底层路径；但教育/演示价值不能外推为生产稳定性或安全性。

## 证据链接

- [GitHub Search API](https://docs.github.com/rest/search/search#search-repositories) 与 [Repository API](https://docs.github.com/rest/repos/repos#get-a-repository)：用于发现并复核 metadata；本期未宣称官方 Trending 日增。
