# 自动驾驶、机器人与开源趋势日报

## 最新一期｜2026-12-24

- [arXiv 独立报告](reports/2026-12-24/arxiv.md)
- [GitHub Trending 独立报告](reports/2026-12-24/github-trending.md)
- [分类趋势总结](CATEGORY_SUMMARY.md)

以下直接展示本期两份报告正文。

# arXiv 自动驾驶、机器人与具身智能晨报｜2026-12-24

## 日期与证据口径

检索截至北京时间 2026-12-24 早间。以下均为 **2026-12-22 UTC 提交的 v1**，不是 12 月 24 日新投稿；依据 [arXiv cs.RO 原始 Atom 清单](https://export.arxiv.org/api/query?search_query=cat%3Acs.RO&sortBy=submittedDate&sortOrder=descending&max_results=60) 的作者摘要整理。实验数字均为作者报告，机构未核实的不猜测。

## 自动驾驶

### [Frontier Models are Strong Closed-Loop Drivers](https://arxiv.org/abs/2612.37685)

- **作者／时间：** Liangyu Zhong、Joachim Sicking、Yi Wang、Fabian Hueger、Hanno Gottschalk；2026-12-22 UTC，v1。
- **问题、创新与机制：** 通用视觉语言模型未经驾驶微调能否闭环驾驶？作者用自然语言接口把视觉与导航指令转成目标速度和几何路径，以独立驾驶 agent 而非专用驾驶架构评估；并以反事实轨迹分析纵向决策。
- **实验与价值：** CARLA 的 Bench2Drive、Fail2Drive 上，作者称通用模型与专用 SimLingo 的闭环表现相当，对新场景和相机配置变化更稳健；碰撞规避优势主要来自纵向决策，但在障碍和路口容易久等。摘要无具体指标。显式驾驶指令和参与者感知推理有所改善。
- **局限／跟进：** 仿真结论不能直接推及道路；需核对推理延迟、算力、干预率及保守等待与碰撞之间的权衡。

### [CooperTrace: Cooperative Multi-Modal End-to-End Motion Prediction via V2X Communication](https://arxiv.org/abs/2612.37560)

- **作者／时间：** Bo Wu、Dylan Wong、Jerry Li、Jiachen Li、Hang Qiu；2026-12-22 UTC，v1。
- **问题、创新与机制：** 多车协作预测如何兼顾多模态、定位历史和通信限制？每个参与方融合激光雷达与相机，通过注意力聚合其他车的特征，并用跟踪器生成的协作历史训练预测器；统一评价协议将漏检对象计入。
- **实验与价值：** 仿真及真实协作数据中，作者报告相对所比方法最高降低 67% 的 minADE@5s、提高 173% MOTA；每伙伴每帧特征从 18 MB 压至 13.5 KB 时 BEV 检测 mAP 下降 1.5 点，并测试传感器退化和延迟。价值在于将漏检与通信成本纳入联合评价。
- **局限／跟进：** 最优数字依赖基线和设置；需核验真实网络丢包、标定误差、多车规模和闭环驾驶收益。

## 机器人／具身智能

### [Keep-In-Touch (KIT): Preserving Task-Critical Contact in Humanoid Loco-Manipulation Using Generated Human Video](https://arxiv.org/abs/2612.37691)

- **作者／时间：** Hojune Kim、Vishal Subbiah、Kota Kondo、Evonne Johnson、Timothy Chen、Mac Schwager；2026-12-22 UTC，v1。
- **问题、创新与机制：** 生成视频经三维重建和动作重定向后容易丢失抓握接触。KIT 显式表示人体与物体、地面的接触时间和位置，以同一接触信息约束人体重建、灵巧手重定向及可微机器人／多物体世界模型中的策略学习。
- **实验与价值：** 三项多物体任务各用一段生成视频，成功率 83.8%–92.5%，并在 Unitree G1 展示；行李箱任务两种参考均达到 98.1% 送达率，但复现示范抓握分别为 92.5% 与 17.2%。消融去掉接触监督后均下降。接触保真可揭露单纯任务成功率掩盖的问题。
- **局限／跟进：** 真机展示不等同于大规模真机成功率；应核验视频生成失败率、接触估计误差、硬件安全与跨物体泛化。

### [PER: Learning Active Perception for Bimanual Manipulation via Role and Viewpoint Prediction](https://arxiv.org/abs/2612.37531)

- **作者／时间：** Wenjiang Xu、Yanan Hao、Pengfei Yi、Yingjie Ma、Wanting Li；2026-12-22 UTC，v1。
- **问题、创新与机制：** 双臂操作中远处头部相机分辨率不足，腕部相机又可能遮挡。PER 的感知专家预测每只手的操作／观察角色及相对操作夹爪的五维视点；动作专家以这些逐步预测为条件联合生成双臂轨迹，必要时允许双臂共同操作。
- **实验与价值：** 作者报告仿真及真实实验的平均成功率均为所比较方法最高，角色和视点消融支持设计；摘要未提供可核对的具体数值。其价值是把观察动作纳入操作策略而非固定相机位置。
- **局限／跟进：** 观察臂占用可能妨碍协作；需检查任务分布、腕部碰撞、视点延迟和更复杂遮挡。

### [ForceSteer: Force-Guided Noise and Compliance Steering for Real-World VLA Reinforcement Learning](https://arxiv.org/abs/2612.37085)

- **作者／时间：** Yuxuan Xiao、Changtong Chen、Yao Li 等；2026-12-22 UTC，v1。
- **问题、创新与机制：** 视觉引导的动作噪声探索难以感知细微接触，低频动作块也难实时响应力变化。ForceSteer 把近期力／力矩与视觉、本体状态共同用于动作噪声初始化，将高维噪声自回归分块，并用高频力反馈调整柔顺控制；奖励惩罚过大或波动的力及突变动作。
- **实验与价值：** 多项真实接触操作中作者报告成功率优于对照且装配峰值作用力更低；摘要未给量化数值。其创新是同时作用于探索、奖励与执行时的接触反馈。
- **局限／跟进：** 需核查传感器校准、采样成本、力阈值和跨硬件迁移，低峰值也不自动保证安全。

## 交叉方向：感知与长期地图

### [MORSE: Moving-Object Segmentation and Metric Localization via Radar-Visual Bundle Adjustment](https://arxiv.org/abs/2612.37628)

- **作者／时间：** Astik Srivastava、Avinash Sharma、Madhava Krishna；2026-12-22 UTC，v1。
- **问题、创新与机制：** 光照退化、雨雾及运动物体会干扰定位和建图。实时流水线联合雷达、双目及可选 IMU；用雷达多普勒独立估计自车度量速度，依次估计自车和物体速度，并利用速度约束在线修正双目尺度标定误差。
- **实验与价值：** 四个涵盖公路、城市、山区及昼夜雨天的数据集上，作者报告高速定位误差较双目 ORB-SLAM3 降低 3.7 倍，夜间较双目惯性 ORB-SLAM3 降低 17 倍；高速 120–200 米处 84% 的运动物体速度估计正确。展示了雷达速度对尺度和动态场景的双重价值。
- **局限／跟进：** 数字对应不同数据集和基线，不可相互直接比较；需核查雷达稀疏、多径、同步误差及端到端延迟。

### [Certified Evidence Reuse for 3D Scene Memory Under SLAM Pose Revisions](https://arxiv.org/abs/2612.36775)

- **作者／时间：** Mohamed Gallai、Azaz-Ur-Rehman Nasir、Anwar Elhadad；2026-12-22 UTC，v1。
- **问题、创新与机制：** 位姿修订后，裁剪过的 log-odds 累积不可直接逆运算，全量重放又很贵。方法在固定表面几何下，用八角投影边界与按需多半径深度摘要认证区域—关键帧贡献是否不变，仅重算其余部分后重放裁剪历史；认证依赖评分器的保守数值包络，条件不满足就重算。
- **实验与价值：** 50,000 次对抗试验中跳过的 42,823 项贡献与全重放完全一致；TUM RGB-D 和适配 ETH3D 实验未见贡献差异。十种稠密 TUM 配置合计维护时间较优化全重放少 42.17%。这为地图修订提供有条件的精确复用。
- **局限／跟进：** 证明条件包含固定几何和实现相关的保守边界；不是对任意动态地图的无条件保证。应测试几何更新、长时间位姿变化与实际部署成本。

## 趋势总结

- 驾驶评价正在把行为与协作细节纳入闭环：通用模型的久等和 V2X 的漏检、压缩损失都不能由单一精度概括。
- 操作策略把接触、主动视点和力反馈变成显式接口，展示任务成功之外可追踪的物理过程。
- 感知和长期地图均重视证据可靠性：雷达补足视觉退化，带条件的贡献认证则减少位姿修订后的重复计算。

---

# GitHub Trending 开源趋势晨报｜2026-12-24

## 日期与口径

以下数字来自 [Trendoday 对 GitHub Trending 日榜的第三方快照](https://trendoday.com/github/trending/daily)，更新时间 **2026-12-23 17:43 UTC**（北京时间 12 月 24 日 01:43）。星数为该快照总量，并非此刻实时值；增量是页面标注的 today，部分经四舍五入，不与不同时间的总星数相减。用途依据页面项目描述，走红原因均为推测；榜单无法证明真实用户增长或排除所有异常行为。

### [NVIDIA/NOCA](https://github.com/NVIDIA/NOCA)

- **快照：** 10,704 stars，今日约 +3,000；Python，computer-use agent。
- **用途：** 为隔离目标机器上的桌面、浏览器和终端工作流提供 agent 与 CLI。
- **走红推测／适合：** 隔离执行与通用操作结合可能契合 agent 实验需求；适合研究计算机操作和执行环境的团队。

### [google/GNM](https://github.com/google/GNM)

- **快照：** 8,856 stars，今日约 +1,100；Python，人体建模与感知。
- **用途：** 参数化人体模型和感知技术的开放生态，首项为 GNM Head。
- **走红推测／适合：** 可组合的人体表示可能吸引视觉与动画社区；适合人体感知、数字人和具身交互研究者。

### [deepseek-ai/3FS](https://github.com/deepseek-ai/3FS)

- **快照：** 12,464 stars，今日 +494；C++，分布式存储。
- **用途：** 面向 AI 训练及推理负载的高性能分布式文件系统。
- **走红推测／适合：** 大规模模型的数据吞吐需求可能推动关注；适合训练平台和基础设施工程师。

### [google/skills](https://github.com/google/skills)

- **快照：** 27,070 stars，今日 +430；Python，agent skills。
- **用途：** 提供面向 Google 产品与技术的 Agent Skills。
- **走红推测／适合：** 可复用任务能力的封装与现有产品结合可能降低集成成本；适合构建支持 skills 的开发助手的团队。

### [NVIDIA/garak](https://github.com/NVIDIA/garak)

- **快照：** 12,842 stars，今日 +508；Python，模型安全测试。
- **用途：** 扫描大语言模型的潜在漏洞。
- **走红推测／适合：** 模型上线前的系统性测试需求可能增加关注；适合模型评估与安全工程团队。

### [alibaba/open-code-review](https://github.com/alibaba/open-code-review)

- **快照：** 60,285 stars，今日 +419；Go，代码审查。
- **用途：** 结合确定性流水线和 LLM agent 的多语言代码审查，并支持行级评论。
- **走红推测／适合：** 规则与模型混合可能更容易接入现有审查流程；适合维护多语言仓库的工程团队。

### [fastrepl/anarlog](https://github.com/fastrepl/anarlog)

- **快照：** 13,693 stars，今日 +648；Rust，本地优先生产力。
- **用途：** 本地优先 AI 会议笔记，页面列出本地 SQLite、用户自带密钥和无需会议机器人。
- **走红推测／适合：** 隐私与避免会议机器人可能符合团队工作流；适合希望控制会议记录存储的使用者。

### [earendil-works/pi](https://github.com/earendil-works/pi)

- **快照：** 128,882 stars，今日 +534；TypeScript，agent 开发工具。
- **用途：** 提供统一模型 API、agent 循环、终端界面和编码 agent CLI。
- **走红推测／适合：** 多模型接口与终端工作流可组合可能促进采用；适合搭建自定义编码 agent 的开发者。

## 技术趋势与社区偏好

榜单同时出现隔离执行、可安装技能、模型安全与代码审查，反映社区关注 agent 从能力封装到运行和评估的工具链；AI 基础设施、人体感知与本地优先笔记则说明高增长并不局限于编码助手。因榜单仅是单时点样本，这些判断是观察与推断，不能代表全部开源社区。

## 历史归档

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
