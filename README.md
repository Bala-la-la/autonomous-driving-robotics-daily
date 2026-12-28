# 自动驾驶、机器人与开源趋势日报

## 最新一期｜2026-12-29

- [arXiv 独立报告](reports/2026-12-29/arxiv.md)
- [GitHub Trending 独立报告](reports/2026-12-29/github-trending.md)
- [分类趋势总结](CATEGORY_SUMMARY.md)

以下直接展示本期两份报告正文。

# arXiv 自动驾驶、机器人与具身智能晨报｜2026-12-29

本期回溯 **2026-12-24 UTC 提交的 v1**：arXiv API 最新可索引 cs.RO 批次仍为该日，并非今日新稿；与仓库历史报告去重。论文均为预印本，结果为作者报告。

## 自动驾驶

### [Applications of world models in autonomous driving](https://arxiv.org/abs/2612.40879)

- **作者／时间：** Zhengxian Chen、Pengyi Xiao、Boqi Li 等；2026-12-24 UTC v1。
- **问题与机制：** 综述驾驶世界模型在数据生成、表征、仿真和规划中的不同要求，比较传感器、结构化场景与潜状态表示，以及滚动预测如何累积误差。提出按用途报告“可信滚动预测时域”，并将动作条件响应与递归滚动分别评估。
- **证据与价值：** 作者整理现有基准中视觉逼真度、轨迹遵循和闭环性能不一致的证据；这是综述与评估建议，并非宣称新方法在某一数据集提升。它有助于避免用漂亮视频代替驾驶反事实可靠性。
- **局限／跟进：** 可信时域的阈值和跨场景验证仍依赖具体任务，需对安全关键长尾情形验证。

## 机器人／具身智能

### [WAM Beats VLA on Most Tasks in a Controlled Comparison](https://arxiv.org/abs/2612.41454)

- **作者／时间：** Ying Wu、Boxuan Dong、Heshuai Li 等；2026-12-24 UTC v1。
- **问题与机制：** 比较世界动作模型与 VLA 时，骨干、动作头和数据常一起改变。作者使用相近规模的视频及视觉语言骨干、相同设计的 638M flow-matching 动作专家、相同示范与训练计划；WAM 仅训练时预测未来帧，推理直接从当前观测输出动作。
- **实验与价值：** 三个基准共 114 任务中 WAM 赢 62、平 20；四项真机任务标准条件成功率 78% 对 72%，干扰条件 40% 对 26.67%。去除视频监督后 WAM 在六种设置均落后，提示未来视觉监督是重要因素。
- **局限／跟进：** 骨干仍不同，不能把差距完全归因模型范式；真机仅四项任务，需更多骨干和数据规模复核。

### [GroundedRUA: Local Physical Grounding for Long-Horizon Robot-Use Agents](https://arxiv.org/abs/2612.41331)

- **作者／时间：** Yuanshuai Li、Yuping Yan、Yunqi Zhao 等；2026-12-24 UTC v1。
- **问题与机制：** 长任务的相机和控制状态未必暴露可达性、真实物理效果和修复对既有进度的破坏。系统以机器人自有观测和局部状态构造确定性计算：行动前检查耦合可达性，行动后诊断停滞和不确定抓取，并保护之前的任务进度；基础模型冻结，无需策略训练。
- **实验与价值：** BEHAVIOR-1K 的 100 任务、300 回合成功率 70.7%，作者称同推理预算下高于先前通用 agent 21 个百分点；两次独立尝试 Pass@2 为 78.0%。消融中去掉动作物理检查与进度保持，20 任务完成率从 75% 降至 30%。
- **局限／跟进：** 主要量化结果在仿真；虽然报告迁移至轮式双臂机器人，摘要未给真机统计，需查完整实验和扩展真实场景。

### [AWKN-Mark: A Stage-Level Benchmark for Whole-Body Humanoid Loco-Manipulation with Real-to-Sim Validation](https://arxiv.org/abs/2612.41209)

- **作者／时间：** Haoyin Fan、Yifan Zhang、Xu Yang 等；2026-12-24 UTC v1。
- **问题与机制：** 整体成败无法说明人形机器人在哪个阶段失败。基准针对 EngineAI T800 Pro 建立 18 项任务、62 个计分阶段与 1,800 条遥操作示范；满足物理条件后自动推进下一指令，不中断执行。
- **实验与价值：** 六方法共 4,320 次仿真中，61 组整体成功率相同的成对比较有 48 组能由阶段得分区分；两种方法的四项任务真机排序与仿真一致。为诊断技能瓶颈和筛选策略提供更细粒度工具。
- **局限／跟进：** 真实对照仅两方法四任务；单一机器人构型和校准场景不能保证对其他硬件的排名也有效。

## 交叉方向：SLAM 与系统

### [HyViGS-SLAM: Hybrid Gaussian Splatting SLAM with Classical Visual-Inertial Estimation and Geometric Foundation Model](https://arxiv.org/abs/2612.41122)

- **作者／时间：** Junxiang Pang、Lipu Zhou；2026-12-24 UTC v1。
- **问题与机制：** 稠密高斯地图要兼顾定位、渲染和算力。异步架构让经典视觉惯性估计提供实时位姿，几何基础模型提供稠密先验，高斯地图按批扩展优化，并将密度控制与迭代次数解耦。
- **实验与价值：** 多个真实数据集上报告有竞争力的定位和渲染；ORI R03–R05 序列帧率为所报告 VINGS-Mono 与 VIGS-SLAM 的 2.36–3.02 倍，GPU 峰值内存低 57.9%–71.8%。模块化设计值得资源受限导航系统关注。
- **局限／跟进：** 数值限定在指定序列与对比设置，不能直接代表所有硬件；代码标称将发布，需验证异步延迟与长期地图稳定性。

### [From Policies to Systems: Characterizing and Optimizing Embodied AI Execution with EmbodiedPerf](https://arxiv.org/abs/2612.40954)

- **作者／时间：** Yichong Zhang、Jiayi Qian、Yanxiang Zhu 等；2026-12-24 UTC v1。
- **问题与机制：** 单看模型推理时延会遗漏高层策略和低层控制共用 GPU 时的干扰。EmbodiedPerf 同时规定推理、任务时延、能耗与任务结果的测量，建立成本模型，并用 Policy Backbone 协调共享 GPU 上的策略执行。
- **实验与价值：** 在 Jetson Thor、H100、Jetson Orin 上，相比未协调并发，控制 P99 响应时间分别最多降低 5.8、3.0、2.8 倍；闭环仿真人形落地成功从 28/50 提升至 47/50。说明部署评测必须连接调度和物理任务。
- **局限／跟进：** 落地结果是仿真且取决于工作负载；不同硬件、负载组合与真实电池约束需复测。

## 趋势

世界模型的价值正从视觉生成转向可验证的动作条件预测；操作系统则越来越重视局部物理闭环、阶段诊断与共享算力下的控制尾延迟。上述均为单期研究信号，不能直接推断实车或规模化部署效果。

# GitHub Trending 开源趋势晨报｜2026-12-29

数据为 [CopoHub 2026-12-28 日榜归档](https://github-trending.top/en/daily/2026-12-28) 的总 star 与当天榜单增量快照，不是 12 月 29 日实时计数；榜单窗口由第三方归档提供，热度不等同质量或安全认证。项目用途依榜单描述，走红原因均为编辑推测。

### [Thysrael/Horizon](https://github.com/Thysrael/Horizon)

- **快照：** Python；20,996 stars，日榜 +1,579；类别：信息聚合／生产力。
- **用途：** 收集信息并生成中英文 AI 新闻简报。**推测原因：** 用户希望将多源信息压缩为个人简报。**适合：** 研究人员和自托管信息流用户。

### [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach)

- **快照：** Python；126,639 stars，日榜 +1,913；类别：Agent 工具。
- **用途：** 为 agent 提供多个平台的读取和搜索 CLI。**推测原因：** 编码 agent 需要统一外部信息入口。**适合：** 构建检索工作流的开发者；接入前应核查目标平台权限及依赖。

### [google/or-tools](https://github.com/google/or-tools)

- **快照：** C++；15,942 stars，日榜 +649；类别：优化／开发工具。
- **用途：** 运筹优化工具，覆盖约束规划等问题。**推测原因：** 路径、调度等实用问题仍有成熟求解器需求。**适合：** 物流、调度和规划工程师。

### [opendatalab/MinerU](https://github.com/opendatalab/MinerU)

- **快照：** Python；87,146 stars，日榜 +963；类别：文档数据处理。
- **用途：** 将 PDF、Office 等复杂文档转换为面向模型的 Markdown／JSON。**推测原因：** agent 和检索系统需要结构化文档输入。**适合：** 知识库及文档管线开发者。

### [google-gemini/demolab](https://github.com/google-gemini/demolab)

- **快照：** JavaScript；11,290 stars，日榜 +504；类别：Agent skills／开发工具。
- **用途：** 汇集构建和复现 Gemini 演示的 skills、提示与脚本。**推测原因：** 可复用的演示工作流降低原型开发成本。**适合：** 多模态原型开发者；运行脚本前应检查来源与权限。

### [0x0funky/agent-sprite-forge](https://github.com/0x0funky/agent-sprite-forge)

- **快照：** Python；8,947 stars，日榜 +770；类别：游戏工具／Agent skills。
- **用途：** 使用 agent 工作流生成二维游戏角色、动作、地图及可玩内容。**推测原因：** 素材生产可以直接嵌入编码流程。**适合：** 独立游戏开发和原型设计人员。

## 趋势

本期样本偏向 agent 的外部数据入口、可复用工作流和文档结构化，同时传统优化工具仍有稳定需求。走红归因是推测，榜单不能证明使用量、项目成熟度或 star 的真实性。

## 历史归档

- 2026-12-29：[arXiv](reports/2026-12-29/arxiv.md)｜[GitHub Trending](reports/2026-12-29/github-trending.md)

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
