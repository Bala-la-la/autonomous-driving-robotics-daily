# 自动驾驶、机器人与开源趋势日报

## 最新一期｜2026-12-13

- [arXiv 独立报告](reports/2026-12-13/arxiv.md)
- [GitHub Trending 独立报告](reports/2026-12-13/github-trending.md)
- [分类趋势总结](CATEGORY_SUMMARY.md)

以下直接展示本期两份报告正文；独立链接保留作归档入口。

# arXiv 自动驾驶、机器人与具身智能晨报｜2026-12-13

## 日期与证据口径

检索截至北京时间 2026-12-13。arXiv 最新可索引完整批次仍为 **2026-12-10 UTC**；以下均为该日 v1 的回溯精选，**不是 12-13 当天投稿**。标题、作者、分类、日期、摘要和文中数字均由 [arXiv Atom API](https://export.arxiv.org/api/query)逐篇核验；Atom 未给出机构，故不猜测机构归属。

## 自动驾驶／移动自治

### [DriveVerse: Agentic Driving World Modeling for Generation, Simulation and Evaluation](https://arxiv.org/abs/2612.17071)

- **作者／时间：** Tianyi Yang、Chenjin Wang、Zexuan Wen、Tiangang Luo、Tianle Chen、Zihan Zhou、Jun Gao、Wenzheng Chen；机构未披露；cs.RO，v1：2026-12-10。
- **问题、创新与机制：** 可控驾驶视频通常把交通参与者布局和轨迹作为外部输入，难以自行产生并交互高风险事件。DriveVerse 在共享 harness 中结合 VLM 子 agent、交通执行层和多视角视频生成器；内环负责事件组合、在线 actor 控制、状态更新与渲染，外环以参考轨迹可解性评估和经验记忆修正场景。
- **实验、价值与局限／跟进：** 作者构建 90 个 Waymo-grounded 复合冲突场景、各有成功参考 rollout；720 次闭环中，8 种驾驶策略配置的成功率仅 20--50%。其价值是把“生成得像”推进到可解且可交互的压力测试；但参考策略本身、交通层与视频感知的域差、场景覆盖和真实道路的安全外推仍须独立审计。

### [FACT: Curating Learned Dynamics for MPPI When Most Logs Are Wrong](https://arxiv.org/abs/2612.17272)

- **作者／时间：** Apurba Bose、Soovadeep Bakshi、Jiachen Li、Dongmei Chen；机构未披露；cs.RO，v1：2026-12-10。
- **问题、创新与机制：** 若错误运行日志在某个工况中占多数，MPPI 学到的动力学会“自信地不安全”。FACT 以部署机器人一段可信短轨迹（通常是失败）为归因锚，用各日志梯度与锚的对齐度删除相反样本、再训练，无需人为设定删除数量；监管接管亦可充当锚。
- **实验、价值与局限／跟进：** 在基于真实 NeuroBEM 日志的四旋翼仿真中，67% 下降数据有故障时，一次 crash dive 将坠机率 99% 降至 3.1%；冰面汽车例子中充当工况筛选器。它为连续收集的移动机器人日志提供“失败反向清洗”接口；闭环测试全在仿真，真实电池故障上仅清洗无效，且需要验证锚错误、少数故障、传感延迟和数据删除治理。

### [Warp Your View, Rethink Your Action: Geometry-Predictive VLA for Fine-Grained UAV Navigation](https://arxiv.org/abs/2612.17206)

- **作者／时间：** Le Liu、Yuhang Yang、Xuan Gao、Zefan Tian、Yiheng Zhang、Yuteng Ye、Xueqiang Lv、Di Xu、Shizhou Zhang；机构未披露；cs.RO，v1：2026-12-10。
- **问题、创新与机制：** 语言引导无人机要把指令连接到三维运动及视觉后果，普通 VLA/WAM 往往将几何隐含化。WarpGeo-VLA 先用当前深度和 VLA 动作提案把 RGB warp 成候选未来视图，共享几何主干联合当前深度、未来深度与指令条件动作 token，再输出修正后的 action chunk。
- **实验、价值与局限／跟进：** 在 UAV-Flow-Sim，整体/平均 SR 为 83.88%/82.34%，较 WorldVLN 高 5.86/8.96 点；IndoorUAV-VLA 的 SR/NDTW 为 61.13%/21.28%，增益 19.37/7.80 点。价值在于让动作前显式预测几何；仍需报告深度偏差和大视角 warp 失败如何传给控制器、端侧时延、风扰及真实避障安全。

## 机器人／具身智能

### [PyRUA-Coder 1.0: Towards a Real-Time Open-World Robot-Use Agent](https://arxiv.org/abs/2612.17172)

- **作者／时间：** Ruiyang Si、Guodong Lv、Jiayu Huang、Haoqing Wang 等 20 位作者；机构未披露；cs.RO，v1：2026-12-10。
- **问题、创新与机制：** 显式文字链式推理会挤占机器人实时控制预算。PyRUA-Coder 让可执行代码同时承载空间、时序和组合逻辑，再以逐行语义标注保留代码未表达的上下文（Residual Contextual Reasoning）；统一端执行器控制与高层函数调用，并以仿真蒸馏和 RL 训练 27B 开放模型。
- **实验、价值与局限／跟进：** 五个仿真基准上，作者称相同规模 reasoning agent 的 token 消耗高 18--45 倍；约 1 秒/轮推理。RCR 在两个未见基准各提升 6.6/12.1 点，RoboTwin 2.0 未见机器人/物理引擎上成功率 57.1%、为最强评测 VLA/WAM 的 3.8 倍。代码动作利于检查和复用，但需审计函数权限、生成代码的 sandbox、1 秒控制空窗、仿真到实机与失败恢复。

### [Real-Time VLAs with World Model Foresight](https://arxiv.org/abs/2612.17132)

- **作者／时间：** Kangye Ji、Lei Bai、Huanan Liu、Ye Li、Hanyun Cui、Liuyang Song、Chenglei Wu、Hongbo Zhang、Yuan Meng、Zhi Wang；机构未披露；cs.RO，v1：2026-12-10。
- **问题、创新与机制：** 异步 action chunk 虽能覆盖 VLA 推理，但下一段仍基于已过期图像。WM4VLA 用 world model 先预测动作真正开始时的观测，再做 VLA 规划；horizon-conditioned 模型直接预报指定时域而非逐帧生成，并针对端到端时间表加速。
- **实验、价值与局限／跟进：** 单张 RTX 4090 上系统延迟由 4.18 s 降至 31.3 ms，并在 Kinetix、Meta-World 和动态传送带抓取中优于异步 VLA 基线（有无再训练均然）。其核心是把“慢模型期间世界在变”纳入接口；必须测预测错位、接触突变、时间同步、p95 而非均值延迟和 world-model 失准时的保守回退。

### [DoS-VLA: Distilling Optimized Safety Policies into Vision-Language-Action Models](https://arxiv.org/abs/2612.17024)

- **作者／时间：** Diyuan Hou、Yifan Tang、Zhicheng Li、MingMing Yu、Yuxin Lin、Jiabin Lou、Jie Luo、Zhaoxin Fan、Wenjun Wu；机构未披露；cs.RO，v1：2026-12-10。
- **问题、创新与机制：** 普通运行时安全过滤只最小化偏离标称动作，遇阻时不保证任务继续推进。DoS-VLA 先以阶段几何目标注入 CBF-QP，RL 自适应调节安全/进度引导强度；再用事件感知 flow matching 将成功、无碰轨迹蒸馏到不需特权几何和在线优化的 VLA。
- **实验、价值与局限／跟进：** SafeLIBERO 32 个 task-level 配置上，教师安全成功率 64.25%；学生以事件采样达 66.94% SSR（均匀采样 64.50%）、任务成功率 81.00%。它避免让安全层只会刹停；但 CBF 几何正确性、碰撞/进度的代价选择、未见物体与真机接触力、蒸馏后校验缺失仍是部署缺口。

## 交叉方向（SLAM／3D／长期自治）

### [WarpVox: Observation-Guided Deformable Voxel Maps for Efficient TSDF Correction after Loop Closure](https://arxiv.org/abs/2612.16897)

- **作者／时间：** Jixian Tang、Boyang Sun、Marc Pollefeys、Daniel Barath；机构未披露；cs.RO，v1：2026-12-10。
- **问题、创新与机制：** 回环会追溯改写位姿，已融合 TSDF 因此与轨迹不一致；完整重积分会随会话长度反复变慢。WarpVox 将当前曲面投影至关键帧重建对应，以校正位姿把样本化成 surface targets，通过一次形变传播并在变形曲面周围重建 TSDF，再继续融合与回环。
- **实验、价值与局限／跟进：** 在 Kimera-Multi/KITTI 的 51 次回环，平均 F@25 距完整重积分不超过 0.32 点，RGB-D 更新平均快 48 倍；较 Kimera-PGMO 在 F@25/F@50、Chamfer 更准且耗时不足一半。长期建图价值在于用可更新状态替换重放历史；仍需测试大尺度多回环、动态物体、体素权重/符号失真、内存上界及失败形变的版本回滚。

## 趋势总结

- 这批工作把“如何在运行时改正错误”落到不同状态层：FACT 清洗训练日志、DriveVerse 重写对手交通、WM4VLA 预测执行时观测、WarpVox 修正已融合地图；长期自治应为每层提供来源、置信度、隔离和回滚。
- 具身 VLA 的效率路线从缩短模型推理扩展为**可计算的时间接口**：代码动作压缩推理，世界模型填补异步空窗，CBF 教师将安全与进度蒸馏。闭环安全仍不能由模拟均值或单次端到端延迟替代。
- 生成/蒸馏组件带来新风险：未来视觉、合成安全动作和被清洗的数据都可系统性偏置策略；应固定保存锚轨迹、预测版本、约束参数与删除决策以便复现和撤销。

## 来源与异常

- [arXiv Atom API 查询](https://export.arxiv.org/api/query?search_query=cat%3Acs.RO%26sortBy%3DsubmittedDate%26sortOrder%3Ddescending%26max_results%3D50)。
- 最新可索引条目日期为 2026-12-10 UTC，故本期按要求明确回溯且未重复 12-12 已选论文。

# GitHub 开源趋势晨报｜2026-12-13

## 时间与证据口径

检索截至北京时间 2026-12-13。入榜与日增来自本次 [GitHub Trending 日榜](https://github.com/trending?since=daily)页面快照；当前 stars、语言、许可证和描述来自随后 [GitHub REST API](https://api.github.com/) 快照。两者采样时点不同，不能用当前累计值倒推日增；“走红原因”均为编辑推断，和确认信息分开。已排除成人内容、攻击性渗透测试及营销/疑似灌星候选。

| 项目 | 当前 stars（API） | Trending 日增 | 语言／类别 |
| --- | ---: | ---: | --- |
| [context-mode](https://github.com/mksglu/context-mode) | 37,829 | +1,273 | JavaScript／Agent 上下文基础设施 |
| [gpui](https://github.com/zed-industries/gpui) | 5,942 | +648 | Rust／GPU UI 框架 |
| [LangBot](https://github.com/langbot-app/LangBot) | 23,854 | +926 | Python／多渠道 Agent 平台 |
| [security-audit-skill](https://github.com/cloudflare/security-audit-skill) | 86,228 | +1,418 | JavaScript／安全审计 Skill |
| [worldmonitor](https://github.com/koala73/worldmonitor) | 93,464 | +608 | TypeScript／实时信息与 MCP |
| [OpenBot](https://github.com/CopilotKit/OpenBot) | 15,491 | +223 | TypeScript／自托管 AI bot |
| [hermes-agent](https://github.com/NousResearch/hermes-agent) | 271,082 | +336 | Python／个人 Agent |
| [router](https://github.com/weave-os/router) | 6,261 | +293 | Go／模型路由基础设施 |

## 精选项目

### [mksglu/context-mode](https://github.com/mksglu/context-mode)

- **确认信息：** 37,829 stars、日榜 +1,273，JavaScript，许可证 `NOASSERTION`；项目称以 sandbox 和 SQLite FTS5 将工具输出移出 coding-agent 上下文，宣称 99% 更少 context bytes、零遥测。
- **用途／推断／适合人群：** 面向工具日志庞大的编码 Agent。**推断：** 这轮增长显示上下文预算已是独立基础设施；适合愿意维护本地检索索引的开发者。须验证召回遗漏、索引 ACL、沙箱根目录、删除一致性、网络行为和许可证。

### [zed-industries/gpui](https://github.com/zed-industries/gpui)

- **确认信息：** 5,942 stars、+648，Rust，许可证 `NOASSERTION`；为混合 immediate/retained mode 的 GPU 加速开源 UI 框架。
- **用途／推断／适合人群：** 适合交付原生高性能桌面客户端的 Rust 团队。**推断：** Agent 产品热度也在拉动低延迟、可编辑的本地工件层；应测跨 GPU/平台、可访问性、输入安全、崩溃恢复与许可证来源。

### [langbot-app/LangBot](https://github.com/langbot-app/LangBot)

- **确认信息：** 23,854 stars、+926，Python、Apache-2.0；提供 workflow、agent、知识库与插件编排，可接 Discord、Slack、LINE、Telegram、企业微信等聊天入口和多模型。
- **用途／推断／适合人群：** 适合要把内部 Agent 接到多消息渠道的运营/平台团队。**推断：** 连接器降低了分发门槛；采用前须审计 OAuth/bot token、群聊数据隔离、知识库 ACL、工具写权限与各渠道合规条款。

### [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill)

- **确认信息：** 86,228 stars、+1,418，JavaScript、MIT；自述为多阶段 coding-agent 安全审计 Skill，输出可独立复核、机器可读的 findings。
- **用途／推断／适合人群：** 适合将 agent 辅助审计接入工程流程的安全团队。**推断：** 结构化、可复核结论比泛化“找漏洞”更可运营；应隔离运行并人工确认 exploitability，防止不可信代码/提示词驱动工具，不可替代人工评审。

### [koala73/worldmonitor](https://github.com/koala73/worldmonitor)

- **确认信息：** 93,464 stars、+608，TypeScript、AGPL-3.0；提供实时全球情报 dashboard、REST API 和 MCP server，涵盖地缘、冲突、航运瓶颈、市场和国家风险。
- **用途／推断／适合人群：** 适合需要把外部时事态势接入研究/运营工作台的团队。**推断：** MCP 化实时数据是 Agent 能做持续判断的关键入口；需先评估来源可追溯性、更新时间、提示注入隔离、敏感决策的人审与 AGPL 网络分发义务。

### [CopilotKit/OpenBot](https://github.com/CopilotKit/OpenBot)

- **确认信息：** 15,491 stars、+223，TypeScript、MIT；定位为闭源 AI bot 的开放、可自托管替代，支持任意 agent、模型和工具。
- **用途／推断／适合人群：** 适合希望保留自定义和部署控制的产品团队。**推断：** 可替换的 bot 壳层正在成为模型/工具选择的控制点；上线前应核验会话隔离、工具 allowlist、密钥存储、审计日志和升级兼容性。

### [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)

- **确认信息：** 271,082 stars、+336，Python，许可证 `NOASSERTION`；官方描述为 “The agent that grows with you”。
- **用途／推断／适合人群：** 面向想试验可持续演化个人 Agent 的开发者。**推断：** 高关注反映用户需要长期任务状态，而不只是单轮聊天；应先定义记忆写入证据、删除/导出、工具权限、成本上限、可中断性与许可证边界。

### [weave-os/router](https://github.com/weave-os/router)

- **确认信息：** 6,261 stars、+293，Go、Apache-2.0；自述为 agentic system 模型路由器，按 prompt 选模型，并宣称端点改造后 <50 ms、成本降低 40--70%。
- **用途／推断／适合人群：** 适用于多模型、成本敏感的 Agent 平台团队。**推断：** 模型选择外置为基础设施仍在升温；独立压测路由误判、质量下界、降级路径、提示/响应留存与跨供应商合规后再采纳。

## 技术趋势与社区偏好

- 日榜把 Agent 的完整运行链推到一起：`context-mode` 和 `hermes-agent` 管上下文/长期状态，`router` 管模型选择，`security-audit-skill` 管可验证执行，`OpenBot`/LangBot 管真实对话入口。
- `worldmonitor` 表明 MCP 数据服务正在把实时外部状态接入 Agent；这提升时效性，也扩大数据来源、提示注入和高风险决策的治理面。
- `gpui` 则提醒交付仍受本地客户端与交互性能约束。社区偏好的是可组合、可自托管的系统，但 `NOASSERTION` 与 AGPL 项目的许可、ACL、删除和审计不可后置。

## 证据链接

- [GitHub Trending（日榜）](https://github.com/trending?since=daily)：本次入榜及 “stars today” 快照；官方无历史增量 API。
- [GitHub REST API](https://api.github.com/)：本次当前 stars、语言、许可证和项目描述快照；不应与日榜增量相减推导区间增长。

## 历史归档与内容标准

- [reports/](reports/) 保存逐日独立报告；[CATEGORY_SUMMARY.md](CATEGORY_SUMMARY.md) 保存跨期判断。
- arXiv 报告标注论文实际提交/更新时间、证据来源和回溯日期，不将旧稿冒充当日新稿；GitHub 报告区分 Trending 增量、API 当前累计值与编辑推断。
- 每篇论文说明问题、创新、机制、实验、价值和局限；每个仓库说明用途、依据、适用对象和采用风险。
