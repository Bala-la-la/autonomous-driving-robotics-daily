# 自动驾驶、机器人与开源趋势日报

## 最新一期｜2026-12-28

- [arXiv 独立报告](reports/2026-12-28/arxiv.md)
- [GitHub Trending 独立报告](reports/2026-12-28/github-trending.md)
- [分类趋势总结](CATEGORY_SUMMARY.md)

以下直接展示本期两份报告正文。

# arXiv 自动驾驶、机器人与具身智能晨报｜2026-12-28

## 日期与证据口径

本期回溯 **2026-12-24 UTC 提交的 v1**，并非 12 月 28 日新投稿。论文为预印本；数字为作者报告。近期未找到满足去重和证据要求的新自动驾驶论文，本期不强行凑数。

## 自动驾驶

本期暂无符合上述条件的新选题；多智能体导航的通信效率问题可供驾驶协作研究参考，但其室内实验不能直接外推至道路。

## 机器人／具身智能

### [ProDigi: Towards Generalized Dexterous Manipulation with Agentic Policies](https://arxiv.org/abs/2612.41434)

- **作者／时间：** Sooyoung Kim、Nicolas Dickenmann、Sai Haneesh Allu、Daniel Wu、Jack Xu、Ankit Goyal；Proception AI；2026-12-24 UTC v1。
- **问题与机制：** 通用语言模型控制双臂灵巧手时需同时协调躯干和众多关节。ProDigi 在见到任务之前，用机器人模型、相机标定和运动检查工具自行编写并测试感知、规划和抓取代码；执行时根据图像和关节状态逐秒规划 57 个关节并观察反馈。
- **实验与价值：** 新建的 RoboLab-Dex 仿真 120 项任务中成功 110 项（91.7%），计分修正后 113 项；真机五类任务 15 次试验成功 12 次。预先构建可复用的执行工具使通用推理能接入复杂身体。
- **局限／跟进：** 仿真对比使用的原基准机器人构型不同，数字不能视为严格同体对比；真机样本少，需扩大任务和重复次数。

### [RUA-R1: Scaling Reinforcement Learning across Heterogeneous Simulators for Robot-Use Agents](https://arxiv.org/abs/2612.41437)

- **作者／时间：** Zhexuan Xu、Yuchen Yan、Zuojun Li 等；2026-12-24 UTC v1。
- **问题与机制：** 单一仿真器训练容易限制跨机器人泛化。系统通过统一 3D 感知、动作分块及坐标接口支持跨构型探索；异步基础设施处理不同任务时长，DAGPO 配合渐进课程及异步策略优化训练。
- **实验与价值：** 训练覆盖 7 个模拟器、5 个物理引擎、10 种构型和 13,890 个场景；作者报告四个操作基准平均成功率 80.0%，并在四种真实平台上零样本迁移。值得关注异构环境规模化与执行接口共同设计。
- **局限／跟进：** 真机任务覆盖仍有限，灵巧手和触觉未得到充分验证；大型模型时延和训练成本也影响部署。

### [EquiKey: Object-Centric SE(3)-Equivariant Keypose Guidance for One-Shot VLA Adaptation](https://arxiv.org/abs/2612.40587)

- **作者／时间：** Zhian Su、Wei Yu、Yicheng Ma、Xidan Zhang、Weijie Kong、Huixu Dong；2026-12-24 UTC v1。
- **问题与机制：** 一次示范难以让通用 VLA 可靠推断新物体的精确三维姿态。EquiKey 从单条示范学习以物体为中心、对三维刚体变换等变的稀疏关键姿态；这些目标按时间输入冻结的关键姿态条件 VLA，后者根据实时观测生成连续动作。
- **实验与价值：** RoboTwin 2.0 的 10 项新任务中 Easy／Hard 平均成功率 77.1%／76.9%；真实新任务一次示范成功率 73.3%，对照最强基线 18.3%。几何关键姿态为语义模型和精细控制提供可解释接口。
- **局限／跟进：** 数据域和物体姿态估计误差可能影响关键姿态；需测试遮挡、长任务及更多实体机器人。

## 交叉方向：导航、空间记忆与协作

### [Seasoned Place: Benchmarking Spatial Understanding for Seasoned Robots](https://arxiv.org/abs/2612.41439)

- **作者／时间：** Jonguk Cheon、Jeonghwa Heo、Seokjin Park 等；首尔大学、KAIST；2026-12-24 UTC v1。
- **问题与机制：** 长期服务机器人需要理解活动如何改变物体位置，而非只存一张静态地图。基准记录两个真实房间的 180 个有序时段、362 个物体实例、RGB-D／激光／惯性数据，以及持续身份、6DoF 位姿和事件标签；五项任务评估地图、位置预测及事件推断。
- **实验与价值：** 当时间与事件对应关系被打乱时，历史和时间基线加入事件信息，变化物体所在容器的预测准确率从 39.5% 升至 79.9%。该基准把长期记忆的时间规律与活动因果线索分开评估。
- **局限／跟进：** 仅两个房间，活动按脚本重演；对自然生活、多地点及自动事件识别的泛化仍待验证。

### [MAC-Nav: Multi-Agent Collaborative Navigation via Text-Based Reasoning Trace Sharing](https://arxiv.org/abs/2612.40565)

- **作者／时间：** Li Wang、Yi Gao、Yasin Yazicioglu；美国东北大学；2026-12-24 UTC v1。
- **问题与机制：** 多智能体探索需要共享信息，但完整地图和集中规划有成本。免训练方法将推理文本解析为位置、已探索区、物体、目标状态和意图五类字段，协调器周期性注入伙伴提示，并处理否定信息。
- **实验与价值：** Habitat-Sim 的 13 个 HM3D 室内场景中，双智能体成功率由 73.3% 升至 90.0%，探索重叠减少 38.3%；但 SPL 从 0.733 降至 0.282，成功所需步数由 19.0 增至 33.8。它清楚展示协作覆盖与路径效率的权衡。
- **局限／跟进：** 结果来自特定模型和室内仿真；文本同步延迟、坐标歧义及真实机器人通信中断需检验。

## 趋势

几何关键姿态、可执行工具与异构仿真接口成为连接通用模型和物理动作的具体中间层；长期自治评价开始拆分时间与事件信息。多智能体成功率提升不等于执行效率提升，实验应同时报告路径与通信成本。

# GitHub Trending 开源趋势晨报｜2026-12-28

## 数据口径

以下数字是 [githubtrending.today 的 GitHub Trending 快照](https://githubtrending.today/)，采集于 **2026-12-27 07:52 UTC**；周榜来自[同一时刻的周榜](https://githubtrending.today/weekly/)。总星数为该时点快照，并非实时值；日增为 GitHub 榜面“today”，不保证严格滚动 24 小时，周增为 GitHub 的七天口径。走红原因均为基于功能与榜单的推断，不代表已验证传播来源。

### [google/GNM](https://github.com/google/GNM)

- **Python｜人体建模与感知：** 10,294 stars，周增 7,764。项目构建参数化人体模型与感知生态，首个方向为 GNM Head。
- **推断／适合：** 人体三维表达与视觉模型需求可能推动关注；适合研究数字人、三维感知的开发者。星数不能证明模型适用特定场景。

### [deepseek-ai/3FS](https://github.com/deepseek-ai/3FS)

- **C++｜基础设施：** 12,913 stars，周增 2,021。面向 AI 训练和推理负载的高性能分布式文件系统。
- **推断／适合：** 大规模训练的数据吞吐需求可能推动关注；适合存储系统和训练平台团队，实际收益须结合硬件和负载测试。

### [google/or-tools](https://github.com/google/or-tools)

- **C++｜优化工具：** 15,519 stars，日增 207。Google 的运筹优化工具集，支持约束、调度与路径等问题。
- **推断／适合：** 对规划和资源分配的通用需求可能带来持续关注；适合物流调度、优化建模和机器人规划开发者。

### [anthropics/claude-code-action](https://github.com/anthropics/claude-code-action)

- **TypeScript｜开发工具：** 11,105 stars，日增 253。把 Claude Code 工作流接入 GitHub Actions。
- **推断／适合：** 编码代理进入代码协作流程可能带动关注；适合维护自动化工作流的仓库团队，使用前应检查工作流权限。

### [future-agi/future-agi](https://github.com/future-agi/future-agi)

- **Python｜AI 工程：** 6,678 stars，日增 906。项目提供 agent 与 LLM 应用的追踪、评估、模拟、数据集和网关等能力，支持自托管。
- **推断／适合：** 将开发与上线评测放在一个平台的需求可能推动增长；适合需要比较和监控模型应用的工程团队。

### [opendatalab/MinerU](https://github.com/opendatalab/MinerU)

- **Python｜数据处理：** 86,589 stars，日增 71。将 PDF、Office 等复杂文档转换为适合模型处理的 Markdown／JSON。
- **推断／适合：** 文档解析是检索和 agent 数据准备的共同瓶颈，可能解释持续关注；适合建设文档检索或数据摄取流程的团队。

### [fastrepl/anarlog](https://github.com/fastrepl/anarlog)

- **Rust｜生产力：** 14,731 stars，周增 3,827。本地优先的 AI 会议笔记工具，使用本地 SQLite 并支持自带模型服务密钥。
- **推断／适合：** 对会议记录可控性和本地数据的需求可能推动增长；适合关注笔记工作流和数据存储位置的个人与团队。

## 趋势

社区同时关注代理开发的执行、评估和文档输入链路；AI 基础设施与人体三维建模也在周榜获得关注。榜单反映短期关注而非质量认证或真实使用量。

## 历史归档

- [2026-12-28 arXiv](reports/2026-12-28/arxiv.md) · [GitHub Trending](reports/2026-12-28/github-trending.md)

- 2026-12-27：[arXiv](reports/2026-12-27/arxiv.md) · [GitHub Trending](reports/2026-12-27/github-trending.md)

- 2026-12-26：[arXiv](reports/2026-12-26/arxiv.md)｜[GitHub Trending](reports/2026-12-26/github-trending.md)

- 2026-12-25：[arXiv](reports/2026-12-25/arxiv.md)｜[GitHub Trending](reports/2026-12-25/github-trending.md)

- 2026-12-24：[arXiv](reports/2026-12-24/arxiv.md)｜[GitHub Trending](reports/2026-12-24/github-trending.md)

- 2026-12-18：[arXiv](reports/2026-12-18/arxiv.md)｜[GitHub Trending](reports/2026-12-18/github-trending.md)
- 2026-12-17：[arXiv](reports/2026-12-17/arxiv.md)｜[GitHub Trending](reports/2026-12-17/github-trending.md)
- 2026-12-16：[arXiv](reports/2026-12-16/arxiv.md)｜[GitHub Trending](reports/2026-12-16/github-trending.md)
- 2026-12-13：[arXiv](reports/2026-12-13/arxiv.md)｜[GitHub Trending](reports/2026-12-13/github-trending.md)
- 2026-12-12：[arXiv](reports/2026-12-12/arxiv.md)｜[GitHub Trending](reports/2026-12-12/github-trending.md)
- 2026-12-11：[arXiv](reports/2026-12-11/arxiv.md)｜[GitHub Trending](reports/2026-12-11/github-trending.md)
- 2026-12-10：[arXiv](reports/2026-12-10/arxiv.md)｜[GitHub Trending](reports/2026-12-10/github-trending.md)
- 2026-12-09：[arXiv](reports/2026-12-09/arxiv.md)｜[GitHub Trending](reports/2026-12-09/github-trending.md)
- 2026-12-08：[arXiv](reports/2026-12-08/arxiv.md)｜[GitHub Trending](reports/2026-12-08/github-trending.md)
- 2026-12-07：[arXiv](reports/2026-12-07/arxiv.md)｜[GitHub Trending](reports/2026-12-07/github-trending.md)
- 2026-12-06：[arXiv](reports/2026-12-06/arxiv.md)｜[GitHub Trending](reports/2026-12-06/github-trending.md)
- 2026-12-05：[arXiv](reports/2026-12-05/arxiv.md)｜[GitHub Trending](reports/2026-12-05/github-trending.md)
- 2026-12-04：[arXiv](reports/2026-12-04/arxiv.md)｜[GitHub Trending](reports/2026-12-04/github-trending.md)
- 2026-12-03：[arXiv](reports/2026-12-03/arxiv.md)｜[GitHub Trending](reports/2026-12-03/github-trending.md)
- 2026-12-02：[arXiv](reports/2026-12-02/arxiv.md)｜[GitHub Trending](reports/2026-12-02/github-trending.md)
- 2026-12-01：[arXiv](reports/2026-12-01/arxiv.md)｜[GitHub Trending](reports/2026-12-01/github-trending.md)
- 2026-11-30：[arXiv](reports/2026-11-30/arxiv.md)｜[GitHub Trending](reports/2026-11-30/github-trending.md)
- 2026-11-29：[arXiv](reports/2026-11-29/arxiv.md)｜[GitHub Trending](reports/2026-11-29/github-trending.md)
- 2026-11-28：[arXiv](reports/2026-11-28/arxiv.md)｜[GitHub Trending](reports/2026-11-28/github-trending.md)
- 2026-11-27：[arXiv](reports/2026-11-27/arxiv.md)｜[GitHub Trending](reports/2026-11-27/github-trending.md)
- 2026-11-26：[arXiv](reports/2026-11-26/arxiv.md)｜[GitHub Trending](reports/2026-11-26/github-trending.md)
- 2026-11-25：[arXiv](reports/2026-11-25/arxiv.md)｜[GitHub Trending](reports/2026-11-25/github-trending.md)
- 2026-11-24：[arXiv](reports/2026-11-24/arxiv.md)｜[GitHub Trending](reports/2026-11-24/github-trending.md)
- 2026-11-23：[arXiv](reports/2026-11-23/arxiv.md)｜[GitHub Trending](reports/2026-11-23/github-trending.md)
- 2026-11-22：[arXiv](reports/2026-11-22/arxiv.md)｜[GitHub Trending](reports/2026-11-22/github-trending.md)
- 2026-11-21：[arXiv](reports/2026-11-21/arxiv.md)｜[GitHub Trending](reports/2026-11-21/github-trending.md)
- 2026-11-19：[arXiv](reports/2026-11-19/arxiv.md)｜[GitHub Trending](reports/2026-11-19/github-trending.md)
- 2026-11-18：[arXiv](reports/2026-11-18/arxiv.md)｜[GitHub Trending](reports/2026-11-18/github-trending.md)
- 2026-11-17：[arXiv](reports/2026-11-17/arxiv.md)｜[GitHub Trending](reports/2026-11-17/github-trending.md)
- 2026-11-16：[arXiv](reports/2026-11-16/arxiv.md)｜[GitHub Trending](reports/2026-11-16/github-trending.md)
- 2026-11-15：[arXiv](reports/2026-11-15/arxiv.md)｜[GitHub Trending](reports/2026-11-15/github-trending.md)
- 2026-11-14：[arXiv](reports/2026-11-14/arxiv.md)｜[GitHub Trending](reports/2026-11-14/github-trending.md)
- 2026-11-13：[arXiv](reports/2026-11-13/arxiv.md)｜[GitHub Trending](reports/2026-11-13/github-trending.md)
- 2026-11-12：[arXiv](reports/2026-11-12/arxiv.md)｜[GitHub Trending](reports/2026-11-12/github-trending.md)
- 2026-11-11：[arXiv](reports/2026-11-11/arxiv.md)｜[GitHub Trending](reports/2026-11-11/github-trending.md)
- 2026-11-10：[arXiv](reports/2026-11-10/arxiv.md)｜[GitHub Trending](reports/2026-11-10/github-trending.md)
- 2026-10-27：[arXiv](reports/2026-10-27/arxiv.md)｜[GitHub Trending](reports/2026-10-27/github-trending.md)
- 2026-10-26：[arXiv](reports/2026-10-26/arxiv.md)｜[GitHub Trending](reports/2026-10-26/github-trending.md)
- 2026-10-25：[arXiv](reports/2026-10-25/arxiv.md)｜[GitHub Trending](reports/2026-10-25/github-trending.md)
- 2026-10-24：[arXiv](reports/2026-10-24/arxiv.md)｜[GitHub Trending](reports/2026-10-24/github-trending.md)
- 2026-10-23：[arXiv](reports/2026-10-23/arxiv.md)｜[GitHub Trending](reports/2026-10-23/github-trending.md)
- 2026-10-22：[arXiv](reports/2026-10-22/arxiv.md)｜[GitHub Trending](reports/2026-10-22/github-trending.md)
- 2026-10-21：[arXiv](reports/2026-10-21/arxiv.md)｜[GitHub Trending](reports/2026-10-21/github-trending.md)
- 2026-10-20：[arXiv](reports/2026-10-20/arxiv.md)｜[GitHub Trending](reports/2026-10-20/github-trending.md)
- 2026-10-19：[arXiv](reports/2026-10-19/arxiv.md)｜[GitHub Trending](reports/2026-10-19/github-trending.md)
- 2026-10-18：[arXiv](reports/2026-10-18/arxiv.md)｜[GitHub Trending](reports/2026-10-18/github-trending.md)
- 2026-10-17：[arXiv](reports/2026-10-17/arxiv.md)｜[GitHub Trending](reports/2026-10-17/github-trending.md)
- 2026-10-16：[arXiv](reports/2026-10-16/arxiv.md)｜[GitHub Trending](reports/2026-10-16/github-trending.md)
- 2026-10-15：[arXiv](reports/2026-10-15/arxiv.md)｜[GitHub Trending](reports/2026-10-15/github-trending.md)
- 2026-10-14：[arXiv](reports/2026-10-14/arxiv.md)｜[GitHub Trending](reports/2026-10-14/github-trending.md)
- 2026-10-13：[arXiv](reports/2026-10-13/arxiv.md)｜[GitHub Trending](reports/2026-10-13/github-trending.md)
- 2026-10-12：[arXiv](reports/2026-10-12/arxiv.md)｜[GitHub Trending](reports/2026-10-12/github-trending.md)
- 2026-10-11：[arXiv](reports/2026-10-11/arxiv.md)｜[GitHub Trending](reports/2026-10-11/github-trending.md)
- 2026-10-10：[arXiv](reports/2026-10-10/arxiv.md)｜[GitHub Trending](reports/2026-10-10/github-trending.md)
- 2026-10-09：[arXiv](reports/2026-10-09/arxiv.md)｜[GitHub Trending](reports/2026-10-09/github-trending.md)
- 2026-10-08：[arXiv](reports/2026-10-08/arxiv.md)｜[GitHub Trending](reports/2026-10-08/github-trending.md)
- 2026-09-26：[arXiv](reports/2026-09-26/arxiv.md)｜[GitHub Trending](reports/2026-09-26/github-trending.md)
- 2026-09-25：[arXiv](reports/2026-09-25/arxiv.md)｜[GitHub Trending](reports/2026-09-25/github-trending.md)
- 2026-09-24：[arXiv](reports/2026-09-24/arxiv.md)｜[GitHub Trending](reports/2026-09-24/github-trending.md)
- 2026-09-23：[arXiv](reports/2026-09-23/arxiv.md)｜[GitHub Trending](reports/2026-09-23/github-trending.md)
- 2026-09-20：[arXiv](reports/2026-09-20/arxiv.md)｜[GitHub Trending](reports/2026-09-20/github-trending.md)
- 2026-09-18：[arXiv](reports/2026-09-18/arxiv.md)｜[GitHub Trending](reports/2026-09-18/github-trending.md)
- 2026-09-17：[arXiv](reports/2026-09-17/arxiv.md)｜[GitHub Trending](reports/2026-09-17/github-trending.md)
- 2026-09-16：[arXiv](reports/2026-09-16/arxiv.md)｜[GitHub Trending](reports/2026-09-16/github-trending.md)
- 2026-09-14：[arXiv](reports/2026-09-14/arxiv.md)｜[GitHub Trending](reports/2026-09-14/github-trending.md)
- 2026-09-13：[arXiv](reports/2026-09-13/arxiv.md)｜[GitHub Trending](reports/2026-09-13/github-trending.md)
- 2026-08-30：[arXiv](reports/2026-08-30/arxiv.md)｜[GitHub Trending](reports/2026-08-30/github-trending.md)
- 2026-08-29：[arXiv](reports/2026-08-29/arxiv.md)｜[GitHub Trending](reports/2026-08-29/github-trending.md)
- 2026-08-27：[arXiv](reports/2026-08-27/arxiv.md)｜[GitHub Trending](reports/2026-08-27/github-trending.md)
- 2026-08-26：[arXiv](reports/2026-08-26/arxiv.md)｜[GitHub Trending](reports/2026-08-26/github-trending.md)
- 2026-08-25：[arXiv](reports/2026-08-25/arxiv.md)｜[GitHub Trending](reports/2026-08-25/github-trending.md)
- 2026-08-24：[arXiv](reports/2026-08-24/arxiv.md)｜[GitHub Trending](reports/2026-08-24/github-trending.md)
- 2026-08-23：[arXiv](reports/2026-08-23/arxiv.md)｜[GitHub Trending](reports/2026-08-23/github-trending.md)
- 2026-08-22：[arXiv](reports/2026-08-22/arxiv.md)｜[GitHub Trending](reports/2026-08-22/github-trending.md)
- 2026-08-21：[arXiv](reports/2026-08-21/arxiv.md)｜[GitHub Trending](reports/2026-08-21/github-trending.md)
- 2026-08-20：[arXiv](reports/2026-08-20/arxiv.md)｜[GitHub Trending](reports/2026-08-20/github-trending.md)
- 2026-08-19：[arXiv](reports/2026-08-19/arxiv.md)｜[GitHub Trending](reports/2026-08-19/github-trending.md)
- 2026-08-18：[arXiv](reports/2026-08-18/arxiv.md)｜[GitHub Trending](reports/2026-08-18/github-trending.md)
- 2026-08-17：[arXiv](reports/2026-08-17/arxiv.md)｜[GitHub Trending](reports/2026-08-17/github-trending.md)
- 2026-08-16：[arXiv](reports/2026-08-16/arxiv.md)｜[GitHub Trending](reports/2026-08-16/github-trending.md)
- 2026-08-15：[arXiv](reports/2026-08-15/arxiv.md)｜[GitHub Trending](reports/2026-08-15/github-trending.md)
- 2026-08-14：[arXiv](reports/2026-08-14/arxiv.md)｜[GitHub Trending](reports/2026-08-14/github-trending.md)
- 2026-08-13：[arXiv](reports/2026-08-13/arxiv.md)｜[GitHub Trending](reports/2026-08-13/github-trending.md)
- 2026-08-12：[arXiv](reports/2026-08-12/arxiv.md)｜[GitHub Trending](reports/2026-08-12/github-trending.md)
- 2026-08-11：[arXiv](reports/2026-08-11/arxiv.md)｜[GitHub Trending](reports/2026-08-11/github-trending.md)
- 2026-08-10：[arXiv](reports/2026-08-10/arxiv.md)｜[GitHub Trending](reports/2026-08-10/github-trending.md)
- 2026-08-09：[arXiv](reports/2026-08-09/arxiv.md)｜[GitHub Trending](reports/2026-08-09/github-trending.md)
- 2026-08-03：[arXiv](reports/2026-08-03/arxiv.md)｜[GitHub Trending](reports/2026-08-03/github-trending.md)
- 2026-08-02：[arXiv](reports/2026-08-02/arxiv.md)｜[GitHub Trending](reports/2026-08-02/github-trending.md)
- 2026-08-01：[arXiv](reports/2026-08-01/arxiv.md)｜[GitHub Trending](reports/2026-08-01/github-trending.md)
- 2026-07-31：[arXiv](reports/2026-07-31/arxiv.md)｜[GitHub Trending](reports/2026-07-31/github-trending.md)
- 2026-07-30：[arXiv](reports/2026-07-30/arxiv.md)｜[GitHub Trending](reports/2026-07-30/github-trending.md)
- 2026-07-29：[arXiv](reports/2026-07-29/arxiv.md)｜[GitHub Trending](reports/2026-07-29/github-trending.md)
- 2026-07-28：[arXiv](reports/2026-07-28/arxiv.md)｜[GitHub Trending](reports/2026-07-28/github-trending.md)

## 内容标准

论文注明来源、时间、方法、实验及局限；项目注明榜单口径、star 快照、用途，并区分事实与推断。跨期判断见分类总结。
