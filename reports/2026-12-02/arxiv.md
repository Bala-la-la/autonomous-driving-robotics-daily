# arXiv 自动驾驶、机器人与具身智能晨报｜2026-12-02

## 日期与证据口径

检索截至北京时间 2026-12-02 06:00。本期覆盖 arXiv **2026-12-01 UTC 更新的 2026-11-30 UTC v1** 批次；不同于上一期明确回溯的 11 月 27 日稿。题目、作者、提交时间、机制和数值来自 arXiv 页面/摘要；未在摘要中完整列出机构时不作推断，所有效果均为作者报告。

## 自动驾驶／移动自治

### 1. [How Many Futures Are Enough? Redundancy-Aware Effective Multimodality for End-to-End Autonomous Driving](https://arxiv.org/abs/2611.37974)

- **作者／机构／提交：** Yongzhi Liu、Xiao Yang、Yushu Qiu、Dian Zhou 等；机构未完整披露；v1，2026-11-30 UTC。
- **问题与创新：** 多模态端到端规划器可输出许多轨迹，但它们可能只是同一驾驶决策的重复。论文提出“有效多模态性”，用冻结的 action-conditioned 预测模型建立候选之间的未来关系，而非只按轨迹几何距离数样本。
- **机制／实验与结果：** AMC-Drive 对候选进行 Action-conditioned Multimodal Consolidation，在不改变输出数量的前提下压低冗余、保留不同决策模式；兼容 proposal、diffusion 与 flow-matching 规划器。作者报告 NAVSIM v1 为 **93.9 PDMS**、NAVSIM v2 为 **89.2 EPDMS**、无 HUGSIM 专项微调下 HUGSIM 为 **0.4308 HD-Score**；Push-T 小实验由 76.0 提至 77.8。
- **关注价值／局限：** 它把“多给几条轨迹”转成可检查的决策覆盖问题；但冻结预测器本身的偏差可能错误合并罕见危险模式，且驾驶/操作结果仍需在真实长尾交互、校准和尾延迟上验证。

### 2. [Interpreting Driving World Models with Spatial Block-Sparse Features](https://arxiv.org/abs/2611.41523)

- **作者／机构／提交：** Yide Tao、Yichen Liu、Weize Cai、Maple Shao 等；机构未完整披露；v1，2026-11-30 UTC。
- **问题与创新：** 驾驶世界模型同时预测场景与动作，但内部视觉特征难以解释。论文以 Ego-centric Attributed Road Scene Graph（EARS-Graph）为字典单元赋予空间实体／关系，并以 spatialBSF 在邻近 token 间联合解码，避免普通 block-sparse 特征器逐 token 重建而失去对象一致性。
- **机制／实验与结果：** 在冻结的 DriveWAM、SimWAM、DriveLaW 上训练 spatialBSF，发布激活数据、SAE/BSF checkpoint 与 11 项 EARS 任务。作者报告它取得最高平均激活重建保真度；借 EARS-Graph 选出的 block 干预，在两个指定 SimWAM 场景阻止了模拟中的 ego at-fault 碰撞。
- **关注价值／局限：** 提供了从 latent 到道路实体、关系再到干预的可审计链条；两例拟合场景不能证明通用安全，图谱标注、readout 差异、反事实干预副作用与实车闭环仍是关键缺口。

## 机器人／具身智能

### 3. [Art2Sim: Learning Physically Executable Full-Body Humanoid Interaction with Articulated Objects from Video Priors](https://arxiv.org/abs/2611.41803)

- **作者／机构／提交：** Hang Ye、Yuan Xu、Baiting Zhan、Jinlu Zhang 等；机构未完整披露；v1，2026-11-30 UTC。
- **问题与创新：** 单目视频里的动作看似合理，却未必能在物理仿真中保持正确接触、驱动铰接物。Art2Sim 将视频和 articulated asset 转为可执行人形技能：先重建手—活动连杆接触，再在冻结全身 tracker 上训练按资产划分的残差控制。
- **机制／实验与结果：** Contact-Aware Articulated Reconstruction 用视觉语言接触线索和连杆表面抓取先验跟踪关节；Articulation-Guided Physics Refinement 以接触和阶段进度奖励保持手指、同步被动关节。作者报告真视频的执行成功率由最强物理 HOI 基线 **38.6%→68.1%**，生成视频上的优化约快 10 倍。
- **关注价值／局限：** 这是从可扩展视频先验到接触可执行性的完整桥接；资产级 policy、视觉接触误判、碰撞冲击、不同人形本体与真机 retargeting 仍限制其泛化主张。

### 4. [Terrain-Grounded Imagination: A Recipe for Training Perceptive Legged Locomotion through a World Model](https://arxiv.org/abs/2611.41771)

- **作者／机构／提交：** Matthias Heyrman、Marco Hutter；机构未完整披露；v1，2026-11-30 UTC。
- **问题与创新：** 感知足式 RL 往往让世界模型同时学地形、观测和机器人响应，重复学习训练时本已已知的地形。TGI 将地形保留为可微查询，世界模型只学习机器人对地形的响应，奖励、终止和感知直接由几何算出。
- **机制／实验与结果：** 在 3D 接触地形、翻越和过低矮障碍中训练；世界模型预测各身体接触力，并在地形边缘截断梯度减少跌倒。相同迭代数下，作者称成功率达到或超过 PPO；人形 2.5D 地形训练快 **6.1 倍**，接触丰富四足场景快 **4.9 倍**，但人形跌倒更多。
- **关注价值／局限：** 把可知环境结构从学习负担移到显式接口，适合提高训练效率；真实地形、深度误差、接触模型失配和“更多跌倒”说明 sim-to-real 安全收益不能由训练吞吐替代。

### 5. [RAAG: Training-Free Retrieval-Augmented Action Generation Guided by Gripper--Object Geometry from Successful Experience](https://arxiv.org/abs/2611.41672)

- **作者／机构／提交：** Jiaqi Li、Guangming Wang、Shuntian Zheng、Zitong Zhang 等；机构未完整披露；v1，2026-11-30 UTC。
- **问题与创新：** 冻结 VLA 在场景偏移下缺少未来交互指引；直接复用记忆中的动作又会把旧场景路径硬搬过来。RAAG 检索成功轨迹中的相对 gripper—object 几何，把它 retarget 成当前未来目标，保留原 VLA 决定如何到达。
- **机制／实验与结果：** 框架以几何兼容性检索、按策略风险与检索可靠性 gate 引导，避免训练或完整世界模型。五个 benchmark、两种仿真器和真机实验中，作者报告 ManiSkill3 OOD 的 OpenVLA-OFT 成功率 **24.0%→69.6%**；单 GPU 额外延迟 38.6%，双 GPU 并行时约 3.0 ms。
- **关注价值／局限：** 说明可迁移的关系目标比场景绑定动作更适合记忆复用；对象检测／几何标定错、错误检索的拒绝机制、双 GPU 假设及动态遮挡下的安全后果还应单列评估。

### 6. [RoboFailAtlas: Structured Reward Learning from Diverse Robot Failures](https://arxiv.org/abs/2611.41560)

- **作者／机构／提交：** Jiye Zhao、Kesen Zhao、Zehui Kong、Mu Wang 等；机构未完整披露；v1，2026-11-30 UTC。
- **问题与创新：** 成功示范覆盖不到策略真正会如何出错。RoboFailAtlas 汇集失败轨迹，并将失败类型、结果、恢复状态以及原子动作／视觉证据写为结构化监督，从而让 reward 同时理解进度、终局和故障。
- **机制／实验与结果：** 数据含 **124,354** 条、85 个操作任务的执行轨迹，定义 36 类失败、15 类结果、3 种恢复状态；29,500 条有事件级标注。作者报告 structured reward 的 PPO 五任务平均成功率 **50.6%**，相对 task-only/environment reward 分别提升 **26.5%/24.0%**；失败引导筛选比随机高 16.7%，真机 corrective demo 比标准成功 demo 高 8.9%。
- **关注价值／局限：** 为“失败可复用”提供了数据和奖励接口；失败分类的主观性、真实危险探索、任务／本体覆盖以及 reward 被投机利用都需要独立压力测试。

## 交叉方向：SLAM／3D／长期自治与评测

### 7. [Nav3R: Streaming Scene Reconstruction for Embodied Understanding and Navigation](https://arxiv.org/abs/2611.39285)

- **作者／机构／提交：** Jiaming Zhao、Ting Huang、Qingxiang Liu、Zeyu Zhang 等；机构未完整披露；v1，2026-11-29 UTC。
- **问题与创新：** 流式重建能给导航保存空间记忆，但累积错误和无关几何会污染决策。Nav3R 以深度、有效性和置信度的几何 hint 约束因果重建，将持久且比冻结策略更可信的目标簇才写入有界记忆。
- **机制／实验与结果：** 离线用 sparse-view prior、在线用传感器深度；点云 backbone 提议并验证目标簇，再由 gate 注入冻结 MTU3D。作者报告 HM3D ObjectNav-v2 1,000 个验证 episode 中成功率 **65.4%→69.0%**（+3.60 点，95% CI [+1.71,+5.77]），SPL +1.47；六项聚合重建误差均下降。
- **关注价值／局限：** 把重建由可视化产物改成可撤销的导航记忆；结果依赖深度与 HM3D，现实动态物、传感失效、长期地图过期和 memory gate 的误拒成本需验证。

### 8. [WorldOlympiad 2.0: Evaluating Embodied World Models with a Self-Evolving Agent Harness and Continuous Action Evaluation](https://arxiv.org/abs/2611.41757)

- **作者／机构／提交：** Chengzhi Wang、Yuke Zhao、Zanyang Huang、Zeyu Zhang 等；机构未完整披露；v1，2026-11-30 UTC。
- **问题与创新：** 固定题集、纯视频 judge 或离散 action chunk 难公平比较不同 world-model 接口。WorldOlympiad 2.0 以 self-evolving harness 生成物理核验参考，并用 Continuous Action Evaluation（CAE）从 RGB 恢复连续动作，分别度量路径与时序速度。
- **机制／实验与结果：** harness 把诊断失败转为冻结评分规则下的 regression-tested 工具／Skill／记录更新；评测 1,100 案例池中五模型各 500 rollout、共 2,500 次。作者称 LingBot-VA 领跑共享双臂集，而 GR00T 的 simulator rollout 总体视觉评分高却在 CAE 最低，暴露视频评分可掩盖严重轨迹误差。
- **关注价值／局限：** 对跨接口世界模型给出了更贴近控制的评测层；从 RGB 反演动作仍可能不唯一，harness 的自演化也需严格隔离评分泄漏、版本漂移和真实硬件协议差异。

## 趋势总结

- **多样性、可解释性和记忆都开始按“能否改变安全动作”验收。** AMC-Drive 去冗余未来、spatialBSF 的干预、Nav3R 的 gated 几何记忆，均不满足于更多候选或更好重建，而是要求状态影响下游决策且可回查。
- **世界模型正从端到端预测器变成受结构约束的训练／评测组件。** TGI 外置已知地形，RAAG 外置可迁移几何目标，WorldOlympiad 2.0 外置连续动作评估；收益应同时报告冻结组件偏差、接口时延和错误拒绝。
- **物理失败数据与接触约束成为扩展瓶颈。** Art2Sim、RoboFailAtlas 把视频接触或失败事件变为监督资产；下一步的硬指标应包括接触力、伤害／跌倒、恢复时间、跨本体迁移和真机覆盖，而非只给平均成功率。
