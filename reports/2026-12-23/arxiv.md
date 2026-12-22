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
