# GitHub 开源趋势晨报｜2026-11-30

## 时间与证据口径

检索于北京时间 2026-11-30 06:00。官方 GitHub Trending 页面请求超时，故本期**不声称**“stars today/this week”。项目由 GitHub Search（2026-11-23--29 创建）发现，并以 Repository API 复核当前 stars、forks、语言、许可证、创建和更新时间；“增量依据”仅表示创建至查询的累计增长下界。走红原因均为编辑推断，非 GitHub 归因。

| 项目 | 当前 stars | 增量依据 | 语言／类别 |
| --- | ---: | --- | --- |
| [llm.asm](https://github.com/alesha-pro/llm.asm) | 3,659 | 11-25 创建至查询累计 | Python/Assembly／极简本地 AI |
| [opengame](https://github.com/nexu-io/opengame) | 3,497 | 11-25 创建至查询累计 | TypeScript／Agent 游戏制作 |
| [100x-engineer-skill](https://github.com/DeadInternetStudios/100x-engineer-skill) | 2,280 | 11-23 创建至查询累计；较 11-29 报告 +557 | JavaScript／工程 Skill |
| [open-robotics-plugin](https://github.com/eust-w/open-robotics-plugin) | 154 | 11-25 创建至查询累计 | Python／机器人 Skill 包 |
| [inspect-robots](https://github.com/robodeltas/inspect-robots) | 78 | 11-26 创建至查询累计 | Python／Physical-AI 评测 |
| [agentdream](https://github.com/mvplab-ai/agentdream) | 24 | 11-24 创建至查询累计 | Python／Agent 记忆维护 |

## 精选项目

### 1. [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm)

- **确认信息：** API：3,659 stars、560 forks，主语言 Python、MIT；11-25 创建、11-29 更新。自述包含 Qwen3-0.6B 推理（12KB）、可启动 OS（22KB）和纯 x86-64 NASM Mini-GPT 训练器（32KB），无 C/libc 依赖。
- **用途／适合人群：** 研究极小运行时、教学或受限环境推理路径的底层开发者。
- **走红原因（推断）与提醒：** “可运行模型的最小实现”有强演示和学习传播性；大小/性能宣传须自行复现，汇编示例不等于生产推理栈，且应审查权重许可、数值精度与硬件兼容性。

### 2. [nexu-io/opengame](https://github.com/nexu-io/opengame)

- **确认信息：** 3,497 stars、538 forks，TypeScript、Apache-2.0；11-25 创建、11-29 更新。项目自述为面向 coding agent 的游戏制作平台，含 100+ 可 remix 游戏及多平台发布目标。
- **用途／适合人群：** 希望用 Agent 快速搭建、改编并发布 3D/轻量游戏原型的创作者或小团队。
- **走红原因（推断）与提醒：** 将 Agent、模板和发布渠道打包，缩短从 prompt 到可试玩作品的距离；“viral games”是项目自述，须核对素材/模板版权、平台审核、发布凭据和不受信任代码执行边界。

### 3. [DeadInternetStudios/100x-engineer-skill](https://github.com/DeadInternetStudios/100x-engineer-skill)

- **确认信息：** 2,280 stars、293 forks，JavaScript、MIT；11-23 创建、11-29 更新。自述把 prompt 转为带形式化验证的生产代码；较昨日 API 快照 **+557** stars（该差值是两次查询间变化，不等同官方日榜）。
- **用途／适合人群：** 已有规格、测试与审查流程，想把 Agent 产出约束为可检查工程步骤的团队。
- **走红原因（推断）与提醒：** “可验证交付”契合对不可控生成代码的反弹；Skill 的形式化声明不等于全系统证明，应确认验证属性、可信计算基、依赖与生成代码审计范围。

### 4. [eust-w/open-robotics-plugin](https://github.com/eust-w/open-robotics-plugin)

- **确认信息：** 154 stars、1 fork，Python、Apache-2.0；11-25 创建、11-29 更新。自述提供 MuJoCo、感知、规划、sim2real 与 bring-up 的机器人 Agent Skills，并说明改编自 `google-deepmind/robotics-antigravity-plugin`。
- **用途／适合人群：** 在 Codex/Claude Code 等环境中需要快速组织机器人仿真、感知和部署任务的研究/工程用户。
- **走红原因（推断）与提醒：** 将具身工程知识包装为可调用步骤，降低工具入口成本；改编来源、实际维护者、硬件命令、ROS/设备网络权限及原项目许可证兼容性须逐项核验。

### 5. [robodeltas/inspect-robots](https://github.com/robodeltas/inspect-robots)

- **确认信息：** 78 stars、0 forks，Python、MIT；11-26 创建、11-28 更新。自述是开源 Physical AI evals，可让 LLM/VLA 面向机器人臂、人形机器人及实机/仿真 benchmark 运行。
- **用途／适合人群：** 比较不同模型、具身与基准的机器人团队，以及希望将报告从单一成功率扩至可重复评测的开发者。
- **走红原因（推断）与提醒：** 评测层恰好补上 VLA 快速接入但难横评的缺口；仓库仍很新，必须检查支持的环境/硬件、安全停止语义、指标定义和真实执行成本。

### 6. [mvplab-ai/agentdream](https://github.com/mvplab-ai/agentdream)

- **确认信息：** 24 stars、4 forks，Python、MIT；11-24 创建、11-29 更新。自述为本地优先的“sleep-time”记忆整理：合并重复记录、依据 transcript 修复过期/错误笔记并提取洞见。
- **用途／适合人群：** 拥有长会话/多任务 Agent，希望离线维护记忆质量而非无限累积上下文的开发者。
- **走红原因（推断）与提醒：** 把记忆衰减和纠错做成后台任务，符合长程 Agent 的实际痛点；星量仍小，且自动改写历史可能丢失证据，需采用不可变原始记录、版本差异、ACL 与人工回滚。

## 技术趋势与社区偏好

- **极简可运行与高层工作流同时受欢迎。** llm.asm 把底层依赖压到极限，opengame/Skills 则将复杂能力打包成短路径；两端都需要可复现构建和明确权限面。
- **Agent 进入“约束—评测—记忆维护”阶段。** 100x-engineer-skill、inspect-robots 与 agentdream 分别面向生成约束、物理执行评测和长期状态清理，热度并不等于安全或质量已被验证。
- **具身 Skills 的便利性放大操作风险。** 开放机器人插件让仿真/bring-up 更易触发，也更要求设备隔离、命令 allowlist、急停和许可证/来源审计。

## 证据链接

- [GitHub Search API](https://docs.github.com/rest/search/search#search-repositories) 与 [Repository API](https://docs.github.com/rest/repos/repos#get-a-repository)：用于发现并复核 metadata；本期未宣称官方 Trending 日增。
