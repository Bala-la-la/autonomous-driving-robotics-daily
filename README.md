# 自动驾驶、机器人与开源趋势日报

## 最新一期｜2026-12-09

- [arXiv 独立报告](reports/2026-12-09/arxiv.md)
- [GitHub Trending 独立报告](reports/2026-12-09/github-trending.md)
- [分类趋势总结](CATEGORY_SUMMARY.md)

以下直接展示本期两份报告正文。

# arXiv 自动驾驶、机器人与具身智能晨报｜2026-12-09

## 日期与证据口径

检索截至北京时间 2026-12-09；最新可索引批次为 **2026-12-08 UTC**，自动驾驶部分补入未报道的 **12-07 UTC** 论文。arXiv API 本轮 30 秒超时；逐篇以可访问 arXiv 链接、BibTeX（编号、作者、分类）和摘要核验。机构未披露即不推断，实验数字仅引摘要明确内容。

## 自动驾驶／移动自治

### [NaviDrive: Navigation Reasoning with Intent-Specific Experts for End-to-End Autonomous Driving](https://arxiv.org/abs/2612.07032)

- **作者／时间：** Jungho Kim、Jiyong Oh、Seunghoon Yu 等；机构未披露；cs.RO，2026-12-07。
- **问题、创新与机制：** `IntentGuide` 由标准定义路线与传感输入预测导航元动作，随后由意图专属专家规划轨迹，分离提前选道等路线推理与控制。
- **实验／价值／局限：** 摘要未给数字；应复核闭环碰撞、到达率、时延。意图使失败可诊断，但路线质量、意图误判和专家切换抖动是新失效面。

### [Formal Verification of Neural ODE for Safety Evaluation in Autonomous Vehicles](https://arxiv.org/abs/2612.06821)

- **作者／时间：** Abdelrahman Sayed Sayed；机构未披露；cs.RO，2026-12-07。
- **问题、创新与机制：** 用数学工具验证 Neural ODE 对一个扰动输入集合的行为，而非只测试单一图像。
- **实验／价值／局限：** 摘要无覆盖范围、运行时间或闭环数字。扰动集、传感模型、ODE 近似与预算约束证明，仍须和真实 ODD、接管／碰撞指标并列。

## 机器人／具身智能

### [RoboEden: Learning Reusable Robot Skills from Scene Observations through Self-Tasked Practice](https://arxiv.org/abs/2612.08837)

- **作者／时间：** Wenjing Tang、Jintian Cai、Yuan Liu、Jingwen Shang、Cewu Lu、Panpan Cai；机构未披露；cs.RO，2026-12-08。
- **问题、创新与机制：** 面对未知家庭任务中反复 VLM 推理昂贵、真机练习不安全，先由场景视频重建可交互数字场景、想象长程任务，再自任务化练习取得可复用技能。
- **实验／价值／局限：** 摘要未给量化结果；须核验重建误差、迁移成功率、成本和安全事件。视频覆盖和模拟—现实一致性决定能否安全复用。

### [Social Harness: Continual Self-Improvement for Robot Social Intelligence](https://arxiv.org/abs/2612.08766)

- **作者／时间：** Dong Won Lee、Hae Won Park、Chaitanya Ahuja、Yoon Kim、Paul Pu Liang、Jon Ferguson、Louis-Philippe Morency、Cynthia Breazeal；机构未披露；cs.RO，2026-12-08。
- **问题、创新与机制：** 将真实社交交互作为监督，持续改进机器人 harness，代替开发者手工发现、诊断、修补部署故障。
- **实验／价值／局限：** 摘要片段未给成功率或用户研究规模；需有用户同意、隐私、错误反馈隔离、审批与可回滚日志。

### [How Far Is an IK Solution from the Closest Reachable Pose? Certified Optimality Gaps in Inverse Kinematics](https://arxiv.org/abs/2612.08832)

- **作者／时间：** Haizhou Ge、Mengshuo Wang、Lei Han、Lu Shi、Guyue Zhou、Ruqi Huang；机构未披露；cs.RO，2026-12-08。
- **问题、创新与机制：** 用区间分支定界、只依赖前向运动学的下界和可独立检查的搜索树，分离目标不可达距离与求解器额外残差。
- **实验／价值／局限：** 摘要给出 0.1 mm 界、单核认证 202 个不可达案例中的 188 个；不覆盖标定、碰撞、柔顺接触或动态执行误差。

## 交叉方向（多智能体导航／SLAM 与空间状态）

### [SwarmEQA: Multi-UAV Embodied Question Answering](https://arxiv.org/abs/2612.08833)

- **作者／时间：** Maojia Wu、Bairong Zhang、Hangzheng Yu、Qingle Wu 等；机构未披露；cs.CV，2026-12-08。
- **问题、创新与机制：** 为超越单智能体、室内、被动多视角 EQA，以 `SurveyCorps` 和共享任务实例比较多无人机主动取证的答案质量与 mission makespan。
- **实验／价值／局限：** 47 个 AirSim 场景、2,192 个人工标注任务、13,152 个 episode、1–6 架机；尚未覆盖真实通信延迟、感知失配、法规和空域安全。

### [LIVIO: A High-Precision Lidar-Visual-Inertial Odometry via Filtering and Optimization](https://arxiv.org/abs/2612.08831)

- **作者／时间：** Bo Dong、Xu Chang；机构未披露；cs.RO，2026-12-08。
- **问题、创新与机制：** LiDAR-IMU iterated error-state Kalman filter 与中点积分负责状态／协方差传播，visual-inertial 非线性优化负责约束精化。
- **实验／价值／局限：** 摘要未给 ATE/RPE、频率或数据集数字；仍应审查时钟同步、外参漂移、动态物体与回环。

## 趋势总结

- 导航意图、数字场景、IK 证书和共享协同任务都在将隐变量变成可验收接口。
- 持续改进从模型能力转向部署治理：同意、失败隔离、审批与回滚决定经验能否安全复用。
- 空间自治要同时评估定位精度、信息价值、mission makespan、尾延迟与通信／时钟误差。

## 来源与异常

- [Embodied AI Radar 2026-12-08 feed](https://hu-zlatan.github.io/embodied-ai-radar/feed/2026-12-08.html)；[自动驾驶论文索引](https://hu-zlatan.github.io/embodied-ai-radar/robots/vehicle.html)。
- [arXiv API](https://export.arxiv.org/api/query) 本轮超时，故未作为证据。

# GitHub 开源趋势晨报｜2026-12-09

## 时间与证据口径

检索截至北京时间 2026-12-09。入榜／增星来自 **12-08 UTC** 的 [GitHub Trending 镜像](https://githubtrending.today/)与 [TopGit](https://topgit.dev/trending/daily)，属第三方快照；当前 stars、fork、语言、许可证和简介用 GitHub API 复核。累计 star 不能跨时间点相减为 24 小时增量；走红原因均为推断。

| 项目 | 当前 stars | Trending／第三方增量 | 语言／类别 |
| --- | ---: | ---: | --- |
| [OpenCLI](https://github.com/jackwener/OpenCLI) | 32,724 | +576／日榜 | JavaScript／浏览器 Agent CLI |
| [chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) | 62,197 | +432／日榜 | TypeScript／浏览器调试 MCP |
| [anthropics/skills](https://github.com/anthropics/skills) | 205,884 | +712／日榜 | Python／Agent Skills |
| [sculta](https://github.com/wrong-nebula/sculta) | 13,867 | 约 +2,500／日榜 | Rust／Agent 3D 工具 |
| [FreeHand](https://github.com/microsoft/FreeHand) | 8,052 | 新入榜；未核实增量 | Python／Agent harness |
| [Strata](https://github.com/Niko1221/Strata) | 57,675 | 约 +1,900／日榜 | C++／本地推理 |
| [magnitude](https://github.com/magnitudedev/magnitude) | 12,957 | 约 +1,200／日榜 | Rust／分层本地推理 |

## 精选项目

### [OpenCLI](https://github.com/jackwener/OpenCLI)

- **确认信息：** 32,724 stars、3,294 forks，JavaScript、Apache-2.0，+576；通过 170+ 站点适配器和浏览器原语，让 Agent 操作已登录 Chrome／网站。
- **用途／推断／提醒：** 适合把网页工作流接入 Claude Code、Cursor、MCP；登录态网页变 CLI 是热度原因，但 cookie、支付／发帖、页面注入与适配器供应链必须有确认与审计。

### [chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp)

- **确认信息：** 62,197 stars、5,247 forks，TypeScript、Apache-2.0，+432；为 coding agents 提供 Chrome DevTools。
- **用途／推断／提醒：** 适合前端运行时与网络调试；浏览器可观测性补足 Agent 执行闭环，但生产 profile、调试端口、敏感响应与不可信页面应隔离。

### [anthropics/skills](https://github.com/anthropics/skills)

- **确认信息：** 205,884 stars、24,120 forks，Python、`NOASSERTION`，+712；公开 Agent Skills 集合。
- **用途／推断／提醒：** 用于沉淀可复用流程与工具约束；能力资产化受欢迎，但应审查脚本、网络／文件权限、版本固定，`NOASSERTION` 不能视作已授权许可。

### [sculta](https://github.com/wrong-nebula/sculta)

- **确认信息：** 13,867 stars、1,138 forks，Rust、GPL-3.0，日榜约 +2,500；1.2 MB 纯 Rust B-rep 3D 引擎，含 CLI、MCP。
- **用途／推断／提醒：** 适合让 Agent 处理参数化几何／CAD；轻量 headless Blender 替代有吸引力，但需核验尺寸、容差、导出与人工制造审批，并评估 GPL 分发影响。

### [FreeHand](https://github.com/microsoft/FreeHand)

- **确认信息：** 8,052 stars、553 forks，Python、MIT；新入榜，未取得可靠日增星。极简 harness 保留 bash 工具、短提示、Agent 上下文管理及成本／时间计量。
- **用途／推断／提醒：** 适合研究低脚手架 frontier Agent；少编排不等于安全，shell allowlist、目录、密钥、预算和可中断性不可省略。

### [Strata](https://github.com/Niko1221/Strata)

- **确认信息：** 57,675 stars、6,679 forks，C++、MIT，日榜约 +1,900；声明覆盖 Intel、AMD、NVIDIA、Apple 的本地模型推理。
- **用途／推断／提醒：** 面向跨硬件本地部署；固定模型、量化、驱动、内存／SSD、p95 延迟、监听地址和权重许可，不能只比 token/s。

### [magnitude](https://github.com/magnitudedev/magnitude)

- **确认信息：** 12,957 stars、1,090 forks，Rust、Apache-2.0，日榜约 +1,200；把模型分布到 GPU、RAM、SSD，支持主流消费硬件。
- **用途／推断／提醒：** 适合显存紧张的本地大模型；应测换页／SSD 抖动、尾延迟、缓存残留、恢复与存储寿命。

## 技术趋势与社区偏好

- Agent 行动面从代码扩展到已登录网页和几何工件，确认、最小权限、日志与回滚须按资源类型实施。
- Skills 的能力资产化与 FreeHand 的极简 harness 并行；评价应包括权限、成本、可复现和人工接管。
- 本地推理进入内存层级竞争：异构硬件与 GPU/RAM/SSD 分层之外，尾延迟、数据留存和能耗决定生产可用性。

## 证据链接

- [GitHub Trending 日榜镜像](https://githubtrending.today/)／[TopGit 日榜](https://topgit.dev/trending/daily)：入榜与第三方增星依据。
- [GitHub Repository API：OpenCLI](https://api.github.com/repos/jackwener/OpenCLI)：当前元数据入口；其他项目使用对应 `/repos/{owner}/{repo}`。

## 分类趋势、历史归档与内容标准

- [跨期分类总结](CATEGORY_SUMMARY.md)：自动驾驶、机器人／具身智能、SLAM/3D/长期自治、GitHub Agent/Skills/基础设施/生产力。
- [历史报告目录](reports/)：按 `reports/YYYY-MM-DD/` 归档两份独立报告。
- 内容标准：arXiv 只写可核验版本、日期、机制和作者报告数字；GitHub 明确分离 Trending 增星、API 快照和编辑推断。来源不可达时记录异常与待补检范围，绝不以旧稿冒充当天新稿。
