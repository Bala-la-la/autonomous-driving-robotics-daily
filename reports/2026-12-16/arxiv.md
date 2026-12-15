# arXiv 自动驾驶、机器人与具身智能晨报｜2026-12-16

## 日期与证据口径

检索截至北京时间 2026-12-16。arXiv `cs.RO` 最新可索引完整批次为 **2026-12-14 UTC**；以下均为该日 v1，**不是 12-16 当天投稿**。标题、作者、日期、摘要和数值均逐篇以 [arXiv Atom API](https://export.arxiv.org/api/query?search_query=cat%3Acs.RO%26sortBy=submittedDate%26sortOrder=descending%26max_results=80)核验；API 未稳定给出机构，故不臆测作者单位。

## 自动驾驶／移动自治

### [Reins: Agentic Autonomous Driving](https://arxiv.org/abs/2612.22840)

- **作者／时间：** Ellington Kirby、Elias Ramzi、Éloi Zablocki、Monika Wysoczanska、Amaia Cardiel、Andrei Bursuc、Alexandre Boulch；cs.RO，v1：2026-12-14。
- **问题、创新与机制：** 通用 agent 会写程序却不擅长闭环驾驶。Reins 将相机观测、感知工具调用、控制代码编写和轨迹承诺放进一个 agent harness，以现有闭环基准测试“从传感器到驾驶”的端到端能力，而非另训专用驾驶网络。
- **实验、价值与局限／跟进：** 作者称 Gemini 4 Neon 在 CARLA 的 Bench2Drive 取得 camera-only 最佳、并在 Fail2Drive 长尾场景领先所有含 LiDAR 的传感器驱动方法；使用特权感知时各 agent 几乎完美，提示控制执行解释是瓶颈。价值在于可直接审计 agent 工具链；但结论限于仿真和特定闭源模型，须公开工具错误、时延、轨迹安全约束、复现实验与真车失效回退。

### [KKT-Inspired Learning for Balancing Safety and Progress in Driving Planners](https://arxiv.org/abs/2612.22782)

- **作者／时间：** Lechen Hu、Zhengxian Chen、Maolin Wang、Zhirong Liang、Mingxuan Zhang、Jun Li；cs.RO，v1：2026-12-14。
- **问题、创新与机制：** 模仿学习把安全和进度混成不可解释的轨迹目标。论文借 KKT 一阶结构把物理安全罚项设计为边界敏感、远场梯度衰减、约束激活有界；进度则从离线打分轨迹中挑选与初始模仿误差相近、质量受限的近优目标，形成不加参数的非对称监督。
- **实验、价值与局限／跟进：** NAVSIM 轻量 planning head 得到 92.3 PDMS，为所比较单视角 direct planner 最高。它让“安全—不停车”成为可分开检验的学习信号；但 PDMS 不能替代碰撞率、舒适性、罕见交互和闭环 p95 延迟，罚项边界及离线评分偏差也应作敏感性分析。

### [ReWAM: A Unified Framework for Representation-Centric Analysis of World-Action Modeling](https://arxiv.org/abs/2612.22746)

- **作者／时间：** Dongxu Wei、Minqing Huang、Tingguang Zhou、Hangning Zhou、Feiyang Tan、Mu Yang、Peidong Liu；cs.RO，v1：2026-12-14。
- **问题、创新与机制：** 世界—动作模型的表征选择常和网络设计混杂。ReWAM 在统一架构内比较 VAE、视觉基础特征和驾驶 BEV 等九种表征，按动作恢复、与外观无关的世界—动作一致性、规划逐层评估；训练中让 world-prediction 监督指向动作、推理时仍可只出动作。
- **实验、价值与局限／跟进：** visual foundation 表征总体占优；navtest 为 91.6 PDMS、navhard 为 39.3 EPDMS，轻量版保留 91.6 PDMS 且 59 ms、比生成未来世界快 3.6 倍。贡献是把“预测视频是否有用”转为行动证据；仍要测试传感器失真、未来表征不确定性、长时闭环和不同交通域。

## 机器人／具身智能

### [SuperSafe: Safe Humanoid Whole-Body Control via Constrained Reinforcement Learning](https://arxiv.org/abs/2612.22962)

- **作者／时间：** Sangli Teng、Huixuan Cheng、Andy Yat Ho Liu、Qiayuan Liao、Koushil Sreenath；cs.RO，v1：2026-12-14。
- **问题、创新与机制：** 人形全身动作既要跟踪多样人类运动又要在动态环境中安全。SuperSafe 联合学习安全 tracking policy 与候选前向不变集证书：内层以可微世界模型训练按安全预算条件化的策略，外层双层优化选择应牺牲多少跟踪性能。
- **实验、价值与局限／跟进：** 作者展示单一策略在实体人形机器人跟踪高敏捷动作且维持安全。其价值是把安全裕度从后置过滤提升为可调控制目标；但摘要未量化碰撞、扰动和证书保守度，须验证世界模型失配、接触、传感延迟及不变集在真机上的覆盖。

### [AtomHarness: Atomic-Level Harnessing for Efficient Agentic Robots](https://arxiv.org/abs/2612.22959)

- **作者／时间：** Wenrui Bao、Anh Dao、Chetan Choudhary、Huanrui Yang、Di Wu、Yuzhang Shang；cs.RO，v1：2026-12-14。
- **问题、创新与机制：** 每一步都调用 LLM 的操作 agent 昂贵且慢。AtomHarness 把任务拆成有可检查效果的短动作 atom；LLM 只做任务级规划和失败恢复，atom 按类型交给解析 primitive 或冻结 VLA，从而把“推理”与“精控”分离。
- **实验、价值与局限／跟进：** 无记忆、无微调条件下，冻结 π0.5 在 LIBERO-PRO +48.0 点、RoboTwin 2.0 +15.8 点；LIBERO-PRO 上以 1/7 LLM 调用、约 80 倍更少输入 token 匹配 Harness VLA。适合将高层决策做成可观察状态机；但 atom 边界、检查器漏检、恢复权限和未见接触任务仍需真机审计。

### [Don't Retrain, Re-Frame: Kinematic Re-Anchoring as a Geometric Interface for Spatial Generalization of Frozen VLAs](https://arxiv.org/abs/2612.22954)

- **作者／时间：** Wenxuan Hu、Zhiguo Zeng；cs.RO，v1：2026-12-14。
- **问题、创新与机制：** 少量示范微调的 VLA 在物体移位时失效。方法一次性传入抓取物、目标及相对示范位姿的 offset，将观测映入训练坐标系、经运动学把动作映回，并在搬运中把锚从物体交接到目标；冻结 VLA、无需训练。
- **实验、价值与局限／跟进：** LIBERO-PRO 的 7–28 cm 平移中，state-reading π0.5 从 335/750 至 713/750；真实图像的可部署感知为 706/750，额外逐步延迟低于 1%。5 mm offset 误差无可测损失。它提供优先于逐步大模型规划的低时延几何接口；但依赖 mask／位姿、单固定视角假设，遮挡、标定漂移和动态接触下的回退尚待证明。

## 交叉方向（SLAM／3D／长期自治）

### [DEMO: Deep patch proposal network and multi-factor optimization for event-inertial odometry](https://arxiv.org/abs/2612.22628)

- **作者／时间：** Fuling Lin、Weipeng Guan、Peiyu Chen、Yi Zhou、Peng Lu；cs.RO，v1：2026-12-14。
- **问题、创新与机制：** 高速／高动态范围下 event 的稀疏性使关联不稳。DEMO 用深度 patch proposal network 与 CasNMS 选取高置信、覆盖均衡的 event patch，再通过可微 bundle adjustment 把学习前端与可接 IMU 等约束的因子图后端连接。
- **实验、价值与局限／跟进：** 在 UZH-FPV 和 Stereo-HKU 的位姿误差分别较既有基准降 75% 与 67%，并报告真实数据 SOTA。它将长期一致性放在可添加约束的图优化中；应继续报告快速光照变化、时间同步、在线算力、回环和视觉退化时的置信度／重定位行为。

## 趋势总结

- 本批工作把 agent/VLA 的能力拆回可验证接口：Reins 的工具与代码、AtomHarness 的 atom、re-anchoring 的坐标变换，以及 ReWAM 的行动一致性。系统验收不能只报总成功率，应保存每一接口的输入、版本、检查结果与回退。
- 安全与实时性正在从“附加模块”进入训练和执行结构：KKT 分离安全／进度，SuperSafe 以预算控制约束，ReWAM 在不生成未来世界时保持规划，AtomHarness 减少 LLM 调用。下一步应以闭环 tail latency、事故近失和保守失败共同检验。
- 空间状态仍是长期自治的瓶颈：坐标锚定和 event-inertial 因子图都显示表示／坐标／时序的错误会直接进入动作；需为地图、外参和转换建立来源、置信度、失效检测与可逆更新。

## 来源与异常

- [arXiv Atom API](https://export.arxiv.org/api/query?search_query=cat%3Acs.RO%26sortBy=submittedDate%26sortOrder=descending%26max_results=80)；本次 12-14 UTC 新批次已可索引，未复用 12-13 的 12-10 批次论文。
