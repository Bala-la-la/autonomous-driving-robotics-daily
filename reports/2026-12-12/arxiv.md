# arXiv 自动驾驶、机器人与具身智能晨报｜2026-12-12

## 日期与证据口径

检索截至北京时间 2026-12-12。arXiv 当日完整新批次尚不可索引，本期回溯精选 **2026-12-10 UTC** 发布的 v1；这不是 12-12 当天投稿。标题、作者、分类、日期、摘要和数字均由 [arXiv Atom API](https://export.arxiv.org/api/query)逐篇核验；机构未出现在 Atom 元数据中，故不猜测。

## 自动驾驶／移动自治

### [Multi-Objective Layout Optimization for Multi-Robot Coordination in Automated Warehouse](https://arxiv.org/abs/2612.17322)

- **作者／时间：** Yulun Zhang、Ren-jian Wang、Zixiang Jiang、Haopu Shang、Shishen Lin、Chao Qian；机构未披露；cs.RO/cs.AI/cs.NE，v1：2026-12-10。
- **问题、创新与机制：** 仓库布局常只最大化吞吐并固定货架数，忽略容量带来的土地成本与拥堵。论文将吞吐—容量改为 Pareto 前沿，用 Quality-Diversity 搜索布局，并用 MILP 约束布局双连通，使下游多机器人协调有冗余通路。
- **实验、价值与局限／跟进：** 作者报告在多种任务分布、协调算法和布局规模上优于普通多目标优化。价值在于将“地图设计”置于车队规划之前共同优化；摘要未给出真实仓库部署、调度变化下的重规划时间、故障车/临时封路或安全人机混行结果，宜单独验证。

## 机器人／具身智能

### [DexReach: GPU-Accelerated, Task-Driven Whole-Body Grasp and Contact-Aware Motion Generation with Online Safety Filtering](https://arxiv.org/abs/2612.17331)

- **作者／时间：** Clinton Enwerem、John S. Baras、Calin Belta；机构未披露；cs.RO/eess.SY/math.OC，v1：2026-12-10。
- **问题、创新与机制：** 只按“悬空手”选抓取会在机械臂 IK 后失去接触力、重力矩和无碰轨迹保证。DexReach 将 GPU signed-distance 闭合、IK、任务力矩 LP、带状 Gauss–Newton 联合力—运动优化和倾斜/障碍/力矩在线安全过滤复用到同一流水线。
- **实验、价值与局限／跟进：** 177 个物体、四种本体上，作者称相对解耦基线多完成 24–182% 转运；受扰双臂完成率 49.4%→65.4%，实机 26-DoF 双臂在 Orin NX 上端到端往返 54.2 ms。它把接触可行性纳入动作选择而非事后筛除；仍要审计触觉误报、摩擦估计错误、极端遮挡及安全过滤拒绝后的恢复行为。

### [PhysHow: Grounding Procedural Knowledge into Physical Experience](https://arxiv.org/abs/2612.17324)

- **作者／时间：** Jieneng Chen、Ruihong Shen、Chengxin Qian、Evans Han、Haowen Zhou、Sean Wu、Joshua B. Tenenbaum、Zhanpeng He、James Zou、Jiajun Wu；机构未披露；cs.RO/cs.AI，v1：2026-12-10。
- **问题、创新与机制：** 文字步骤缺少溢出、接触等物理后果，且没有软件测试般的自动验收。PhysHow 让 coding agent 从指南写出仿真场景、子目标/安全约束和交互规则，再依仿真诊断修改；“静止不得成功、闭环专家在采样场景均成功”构成 fail-to-pass 验证。
- **实验、价值与局限／跟进：** 论文称 500 个环境的物理有效率逾 90%，前沿 agent 策略最高仅 28.9%；训练后未见任务平均成功 25.0%→37.5%，试管插入实机两模型各 5/5。价值是把程序知识变成可回归测试的经验；仿真规则由 agent 生成的正确性、分布偏见与真机安全不能由闭环专家本身证明。

### [Generative Action Synthesis: Inferring Robot Actions from Kinematic Demonstrations](https://arxiv.org/abs/2612.17334)

- **作者／时间：** Elvis Hsieh、Wen-Han Hsieh、Zu Wang、Jiahe Pan、André Gonçalves Gomes、Xiaowen Qiu、Preston Culbertson、Zhenjia Xu；机构未披露；cs.RO，v1：2026-12-10。
- **问题、创新与机制：** 手套/外骨骼运动采集易扩展，却没有接触时真实执行的关节命令。GAS 从遥操作数据学习“命令目标—观测关节”的残差生成模型，以前后视觉和关节历史为条件，为纯运动学示范采样可执行 action label。
- **实验、价值与局限／跟进：** 作者展示跨训练分布的杯抓取、叠毛巾、旋盖、试管插入、拔 USB 和魔方等零样本动作，并称以合成标签训练的策略优于 state-as-action 和常量偏置。它可把廉价人体演示转为机器人数据；多解 residual 可能掩盖接触模式，需公开真实成功率、标注不确定度、跨手型和安全力界。

### [CanonMimic: A Canonical Interface for Zero-Shot Motion Tracking on Unseen Humanoids](https://arxiv.org/abs/2612.17317)

- **作者／时间：** Gaoxiang Zhao、Geng Chen、Lingjie Liu；机构未披露；cs.RO，v1：2026-12-10。
- **问题、创新与机制：** 跨人形本体失败不只因动力学不同，也因 action scale、坐标系和默认姿态等任意接口约定混入表征。CanonMimic 将观测、动作、身体描述映射到物理语义一致的 canonical interface，再结合程序化身体生成、形态条件策略和可微 world model 训练。
- **实验、价值与局限／跟进：** 在 16 个未见人形上，零样本跟踪成功率 94.4%，相对同训练身体的形态条件基线 69.9%。这为本体适配提供显式契约；真实执行器带宽、延迟、校准误差、跌倒恢复和人旁安全尚需真机证据。

## 交叉方向（3D／定位／长期自治）

### [ReMemSplat: Feed-Forward Long Sequence Streaming 3D Gaussian Splatting with Token Memory Retrieval](https://arxiv.org/abs/2612.17335)

- **作者／时间：** Honggyu An、Mungyeom Kim、Minkyeong Jeon、Jisang Han、Jaewoo Jung、Sunghwan Hong、Takuya Narihira、Kazumi Fukuda、Donghwan Shin、Yuki Mitsufuji、Seungryong Kim；机构未披露；cs.CV，v1：2026-12-10。
- **问题、创新与机制：** 流式 3DGS 在重叠区反复生成 Gaussian，会膨胀、积累错位并破坏旧视图。ReMemSplat 同时维护可渲染的空间 Gaussian memory 与 token memory：旧空间先渲染到当前视图，只在新/低质区初始化 query；token refiner 再回写受当前 chunk 影响的历史 token。
- **实验、价值与局限／跟进：** 作者在五个数据集上称优于离线与流式基线，可扩展到离线方法内存耗尽的序列并支持持续更新。对长期自治的价值是将“何处重建、何处沿用”变成显式状态；仍需测动态物体污染、回环重定位、内存上界、灾难性回写与地图版本回滚。

### [MAGE: Metric Agentic Geometry Estimation using Accidental Rulers](https://arxiv.org/abs/2612.17342)

- **作者／时间：** Guangzhao He、Linyi Jin、Pratul P. Srinivasan、Hadar Averbuch-Elor、Wei-Chiu Ma、George Kopanas、Noah Snavely、Aleksander Holynski、Jonathan T. Barron、Philipp Henzler、Dor Verbin；机构未披露；cs.CV，v1：2026-12-10。
- **问题、创新与机制：** 单目几何能恢复相对深度却缺绝对尺度，受限于合成或窄传感域数据。MAGE 让 agent 识别画面中的“偶然尺子”，检索其物理尺寸分布，以此将相对几何标定为米制尺度；由 230 万视频片段构建 10 万帧训练集。
- **实验、价值与局限／跟进：** 标准度量深度基准上平均 AbsRel 相对最佳基线降低 24.2%。可为移动机器人与驾驶感知补充开放世界尺度监督；检索尺寸的来源、物体实例误认、尺寸方差、网络不可用及隐私/版权边界都应纳入不确定性和失效回退。

## 趋势总结

- 本期的共同主线是把以往隐含在数据或后处理中的约束，变成运行接口：DexReach 的力/安全过滤、PhysHow 的 fail-to-pass 环境、GAS 的命令残差、CanonMimic 的跨本体坐标契约。
- 从仓库 Pareto 布局到 ReMemSplat 的可更新空间记忆，移动自治不再只优化单次路径或重建分数；应同时报告状态何时可重用、何时应重建、受扰后的恢复代价。
- MAGE 的 Internet 检索式尺度监督提升了开放世界覆盖，但也把来源可信度带入感知链；尺度置信区间和离线安全回退应与误差均值同报。

## 来源与异常

- [arXiv Atom API 查询](https://export.arxiv.org/api/query?search_query=cat%3Acs.RO%20OR%20cat%3Acs.CV%26sortBy%3DsubmittedDate%26sortOrder%3Ddescending%26max_results%3D80)。
- 当日完整批次尚不可索引，故明确回溯 2026-12-10 UTC，不将其表述为 12-12 新稿。
