# 自动驾驶、机器人与开源趋势日报

## 最新一期｜2026-12-23

- [arXiv 独立报告](reports/2026-12-23/arxiv.md)
- [GitHub Trending 独立报告](reports/2026-12-23/github-trending.md)
- [分类趋势总结](CATEGORY_SUMMARY.md)

以下直接展示本期两份报告正文。

# arXiv 自动驾驶、机器人与具身智能晨报｜2026-12-23

## 日期与证据口径

检索截至北京时间 2026-12-23 早间。以下论文均为 **2026-12-21 UTC 提交的 v1**，并非 12 月 23 日新投稿；属于最近批次回溯。标题、作者、时间、机制及结果依据 [arXiv Atom API](https://export.arxiv.org/api/query?search_query=cat%3Acs.RO&sortBy=submittedDate&sortOrder=descending&max_results=60) 的记录与摘要，未核实的机构不作推测。实验数字均为作者报告，尚需独立复现。

## 自动驾驶

### [AutoRSI: Recursive Self-Improvement for End-to-End Autonomous Driving](https://arxiv.org/abs/2612.34776)

- **作者／时间：** Jiwei Yang、Zhengxian Chen、Pengyi Xiao、Chaosheng Huang、Jun Li；2026-12-21 UTC，v1。
- **问题与机制：** 如何不采集新驾驶数据而利用已有规划经验？未来运动编码器从当前观测构造未来运动表征，检索相似历史经验；经过仿真验证的轨迹引导新方案搜索，递归分数校正器学习降低候选评分偏差。每轮在原训练场景上重新规划，将更优轨迹写入记忆，并用选择错误训练下一轮校正器。
- **实验与价值：** NAVSIM 上四轮更新后，三个规划器的 NAVTEST 平均 PDMS 均超过 96，最高 96.3 PDMS、92.4 EPDMS。经验检索与评分校正使重复使用场景有明确机制。
- **局限／跟进：** 结果来自基准仿真，需检查同场景反复优化带来的过拟合、记忆污染、评分偏差和未见交通场景的闭环安全，以及真实车辆迁移。

### [Driving-LRM: 4D Large Reconstruction Model for Driving Scenes](https://arxiv.org/abs/2612.35513)

- **作者／时间：** Junge Zhang、Yanqi Jia、Runze Liao、Xiangbo Gao、Zhengzhong Tu、Jiachen Li；2026-12-21 UTC，v1。
- **问题与机制：** 驾驶视频观测稀疏、运动复杂，使仿真重建难以同时保持外观与时空一致性。模型采用时空 BEV 解码器，将多视角 token 提升为各时刻体素体，通过多尺度时间交叉注意力和帧内空间交叉注意力细化局部查询，前馈重建动态 3D 表示。
- **实验与价值：** 摘要报告能从真实视频生成时间连贯的 3D 场景，为驾驶仿真提供基础；摘要未给出可核对的量化结果，故不补造指标。
- **局限／跟进：** 需查看完整实验中的动态物体、遮挡、新视角误差、渲染速度及与下游规划性能的关系；视觉逼真不等于交通行为真实。

## 机器人／具身智能

### [Do as SIMON Says: Agentic Self-Improving Motion Synthesis for Humanoid Robots](https://arxiv.org/abs/2612.35514)

- **作者／时间：** Runpei Dong、Xialin He、Saurabh Gupta、C. Karen Liu；2026-12-21 UTC，v1。
- **问题与机制：** 高自由度动作代码可能在物理执行时偏离运动学参考。SIMON 以语言规格生成 50 Hz 全身运动程序，用里程计感知的 HERO-S 跟踪器做物理验证，诊断参考与实际的差异，并将验证过的反思、工具与技能写入可迁移上下文，无需更新模型权重。
- **实验与价值：** 作者报告单次会话在 1,856 个仿真场景解决 98.4%，迁移上下文使首次操作成功率从 34.7% 升至 77.3%；生成数据用于 sim-to-real 的真实试验为 53/60。它展示可执行代码、物理验证与经验复用如何闭环。
- **局限／跟进：** 依赖特定低层跟踪器与验证环境；需比较算力、在线尝试成本、失效恢复和未经见过硬件上的安全性，不能把仿真百分比等同于真实部署表现。

### [DexWLA: Scaling Embodied Foundation Models for Agentic Dexterous Manipulation](https://arxiv.org/abs/2612.35449)

- **作者／时间：** Sharpa 团队，Shuai Chen、Yiming Chen、Yiyang Chen 等；2026-12-21 UTC，v1。
- **问题与机制：** 通用视觉语言模型直接控制灵巧手计算昂贵且易开环。DexWLA 将语义推理与反应式物理控制分层：低层融合不同粒度的语言／视觉指令、第一人称视频和遥操作触觉数据，并建模多模态物理信息；agent harness 以多模态提示与 critic 连接高层、支持中断和恢复。
- **实验与价值：** 作者报告 32,000 小时视频预训练，真实 Sharpa North 平台 25 Hz、10 项任务零样本成功率 65%；拼图干扰实验完成率 92.1%，对照 Code as Policy 为 55.6%。这为慢语义决策与快接触控制提供接口。
- **局限／跟进：** 数值依赖特定硬件、任务和数据；应核验成功率分母、接触力与磨损、跨手型迁移、延迟分布及外部扰动强度。

### [DR-JEPA: Dead Reckoning with JEPA World Models for Long-Horizon Manipulation under Unreliable Vision](https://arxiv.org/abs/2612.35193)

- **作者／时间：** Yonghao Wang、Yunpeng Zhang、Dalong Du、Shuai Shen、Yang Li；2026-12-21 UTC，v1。
- **问题与机制：** 摄像头丢帧或延迟时，依赖最新图像的操作策略会失去状态。30M 参数的 JEPA 联合学习正向与逆向动力学，在共享潜空间中分解语言任务并生成动作；执行时用动作推进 belief state，再由新观测纠正，不需模仿专家动作或在线搜索。
- **实验与价值：** 作者报告单模型覆盖 LIBERO 四套共 40 项任务，每 50 步仅一帧时平均成功率 75.7%；LIBERO-VPro 过期视频流条件下为 58.9%。它明确给出观测缺失时的状态传播路径。
- **局限／跟进：** 当前报告以仿真为主；需测长时间漂移、误动作累积、观测恢复后的纠偏、接触变化及真机相机故障。

## 交叉方向：导航与长期空间记忆

### [ConfluxNav: Unifying RL Specialists via On-Policy Distillation for Generalist Embodied Navigation](https://arxiv.org/abs/2612.34907)

- **作者／时间：** Aocheng Luo、Shaoan Wang、Shihan Kong、Xiheng Yu、Yifei Wang、Xingyu Chen、Dongyue Li、Weixin Wang、Tingxiang Fan、Junzhi Yu；2026-12-21 UTC，v1。
- **问题与机制：** 指令导航、目标导航和视觉跟踪直接联合强化学习会损失单任务能力。方法先分别训练 RL 专家，再让多个教师在学生自己产生的轨迹上监督，蒸馏成共享通用策略。
- **实验与价值：** 三类基准中，监督微调平均成功率 63.3%，专家 76.0%，4B 通才 75.8%，较多任务 RL 高 1.6 个百分点；作者还报告四足与人形机器人迁移。它为跨任务共享提供有量化对照的训练路径。
- **局限／跟进：** 应比较专家训练总成本、学生遇到教师未覆盖状态的表现，以及真实场景中的安全接管和泛化。

### [RewriteSLAM: Rewriting Visual Memory for a Changing World](https://arxiv.org/abs/2612.34614)

- **作者／时间：** Chang Sun、Yijun Yuan、Zhijian Fang、Weibang Wang、Weicheng Zheng、Junhao Huang、Minghui Qin、Yicheng Yao、Hang Zhao；2026-12-21 UTC，v1。
- **问题与机制：** 环境变化后稀疏新观测只覆盖旧地图的一部分，直接保留会留下陈旧几何，直接删除又丢掉有效结构。RewriteSLAM 在冻结图像编码器和 SLAM 主干的前提下，以新观测与相对位姿原位更新历史视图特征，不持续累积冗余关键帧；更新后的记忆继续服务定位和建图。
- **实验与价值：** 作者报告新前景与暴露背景均可更新，在变化区域重建和重访重定位上优于完整关键帧累积，且视图数和内存更少；摘要未给出量化幅度。这使长期地图的修改成为一等操作。
- **局限／跟进：** 需量化位姿错误传播、动态物体误写、长期多次重写和版本回滚，以及实际延迟和内存曲线。

## 趋势总结

- 自我改进越来越依赖可验证的外部经验：AutoRSI 把轨迹与评分纠错放进递归循环，SIMON 则验证运动代码并迁移经验；验证器偏差与经验版本成为共同瓶颈。
- 具身系统强调慢语义与快物理控制之间的状态接口：DexWLA 分层执行，DR-JEPA 在视觉缺失时传播状态，ConfluxNav 则用学生轨迹吸收专家能力。
- 空间表示从一次重建走向可维护状态：Driving-LRM 聚焦时空一致的仿真表示，RewriteSLAM 关注环境变化时原位更新；都需要衡量下游闭环与错误恢复。

---

# GitHub Trending 开源趋势晨报｜2026-12-23

## 日期与口径

北京时间 2026-12-23 早间查看 [GitHub Trending 日榜](https://github.com/trending?since=daily)；以下 star 总数及“today”增量均为页面同一快照，GitHub 未在页面精确说明窗口边界，不能当作严格滚动 24 小时。项目用途依据榜单描述；走红原因均为推断，星标不代表质量或安全背书。

### [NVIDIA/NOCA](https://github.com/NVIDIA/NOCA)

- **确认：** Python，8,344 stars，榜单 today +2,494；计算机操作 agent 与 CLI，可在隔离目标机上执行桌面、浏览器和终端工作流。
- **用途／人群：** 面向研究计算机操作和自动化工作流的开发者。**推断：** 可直接操作常见界面的 agent 与隔离执行环境满足端到端自动化需求，可能推动关注。

### [google/GNM](https://github.com/google/GNM)

- **确认：** Python，8,112 stars，today +2,300；参数化人体模型与感知栈的开放生态，首项为 GNM Head。
- **用途／人群：** 适合人体建模、视觉感知及数字人研究者。**推断：** 可复用的人体表示有助于视觉和机器人共享数据接口，吸引跨领域关注；具体许可和模型使用条件应查看仓库。

### [deepseek-ai/3FS](https://github.com/deepseek-ai/3FS)

- **确认：** C++，12,072 stars，today +568；面向 AI 训练与推理工作负载的高性能分布式文件系统。
- **用途／人群：** 适合存储、训练平台和基础设施工程师。**推断：** 大规模训练的数据吞吐与并发瓶颈，让底层存储实现受到关注；部署前需实测自身负载和故障恢复。

### [google/skills](https://github.com/google/skills)

- **确认：** Python，26,668 stars，today +109；面向 Google 产品与技术的 Agent Skills。
- **用途／人群：** 适合在 Google 技术栈构建 agent 工作流的开发者。**推断：** 可分发的任务能力正在成为开发者入口；接入时应审阅具体技能的工具权限与版本。

### [alibaba/open-code-review](https://github.com/alibaba/open-code-review)

- **确认：** Go，59,938 stars，today +55；结合确定性流水线与 LLM agent 的代码审查工具，支持多语言规则及 OpenAI、Anthropic 兼容接口。
- **用途／人群：** 适合希望在代码审查中结合规则和模型的工程团队。**推断：** 将成熟规则与生成式审查组合，契合减少误报和集成现有 CI 的需求；规则覆盖及实际误报率需自行验证。

### [1jehuang/jcode](https://github.com/1jehuang/jcode)

- **确认：** Rust，23,703 stars，today +336；为多 agent 开发工作流设计的高性能 coding agent harness。
- **用途／人群：** 适合评估命令行编码 agent 和多 agent 协作的开发者。**推断：** 随 agent 工作负载变大，运行时性能与协作管理成为吸引点；比较时需记录模型、并发、成本和任务集。

### [fastrepl/anarlog](https://github.com/fastrepl/anarlog)

- **确认：** Rust，13,168 stars，today +803；本地优先的 AI 会议笔记工具，项目描述提及本地 SQLite、用户自带模型密钥及无需会议机器人。
- **用途／人群：** 适合评估本地会议记录与自持模型接入的个人或团队。**推断：** 本地存储和低摩擦会议体验可能推动热度；数据是否发送外部取决于实际配置。

### [earendil-works/pi](https://github.com/earendil-works/pi)

- **确认：** TypeScript，128,479 stars，today +310；包含统一 LLM API、agent loop、终端界面和 coding agent CLI 的工具包。
- **用途／人群：** 适合想搭建或定制终端 agent 的开发者。**推断：** 社区偏好能组合模型接口和执行循环的轻量基础工具；应评估工具执行范围、凭据隔离与日志。

## 技术趋势与社区偏好

- 热门项目覆盖计算机操作、编码运行时和能力包：社区关注 agent 如何在真实工具中执行任务，而不仅是聊天接口。
- AI 工作负载也带动分布式存储、人体感知等底层项目；增长来自榜单观察，不能单凭 star 推断采用规模。
- 本地会议工具与混合式代码审查体现对可控数据流、现有开发工作流集成的兴趣；以上原因均为推断。

## 历史归档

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
