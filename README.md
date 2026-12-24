# 自动驾驶、机器人与开源趋势日报

## 最新一期｜2026-12-25

- [arXiv 独立报告](reports/2026-12-25/arxiv.md)
- [GitHub Trending 独立报告](reports/2026-12-25/github-trending.md)
- [分类趋势总结](CATEGORY_SUMMARY.md)

以下直接展示本期两份报告正文。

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

---

# GitHub Trending 开源趋势晨报｜2026-12-25

## 数据口径

截至北京时间 2026-12-25 早间，以下总星数和日增均为第三方 [Hotfork 2026-12-24 日榜快照](https://hotfork.space/) 所显示的近似总数和日榜增量，并非 GitHub 实时 API 或严格滚动 24 小时计数。项目用途依据榜单描述；走红原因均为推测，star 增长本身不能证明质量或排除异常。

### [NVIDIA/NOCA](https://github.com/NVIDIA/NOCA)

- **快照：** Python；约 11k stars，日榜 +2,957；计算机使用 Agent。
- **用途：** 面向隔离目标机器的桌面、浏览器和终端工作流 Agent 与 CLI。
- **走红原因（推测）：** 可执行的计算机操作和隔离环境契合 Agent 落地需求。
- **适合：** 研究桌面自动化和受控执行环境的开发者。

### [google/GNM](https://github.com/google/GNM)

- **快照：** Python；约 9.0k stars，日榜 +2,312；人体建模与感知。
- **用途：** 参数化人体模型和感知工具生态，首先提供 GNM Head。
- **走红原因（推测）：** 人体建模组件可用于视觉、动画与空间交互研究。
- **适合：** 视觉感知、数字人及三维研究人员。

### [NVIDIA/garak](https://github.com/NVIDIA/garak)

- **快照：** Python；约 13k stars，日榜 +1,025；模型安全。
- **用途：** 大语言模型漏洞扫描工具。
- **走红原因（推测）：** 团队将模型评估扩展至安全行为时需要可重复测试工具。
- **适合：** 模型评测、安全工程与 AI 平台团队。

### [fastrepl/anarlog](https://github.com/fastrepl/anarlog)

- **快照：** Rust；约 14k stars，日榜 +802；本地优先生产力。
- **用途：** 本地优先会议 AI 记事工具，榜单描述包括本地 SQLite 和自带模型密钥。
- **走红原因（推测）：** 用户重视会议数据控制和轻量工作流。
- **适合：** 需要自主管理会议资料的个人和团队。

### [deepseek-ai/3FS](https://github.com/deepseek-ai/3FS)

- **快照：** C++；约 13k stars，日榜 +568；分布式基础设施。
- **用途：** 面向 AI 训练与推理负载的高性能分布式文件系统。
- **走红原因（推测）：** 模型训练数据吞吐和共享存储成本受到持续关注。
- **适合：** 训练集群、存储系统和基础设施工程师。

### [earendil-works/pi](https://github.com/earendil-works/pi)

- **快照：** TypeScript；约 129k stars，日榜 +526；Agent 开发工具。
- **用途：** 提供统一 LLM API、Agent 循环、终端界面及编码 Agent CLI 的工具包。
- **走红原因（推测）：** 可组合的 Agent 运行组件有助于开发者定制工作流。
- **适合：** 构建或扩展编码 Agent 的工程师。

### [alibaba/open-code-review](https://github.com/alibaba/open-code-review)

- **快照：** Go；约 60k stars，日榜 +414；代码审查。
- **用途：** 将确定性规则流水线与 LLM Agent 结合，提供行级评论及多语言规则。
- **走红原因（推测）：** 团队希望把自动审查嵌入既有代码流程并保持规则可控。
- **适合：** 维护大型代码库和审查流水线的团队。

### [n8n-io/n8n](https://github.com/n8n-io/n8n)

- **快照：** TypeScript；约 215k stars，日榜 +139；工作流自动化。
- **用途：** 支持自托管或云端、可视化编排、自定义代码与 AI 能力的工作流平台；项目采用 fair-code，使用时应核对其许可。
- **走红原因（推测）：** 现成集成与可视化编排降低自动化接入成本。
- **适合：** 自动化工程师、运营团队和内部工具构建者。

## 社区趋势

榜单同时包含执行型 Agent、模型安全、可组合开发工具和训练存储，反映社区对实际交付路径的关注；本地会议记录与工作流编排体现数据控制和可接入性需求。榜单是发现样本，不能据此判断整个社区的使用规模或安全性。

---

## 历史归档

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
