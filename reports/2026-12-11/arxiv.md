# arXiv 自动驾驶、机器人与具身智能晨报｜2026-12-11

## 日期与证据口径

检索截至北京时间 2026-12-11。arXiv 当日可索引的新批次尚未完整形成，本期回溯并精选 **2026-12-09 UTC** 的 v1 论文；这不是 12-11 当天投稿。标题、作者、分类、日期、摘要与下述实验数字均由 [arXiv Atom API](https://export.arxiv.org/api/query)逐篇核验；机构未出现在元数据中，故不猜测。

## 自动驾驶／移动自治

### [GeoAuto: Output-Level Geometry Supervision for Driving VLAs](https://arxiv.org/abs/2612.15210)

- **作者／时间：** Feng Qiao、Wei Liu、Mingdian Liu、Chongruo Wu、Chenxi Lin、Qirui Wu、Jinyun Zhou、Yikai Wang、Yifeng Xiong、Nathan Jacobs、Jian Huang、Xianming Liu、Hang Zhang；机构未披露；cs.RO，v1：2026-12-09。
- **问题、创新与机制：** 摄像头 VLA 预训练偏向 2D 图文对齐；把 LiDAR/深度塞进输入或冻结 3D 特征会使外部几何留在推理环。GeoAuto 在训练时令视觉 token 预测度量 point map，并让 occupancy expert 预测类别无关占据和 scene flow；目标离线由 LiDAR/3D box 构造，训练后移除所有几何头，保留原始 camera-only 输入与时延。
- **实验、价值与局限／跟进：** 摘要报告输入/特征注入虽增加 37--62% 时延、近乎翻倍内存却不能改善规划；输出监督在 nuScenes、Bench2Drive、NAVSIM 的比较方法中最佳。价值是把 3D 知识蒸馏入驾驶表征而不增加在线传感依赖；应复核长尾遮挡、标定漂移、几何头训练成本及闭环安全/尾延迟。

## 机器人／具身智能

### [RobotArena∞ 360: Open-World Robot Evaluation with Simulation-Native Agentic Scoring](https://arxiv.org/abs/2612.15479)

- **作者／时间：** Pang-Chi Lo、Kashu Yamazaki、Yash Jangir、Brian Yang、Yidi Zhang、Katerina Fragkiadaki；机构未披露；cs.RO，v1：2026-12-09。
- **问题、创新与机制：** 真实评测贵且不可复现，仿真基准又依赖人工环境与打分器。方法由单张真实操作环境图像，经生成式 Gaussian 重建、度量对齐与碰撞几何构成可交互 3D twin；coding agent 将自然语言任务编译成读取仿真状态的确定性里程碑程序，同时测二元成功和连续进度。
- **实验、价值与局限／跟进：** 基于 DROID 造出 20 个环境、比较六种策略；作者称连续评分揭示了二元成功掩盖的差异，agent 生成打分比 VLM 视频打分更贴近人工判断，并定位阴影、控制器动力学和推理时延等 sim-eval 偏差。适合作为可审计评测层；但单视角重建、特权状态、代码打分器正确性与仿真—真机转移仍须独立检验。

### [Phycoder: Physical Coding Model via Efficient Reinforcement Learning for Generalizable and Native Robot-Use](https://arxiv.org/abs/2612.15470)

- **作者／时间：** Xvyuan Liu、Honglin Zhang、Zhiheng Zheng 等；机构未披露；cs.RO/cs.LG，v1：2026-12-09。
- **问题、创新与机制：** 端到端机器人 RL 把历史图像和思维不断拼入 transcript，既溢出上下文又难为分叉物理轨迹归因。Phycoder 在实时 RGB 与已验证物理 receipt 的常量 Markov state 中，把理解编译为 6-DoF motion chunk；SPARK 以状态对齐 credit assignment、thought/action 平衡梯度和 frontier self-replay，用二元仿真奖励训练，无演示、3D 工具或人工课程。
- **实验、价值与局限／跟进：** Qwen3.8-27B 从 LIBERO 40 任务起训，75.0% 对 PEAR 74.4%，耗 3.1k H100 GPU-hours（作者称计算少逾 10×、交互轮次少 6.8×）；LIBERO-Plus 零样本 72.5%、高 10.3 点，初始状态鲁棒性 80.0%。值得关注其把可验证状态放进 RL 接口；二元奖励投机、仿真接触失配、真实安全和大规模算力仍是边界。

### [Steer-S1: Scaling World-Action Models via Steerability Pretraining](https://arxiv.org/abs/2612.15277)

- **作者／时间：** Hanyang Yu、Haitao Lin、Qijin She、Wun Lam Yeung、Yu Liu、Yutong Wang、Jingbo Zhang、Zeyu Huang、He Zhang、Zeming Li、Ping Tan；机构未披露；cs.RO/cs.CV，v1：2026-12-09。
- **问题、创新与机制：** 直接 VLM 控制贵且不精确，WAM/VLA 虽高效却对新任务泛化弱。Steer-S1 让外部 VLM 输出做什么、目标物和怎么移动，再由可 steer 的 WAM 落成动作；6,500 小时 SteerData 对齐子任务文本、目标框和 2D 末端轨迹，GPM 联合预测动作与未来视觉进度。
- **实验、价值与局限／跟进：** 数据扩展时下游成功提高 55 点（标准 WAM 为 11 点）；RoboTwin 2.0 总成功 80.1%，随机场景由 VLM 指引多 13.8 点；作者称比直控少 96% 以上 VLM token、单 episode 墙钟最多低 22×，真机复杂推理/ICL 超 85%。它提供“语义指引—低层先验”的可替换接口；需量化外部 VLM 误导、目标框偏差、延迟和接触危险。

### [LoNG: Learning Unified Humanoid Locomotion, Navigation, and Gaze](https://arxiv.org/abs/2612.15247)

- **作者／时间：** Fan Yang、David Hoeller、Mitja Alge、Dylan Vogel、Julian Nubert 等；机构未披露；cs.RO，v1：2026-12-09。
- **问题、创新与机制：** 人形越野常把感知、路径、步态分开训练且 gaze 无标签。LoNG 单阶段联合学习，把稠密稳定目标和稀疏到达目标交由各自 critic/horizon；gaze 亦是动作，并以 hindsight prior 奖励机器人提前看向下一步会走的位置，深度帧随头部运动重投影到机器人坐标 height grid。
- **实验、价值与局限／跟进：** 仿真障碍/迷宫到达率 80.9%，共享 horizon 的同奖励对照最多 20.2%；真机展示过楼梯、绕障、到达 20m 外目标。价值在于显式解决视觉、平衡、路线的时间尺度冲突；真实地形分布、传感缺失、跌倒恢复和人旁安全未由摘要充分覆盖。

## 交叉方向（定位／长期自治）

### [UniIO: Unified Cross-Platform Inertial Odometry via Self-Supervised Motion Representation Learning](https://arxiv.org/abs/2612.15125)

- **作者／时间：** Yuexin Mu、Jialong Liu、Zhaoyi Wang、Yufei Zhang、Changhao Chen 等；机构未披露；cs.RO，v1：2026-12-09。
- **问题、创新与机制：** 学习式惯导常需昂贵标签/外部监督且每平台独立建模。UniIO 先以无标签 IMU masked reconstruction 预训练可迁移运动表征，再以共享概率速度回归头输出 body-frame velocity 与不确定性；对于重叠窗口，以 covariance intersection 融合，避免假设预测误差彼此独立。
- **实验、价值与局限／跟进：** 五个公开数据集上，一个统一模型相对最强 dataset-specific 基线将平均速度误差和 ATE 降 41.5%/31.4%。它适合异构长期部署中的状态统一；仍应报告跨设备时钟/安装误差、极端振动、停留漂移、在线算力与失效检测。

## 趋势总结

- 本期由 GeoAuto、UniIO 到 LoNG，均把难以直接泛化的**几何、惯性不确定性、视线和时间尺度**改写成训练时可监督、运行时可保持轻量的接口。
- RobotArena∞ 360 与 Phycoder 把“可验证物理状态”推进到评测和 RL 内环；下一步不应只验成功率，还应审计 twin 重建误差、打分代码、reward hacking 与真实安全后果。
- Steer-S1 表明长程语义与高频动作可分层，这一接口是否可靠取决于目标 grounding、外部 VLM 延迟和可回退机制。

## 来源与异常

- [arXiv Atom API 查询](https://export.arxiv.org/api/query?search_query=all%3A%28robotics%20OR%20autonomous%20OR%20driving%20OR%20embodied%20OR%20navigation%20OR%20SLAM%29%26start%3D0%26max_results%3D40%26sortBy%3DsubmittedDate%26sortOrder%3Ddescending)。
- 当日可索引完整批次未形成，故明确回溯 2026-12-09 UTC；不将其表述为 12-11 新稿。
