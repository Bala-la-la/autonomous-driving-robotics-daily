# arXiv 自动驾驶、机器人与具身智能晨报｜2026-12-26

## 日期与证据口径

截至北京时间 12 月 26 日早间，本期回溯 **2026-12-23—24 UTC 提交的 v1**，并非当天投稿；实验数字均为作者报告，预印本结论有待独立复现。

## 自动驾驶

### [Mobility General Intelligence: A Conceptual Exploration](https://arxiv.org/abs/2612.40144)

- **作者／时间：** Xingyi He、Zhijie Qiao、Xujie Song、Zhong Cao、Henry X. Liu；密歇根大学；2026-12-24 UTC，v1。
- **问题与机制：** 不同车辆和无人机通常分别训练，空间、动力学与交互知识难以跨平台复用。论文提出“移动通用智能”概念，通过特定认知能力测试检查驾驶模型，再观察通用 AI agent 学习新移动技能的效率，以考察是否存在跨任务能力。
- **实验与价值：** 作者报告一些基准表现领先的驾驶模型在简单认知情形下仍失败；通用 agent 的探索提供了跨具身迁移的初步参照。价值是把泛化能力拆成可单独考察的问题。
- **局限／跟进：** 概念研究和初步观察不能证明已经获得通用智能；需扩大模型、环境及真实车辆实验并量化置信区间。

### [GoForward: Geometry- and Observation-Grounded Feed-Forward 4D Gaussian Reconstruction for Autonomous Driving](https://arxiv.org/abs/2612.38685)

- **作者／时间：** Rui Yang、Peng Sun、Pei Liu、Lang Zhang、Mingyue Feng、Yaonong Wang、Jun Ma；2026-12-23 UTC，v1。
- **问题与机制：** 前馈 4D 高斯重建易产生表面不连贯与高频模糊。GeoHead 用三维基础模型深度先验约束高斯朝向、尺度和透明度；ObsRec 在可靠对应处复用源图像，并用门控残差保留不可靠区域的基础渲染。
- **实验与价值：** nuScenes 新视角合成 PSNR 为 25.705 dB，作者报告比最强前馈基线高 1.72 dB；零样本 Waymo 为 24.660 dB。几何过滤使源观测复用更可控，可用于驾驶场景重建研究。
- **局限／跟进：** 所用运动模型依赖 3D 框和恒速假设，难覆盖行人非刚体运动与复杂加速；渲染指标不能直接证明驾驶安全。

## 机器人／具身智能

### [PrintTac: Reproducible Tactile Fingertips for Scalable Robot Learning](https://arxiv.org/abs/2612.39576)

- **作者／时间：** Haoran Qin、Yunzhi Wu、Minghui Lin、Shu Wang、Anpei Chen；2026-12-23 UTC，v1。
- **问题与机制：** 触觉硬件成本和不同传感器的域差阻碍数据复用。该指尖以 3D 打印柔性结构和磁传感器替代手工浇铸结构，配合手持 UMI 采集示范，将磁信号送入扩散策略。
- **实验与价值：** 作者称材料成本低于 35 美元；跨传感器零样本法向力 MAE 为 0.705 N。每任务 10 次的实验中，插头插入从纯视觉 40% 提升至视觉加触觉 90%，擦白板从 30% 至 90%。较一致的低价硬件有利于规模化采集。
- **局限／跟进：** 样本量小；长期疲劳、磁干扰和不同打印工艺的迁移仍需评估。

### [MimicNow: Full-Coverage, Large-Scale Motion Tracking in Minutes via World-Model Curricula](https://arxiv.org/abs/2612.39768)

- **作者／时间：** Yen-Jen Wang、Shuying Deng、Haozhe Jiang、S. Shankar Sastry、Haozhi Qi、Pieter Abbeel；2026-12-23 UTC，v1。
- **问题与机制：** 全动作库中少量失败片段随随机种子变化，反复物理仿真筛选昂贵。世界模型快速筛库并用 Thompson 采样聚焦反复失败，碰撞几何屏障避免想象轨迹进入模型不可靠的近接触区域。
- **实验与价值：** 十次单 RTX 5090、各 15 分钟训练中，作者报告 BONES-SEED 的 129,514 片段仿真零失败，若干动作零样本迁移至 Unitree G1。报告的 78.4 倍 GPU 小时差异跨不同硬件，不能解释为同设备加速比。
- **局限／跟进：** 全覆盖仅针对指定动作库和仿真协议；实机只验证部分动作，跟踪精度、硬件成本与安全边界需继续比较。

### [VoxWAM: 4D Semantic Occupancy Fields for World-Action Manipulation from Multi-View RGB](https://arxiv.org/abs/2612.40194)

- **作者／时间：** Tianyi Yan、Zijun Wang、Dubing Chen 等；2026-12-24 UTC，v1。
- **问题与机制：** 视频预测容易消耗容量拟合外观，点轨迹又难监督被移开的空闲空间。方法从多视角 RGB 构建 2 cm 三维语义占据场，同时监督固定位置状态变化与物体位移；动作条件 4D 模型以机器人扫掠体积作为条件，策略读取占据和感知特征。
- **实验与价值：** 作者使用 RoboTwin、LIBERO 和覆盖五种机器人形态的数据，策略为 0.8B 参数。该表示让空闲区域与遮挡后暴露的结构进入状态，适合研究接触和跨形态预测。
- **局限／跟进：** 数据和任务设置主要为仿真；应核对真实传感器标定、动态接触预测和实机迁移，不能把模型规模等同于任务成功率。

## 交叉方向：导航与多机器人

### [SPM-Nav: Persistent Space--Portal Memory for Zero-Shot Object Navigation](https://arxiv.org/abs/2612.39390)

- **作者／时间：** Yi Liu、Hongda Zhang、Zhongxue Gan、Chun Ouyang；2026-12-23 UTC，v1。
- **问题与机制：** 长时搜索中不同视角的正负证据和进度容易碎片化。Space 保存房间级语义、目标证据和搜索历史，Portal 保存经穿行确认的区域连接；自适应搜索按区域状态分配检查预算，由预训练 PointNav 执行目标。
- **实验与价值：** Habitat 中 HM3D-v1、HM3D-v2、MP3D 成功率分别为 70.6%、83.8%、55.7%；显式记住已搜索区域有助于减少重复探索。
- **局限／跟进：** HM3D-v2 路径效率 SPL 为 37.6%，低于部分对照；需验证真实环境中区域分割和门户识别错误。

### [NeuROAM: A Dataset for Large-Scale, Heterogeneous, Multi-Robot SLAM with Real Communication Measurements](https://arxiv.org/abs/2612.40204)

- **作者／时间：** Aniket Gupta、Zihao Dong、Ajinkya Bhandare 等；Northeastern University；2026-12-24 UTC，v1。
- **问题与机制：** 协同 SLAM 同时受跨楼层相似外观、异构视角和间歇通信影响。数据集同步记录五台机器人相机、激光、惯导及实测链路，以共同坐标真值和人工核验重访分离局部定位、关联及通信问题。
- **实验与价值：** 数据含 67 序列、3.95 小时、12.7 km 和 28 次电梯；八个单机系统均不能可靠跟踪全部完整跨层路线，两个协同系统即使理想通信也因跨楼层错误闭环造成地图变形。实测链路回放进一步减少机器人间重访检测。
- **局限／跟进：** 数据来自单一校园和有限机器人、链路条件；应测试其他建筑、天气及主动通信策略。

## 趋势

本期从占据场、区域搜索记忆到跨机器人链路测量，研究重心正在从单帧预测延伸到可维护、可执行的长期状态。硬件和世界模型分别尝试降低触觉数据采集与动作训练成本；跨设备、跨场景和闭环实机仍是关键验证缺口。
