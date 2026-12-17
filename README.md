# 自动驾驶、机器人与开源趋势日报

## 最新一期｜2026-12-18

- [arXiv 独立报告](reports/2026-12-18/arxiv.md)
- [GitHub Trending 独立报告](reports/2026-12-18/github-trending.md)
- [分类趋势总结](CATEGORY_SUMMARY.md)

以下直接展示本期两份报告正文；独立链接保留作归档入口。

# arXiv 自动驾驶、机器人与具身智能晨报｜2026-12-18

## 日期与证据口径

检索截至北京时间 2026-12-18。arXiv `cs.RO` 最新完整可索引批次为 **2026-12-16 UTC**；以下均为该日 v1，**不是 12-18 当天投稿**。标题、作者、时间、摘要与下列数字来自 [arXiv Atom API](https://export.arxiv.org/api/query?search_query=cat%3Acs.RO%26sortBy=submittedDate%26sortOrder=descending%26max_results=80) 的逐篇记录；未可靠取得机构信息，故不臆测单位。

## 自动驾驶／移动自治

### [Sampling-Based Motion Replanning for End-to-End Autonomous Driving](https://arxiv.org/abs/2612.26754)

- **作者／时间：** Yuhong Jiang、Junzhi Zhang、Shijie Zhao、Xinhan Li、Chengkun He、Ruihai Ma；cs.RO，v1：2026-12-16。
- **问题、创新与机制：** 端到端驾驶常在一次前向中回归／挑选轨迹，难以在执行前做连续控制细化。该方法不重训原规划器：以预测轨迹 warm start，在加速度和前轮转角上采样时间相关、对称扰动；用运动学自行车模型并行 rollout，以缓存场景特征的冻结神经评分器评价，保留每轮 MPPI 候选并与初始轨迹共同终选。
- **实验、关注价值、局限／跟进：** 在 NAVSIM-v1 全部 12,146 个 navtest 场景、12 个规划器上均有提升，DrivoR PDMS 从 94.65 到 95.27。它提供可插拔的连续动作后处理，但仍是离线 NAVSIM 与冻结 scorer；需报告实时预算、碰撞／违规分项、模型失配、候选是否钻 scorer 漏洞及真实车闭环结果。

## 机器人／具身智能

### [Cardea: Learning How Much Robot Policies Should Rely on Imagination](https://arxiv.org/abs/2612.27229)

- **作者／时间：** Xiuyu Yang、Haoyu Zhen、Yuncong Yang、Junyi Cao、Xueyang Yu、Chuang Gan；cs.RO，v1：2026-12-16。
- **问题、创新与机制：** world-action model 的未来想象有时帮助、有时误导；永远使用或从不使用都不是通解。Cardea 在冻结联合视频—动作模型上以轻量 gate 缩放动作 token 对 imagined future 的注意力，两个端点严格复现固定策略；只在端点训练动作，再以任务成功学习逐 action chunk 的 gate。
- **实验、关注价值、局限／跟进：** RoboTwin 2.0 七个难任务成功率 63.8%，高于最佳端点 59.7% 和三档固定 gate oracle 61.3%；真实机器人为 45%，高于 25.0%／30.0%。价值是将“何时信任想象”显式化；但 gate 的训练信号、错判代价、推理延迟与分布外视觉误差仍需逐状态剖析。

### [MOSAIC: Benchmarking Late-Bound Robotic Manipulation](https://arxiv.org/abs/2612.27226)

- **作者／时间：** Tingyi Yang、Yinghua Zhou、Hao Gu、Hao Dong、Maulik Bhatt、Thang Vu、Charles Ochoa、Rowan McAllister、Igor Vasiljevic、Vitor Guizilini、Junjie Ye、Yue Wang；cs.RO，v1：2026-12-16。
- **问题、创新与机制：** 机器人先经历环境、后收到任务时，完整历史既耗显存又会干扰；提前压缩又可能丢失日后才相关的细节。MOSAIC 为同一历史／起始状态配不同后发指令，并标出真正相关事件；ReWAM 保留细视觉片段、在推理时稀疏检索少量 task-relevant chunks，含 Native、Sup、Agent 三基线及受控干预以分离“没找到证据”和“不会用证据”。
- **实验、关注价值、局限／跟进：** 论文显示简单任务可吃全历史，时间、关系、轨迹任务更受益于选择性回忆，长历史下稀疏访问使延迟近似不随长度增长。它为 agent 记忆评测补上可归因标签；仍需检验检索漏召回、记忆污染／删除、真实长时任务的尾延迟和不同传感器历史。

### [You Only Denoise Once: L1 Fine-Tuning for One-Step Action Prediction in World Action Models](https://arxiv.org/abs/2612.27170)

- **作者／时间：** Haodong Li、Shaoteng Liu、Wei Huang、Tianyu Wang、Chongjian Ge、Shuai Yang、Chenzhi Liu、Zanyi Wang、Xi Chen、Xiaojuan Qi、Yukang Chen、Zhe Lin、Manmohan Chandraker；cs.RO，v1：2026-12-16。
- **问题、创新与机制：** 迭代动作去噪已成 WAM 推理瓶颈，直接改单步会明显掉成功率。L1FT 仅以示范 action chunk 的 L1 损失监督一步去噪，保留原模型架构、任务条件和非动作目标，不加 teacher distillation 或 critic；将 FastWAM、ImageWAM、FasterWAM 的多步策略转换为单次预测。
- **实验、关注价值、局限／跟进：** 在 LIBERO、RoboTwin 2.0 上达到或超过原多步策略；RoboTwin 上比原生单步分别高 22.2、57.4、24.6 个点，较原多步快 3.3–4.3 倍（不计 I/O 的硬件加速为 15.6–24.4 倍），并给出真实动态抓取。速度收益有吸引力，但应公开 I/O、p95、未见接触及不同 chunk 长度下的稳定性，避免只以平均吞吐掩盖闭环失误。

### [Act to See: Evolving Articulated Memory for Vision-Language Manipulation](https://arxiv.org/abs/2612.27082)

- **作者／时间：** Yifeng Liu、Yuzhen Chen、Bingyang Wang、Chengqi Li、Jingyi Lu、Han Li、Yuelei Li、Mazeyu Ji、KC Zhou、Mengyu Wang、Fangneng Zhan；cs.RO，v1：2026-12-16。
- **问题、创新与机制：** 物体外观不足以确定铰接运动，短探测的运动学证据又需长期保留。Act2See 将几何与关节参数写为显式 URDF，并与任务进度、交互结果分开存储；VLM planner 决定继续 probe、操作或停止，RGB-D 与 TCP 轨迹更新关节估计，配准深度更新部件几何，再用该结构指导直线／圆弧动作。
- **实验、关注价值、局限／跟进：** 固定真实机器人设置中，抽屉 5/5、门 4/5 达到定性视觉成功。它使具身记忆可检查、可更新；但样本小且成功判据偏定性，需在遮挡、结构变化、估计错写、URDF 版本回滚和安全探索成本上扩展验证。

## 交叉方向（SLAM／3D／长期自治）

### [Conformal Prediction for Reliable Visual Place Recognition](https://arxiv.org/abs/2612.26890)

- **作者／时间：** Amanuel S. Gebreyesus、Amr Alkhatib、Stephanie Lowry；cs.RO，v1：2026-12-16。
- **问题、创新与机制：** VPR 的 top-k 匹配常过度自信，错位会传入导航。论文将 conformal prediction 用于五种 VPR 方法，输出随不确定性变化大小的匹配集合，并以用户设定置信水平保证真匹配被集合覆盖；再与阈值化和传统最近邻比较覆盖率及集合特征。
- **实验、关注价值、局限／跟进：** 在五个基准上评测五种 VPR，作者报告不确定性集合优于单阈值／固定 top-k 的可靠性处理。它为“是否允许重定位驱动行动”提供统计 gate；保证依赖校准分布，仍须报告季节变化、动态遮挡、相关样本、计算延迟与集合过大时的拒绝／恢复策略。

### [LORE: Streaming 3D Reconstruction with Local Recurrent Memory](https://arxiv.org/abs/2612.26849)

- **作者／时间：** Haolong Li、Joerg Stueckler；cs.RO，v1：2026-12-16。
- **问题、创新与机制：** 流式几何模型若把无限历史压进固定状态，长轨迹容易漂移。LORE 用局部几何监督将 recurrent state 训练为 observer-centric working memory：随相机移动重锚近处几何，并逐步忘却离开视野的区域，而非加入专门内存管理器或复杂更新规则。
- **实验、关注价值、局限／跟进：** 作者报告其长时预测精度高于先前 recurrent 方法。它把有限状态明确为“局部工作记忆”而非全局真值；摘要未给出误差、内存、速度或重访指标，后续需与全局地图结合，测回环、动态环境、遗忘误触发和跨 session 恢复。

## 趋势总结

- 新一批的核心是**选择性使用内部状态**：Cardea 选择何时信任想象，MOSAIC 选择何段历史，LORE 选择何种局部几何留下，VPR 则选择何时不给单点定位答案。
- 速度和可执行性被推到同一验收面：L1FT 压缩动作去噪，MPPI 重规划补连续控制，二者都必须同时公开 p95、约束违规和错误回退，不能只报成功率／平均耗时。
- 显式、版本化的世界状态继续成为具身接口：Act2See 的 URDF 和记忆更新可审计，但也要求对错误写入、来源、版本和撤销建模。

## 来源与异常

- [arXiv Atom API](https://export.arxiv.org/api/query?search_query=cat%3Acs.RO%26sortBy=submittedDate%26sortOrder=descending%26max_results=80)：本期只选 2026-12-16 UTC 新 v1，未重用 12-15 报道条目。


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
