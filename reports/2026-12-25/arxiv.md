# arXiv 自动驾驶、机器人与具身智能晨报｜2026-12-25

## 日期与证据口径

截至北京时间 2026-12-25 早间，以下论文均为 **2026-12-23 UTC 提交的 v1**，并非 12 月 25 日投稿；依据 [arXiv cs.RO 原始 Atom 清单](https://export.arxiv.org/api/query?search_query=cat%3Acs.RO&sortBy=submittedDate&sortOrder=descending&max_results=60) 与作者摘要整理。实验数字为作者报告；机构未核实时不推测。

## 自动驾驶

### [AutoSandbox: Driving Logs as Sandboxes for Efficient Reinforcement Learning of End-to-End Driving](https://arxiv.org/abs/2612.38555)

- **作者／时间：** Zhidong Wang、Qihang Huang、Yangang Ren、Zirui Li、Zhan Chen、Han Yu、Chen Lv；2026-12-23 UTC，v1。
- **问题与机制：** 模仿驾驶日志存在分布偏移和专家错误，而大规模闭环强化学习昂贵。方法把标注日志编译为含响应式交通、可验证奖励和可重置状态的任务，在特征空间渲染观测；DMR-PPO 从关键时刻之前重启，并只将特权标注交给 critic，作者还给出重启偏差界。
- **实验与价值：** Bench2Drive 上，从预训练纯感知骨干开始、不使用模仿训练的策略在 24 GPU 小时内达到 75.9% 成功率和 90.4 驾驶分；TransFuser++ 经 RL 后训练由 84.2 提升至 89.8。案例显示策略可避免部分专家错误，展示日志从模仿样本变成闭环训练环境的潜力。
- **局限／跟进：** 指标来自仿真与作者特定设置；需检查日志标注和环境构建成本、交通行为保真度及真实道路迁移。

### [CPS-Aware Robustness Evaluation of Camera Perception in Autonomous Driving](https://arxiv.org/abs/2612.39590)

- **作者／时间：** Cheng Chen、Xiangwei Zhou、Xugui Zhou；2026-12-23 UTC，v1。
- **问题与机制：** 感知误差对规划控制的影响随方向、距离和环境变化，单一平均精度可能掩盖风险。论文按距离区间、带符号距离偏差、车道预测时域及天气与攻击交互残差，比较交通标志、前车距离和车道预测在不同攻击及四类防御下的表现。
- **实验与价值：** 真实驾驶数据和天气可控仿真中，APGD 下近距离距离 MAE 为整体值 3.7 倍；雾与 APGD 或 CAP 联合造成的距离误差超过相加基线，预处理或恢复还可能引入系统偏差。价值是为下游控制测试定位残余误差，而非只报告防御平均增益。
- **局限／跟进：** 该研究以所选任务与攻击为范围，摘要未证明闭环安全收益；需验证控制器、其他传感器及真实天气中的影响。

## 机器人／具身智能

### [Belief in Hand: Purely Tactile Object Reorientation from Unknown Initial Poses](https://arxiv.org/abs/2612.39744)

- **作者／时间：** Lennart Röstel、Johannes Pitz、Leon Sievers、Berthold Bäuml；2026-12-23 UTC，v1。
- **问题与机制：** 未知初始物体姿态时，仅靠关节位置和力矩完成手内重定向。系统联合训练学习型粒子滤波状态估计器和以完整粒子信念为条件的强化学习策略；离策略 actor-critic 利用特权信息，flow-matching 粒子滤波器使用单步目标。策略从任务奖励中学会主动寻找可消歧接触。
- **实验与价值：** 作者报告仿真成功率 92%，零样本迁移到力矩控制人形手机器人后在挑战物体上达到 76%–95%。它把估计不确定性直接交给动作策略，使主动触摸成为任务行为。
- **局限／跟进：** 需查明物体数量、试验次数、掉落处理与硬件标定；零样本迁移不代表任意形状都可泛化。

### [TacSpace: Kinematic Hand-Cloud Querying with Spatial Tactile-Geometric Fusion for Contact-Rich Dexterous Manipulation](https://arxiv.org/abs/2612.39639)

- **作者／时间：** Xingting Li、Yifan Han、Yue Yuan、Wei Hou、Han Liu、Congsheng Xu、Chuqiao Lyu、Shoujie Li、Wenbo Ding；2026-12-23 UTC，v1。
- **问题与机制：** 单视角遮挡与全局融合难以对应指尖力和局部物体表面。TacSpace 通过正运动学把手表面采样到基座坐标系中的 RGB-D 场景云及三轴触觉云，以手部锚点查询局部视觉触觉特征，再经门控残差注入 flow-matching 动作生成，并结合语言与机器人状态。
- **实验与价值：** 六项真实接触任务中，多任务策略平均成功率 77.8%，比最强基线高 13.4 个百分点；作者还报告零样本和少样本分布外变化及消融结果。空间对齐使接触信号能服务于具体手指附近的几何决策。
- **局限／跟进：** 需核验触觉硬件依赖、跨手型和传感器标定误差，平均成功率不能替代逐任务失败分析。

### [OpenXNav: A Generalist Physical Agent for Any Open-World Navigation](https://arxiv.org/abs/2612.39195)

- **作者／时间：** Han Zheng、Zhe Chen、Yijian Li、Guli Zhang、Kaixuan Wang、Xiaozhi Chen、Shaojie Shen、Ming Yang、Tong Qin；2026-12-23 UTC，v1。
- **问题与机制：** 开放环境导航任务难以预先枚举。系统以全景图像与位姿历史为上下文，让基础模型选择需要的信息，查询数字地图并通过像素目标引导运动，无需预设任务类别或显式子任务分解。
- **实验与价值：** 16 次实地试验共 5.270 公里，包括日图夜行、自读场地图、楼梯与电梯、公交及 1.723 公里室内外送餐。展示语义泛化与数字工具、物理控制接口的组合。
- **局限／跟进：** 作者对通用性的表述超出有限场地证据；摘要未给逐项成功率、干预次数和人群安全数据，需查成本、延迟和失败恢复。

## 交叉方向：多智能体与空间感知

### [Symmetry Need Not Be Broken: Cyclic Precedence in Decentralized Multi-Agent Planning](https://arxiv.org/abs/2612.38773)

- **作者／时间：** Zhihao Lin、Anh-Tu Nguyen、Hui Zhang、Yoshinobu Kawahara；2026-12-23 UTC，v1。
- **问题与机制：** 无信号路口的对称冲突通常靠车级优先级打破对称。作者改为对每个冲突点确定先后，允许形成循环优先关系；同层级的分布式 level-k 规划器以安全锚定的 level-0 预测该循环。
- **实验与价值：** 作者报告八车对称起点无碰撞、通信或平局打破通过；强制全局顺序造成 45%–91% 更多延迟。在七个真实路口的连续交通及 CARLA 闭环中，所有运行无碰撞或锁死且通行量高于 SUMO 路口规则。该结果提示局部冲突点顺序与全局车辆排序并不等价。
- **局限／跟进：** 结果依赖所设模型和实验场景；需检查感知误差、非合作驾驶者、通信缺失以外的不确定性及真实道路验证。

### [ReDO: Radar Ego-Velocity Estimation by Learning and Refining Doppler Evidence](https://arxiv.org/abs/2612.39250)

- **作者／时间：** Tingwei Chen、Yingqi Wang、Min Xu；2026-12-23 UTC，v1。
- **问题与机制：** 单芯片毫米波雷达自速度估计受角度分辨率和多普勒混叠制约，端到端网络跨硬件泛化也困难。ReDO 保留精确几何，只学习频谱各单元的可信证据；无参数脊线投票层产生包含混叠的速度后验，再反投影细化航向并分离泄漏。
- **实验与价值：** Radarize、IQ-1M 和 ColoRadar 上，作者报告相对最优已发表学习基线，中位误差降低 19%–50%，参数少 340–410 倍；八组冻结权重跨数据集迁移中七组取得学习方法最低中位误差。适用于移动机器人与车辆里程计输入的轻量跨设备研究。
- **局限／跟进：** 跨雷达仍需目标设备标定几何；需检查动态物体密集、极端速度和完整里程计漂移。

## 趋势观察

驾驶研究把日志转化为可重置闭环环境，同时把感知残差按控制相关条件拆解；机器人操作则将不确定性和局部接触几何显式接入策略。导航从持久物理接口扩展到开放场景工具使用，移动自治的共通挑战仍是真机可靠性、条件变化和失败恢复。
