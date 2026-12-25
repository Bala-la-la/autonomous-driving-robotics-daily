# 自动驾驶、机器人与开源趋势日报

## 最新一期｜2026-12-26

- [arXiv 独立报告](reports/2026-12-26/arxiv.md)
- [GitHub Trending 独立报告](reports/2026-12-26/github-trending.md)
- [分类趋势总结](CATEGORY_SUMMARY.md)

以下直接展示本期两份报告正文。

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

---

# GitHub Trending 开源趋势晨报｜2026-12-26

## 口径

以下数字是 [jastfan 第三方 Trending 汇总](https://github.com/jastfan/github-trending) 所展示的 **2026-12-25 日榜快照**：总星数为该快照值，增量为榜单标注的当日增长，并非本次实时 API 读数，也不保证严格滚动 24 小时。项目用途与语言来自榜单描述；走红原因均为推断，星数增长本身不能证明项目质量或排除异常行为。

### [google-gemini/demolab](https://github.com/google-gemini/demolab)

- **快照：** 10,047 stars，日增 882；JavaScript／Agent Skills。收集用于制作和复现 Gemini 演示的技能、提示词及脚本。
- **推断与适合人群：** 可复用演示流程可能吸引模型应用开发者；适合构建或复现多模态演示的团队。需检查对具体模型和工具的依赖。

### [alibaba/open-code-review](https://github.com/alibaba/open-code-review)

- **快照：** 61,195 stars，日增 455；Go／代码审查。项目描述为结合确定性流水线、规则与 LLM agent 的代码审查工具，支持行级评论和兼容接口。
- **推断与适合人群：** 规则与模型组合回应自动审查的精度和覆盖需求；适合维护多语言代码库的工程团队，采用前应评估误报与数据外发。

### [mlflow/mlflow](https://github.com/mlflow/mlflow)

- **快照：** 30,241 stars，日增 95；Python／AI 工程平台。提供模型和 agent 应用的调试、评估、监控及优化能力。
- **推断与适合人群：** 团队从演示走向生产后需要可观察性和评估，可能带来持续关注；适合管理模型实验与生产应用的团队。

### [BerriAI/litellm](https://github.com/BerriAI/litellm)

- **快照：** 66,000 stars，日增 267；Python／模型网关。项目提供统一模型 API、成本跟踪、负载均衡、日志和防护功能。
- **推断与适合人群：** 多模型接入与成本治理需求可能推动采用；适合维护多个模型供应商的应用与平台团队。不同提供商的兼容性仍需测试。

### [googlecolab/google-colab-cli](https://github.com/googlecolab/google-colab-cli)

- **快照：** 5,121 stars，日增 111；Python／开发工具。CLI 用于与 Google Colab 运行时交互。
- **推断与适合人群：** 命令行工作流与远端算力结合可能吸引开发者；适合已有 Colab 工作流且希望脚本化操作的研究者。

### [nv-tlabs/kimodo](https://github.com/nv-tlabs/kimodo)

- **快照：** 4,814 stars，日增 30；Python／动作生成。项目提供面向高质量人类及人形动作生成的运动学动作扩散模型实现。
- **推断与适合人群：** 动作生成与人形机器人数据需求可能贡献关注；适合动作合成、动画和机器人研究者，需单独检查数据许可和实机可执行性。

### [thesysdev/openui](https://github.com/thesysdev/openui)

- **快照：** 25,799 stars，日增 301；TypeScript／生成式界面。项目描述为生成式 UI 的开放标准。
- **推断与适合人群：** agent 输出从文本扩展到交互界面的需求可能推动关注；适合探索动态界面协议的前端与 AI 应用开发者。

## 趋势与社区偏好

本期可观察到 agent 的开发链条继续扩展：演示资产、代码审查、统一模型网关和评估监控都获得关注；生成式界面及动作生成则把输出扩展到交互和物理动作。以上是对榜单结构的解释，并不能证明每个项目的涨星由这些原因造成。

## 历史归档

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
