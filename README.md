# 自动驾驶、机器人与开源趋势日报

## 最新一期｜2026-12-27

- [arXiv 独立报告](reports/2026-12-27/arxiv.md)
- [GitHub Trending 独立报告](reports/2026-12-27/github-trending.md)
- [分类趋势总结](CATEGORY_SUMMARY.md)

以下直接展示本期两份报告正文。

# arXiv 自动驾驶、机器人与具身智能晨报｜2026-12-27

## 日期与证据口径

本期回溯 **2026-12-22—24 UTC 提交的 v1**，不是 12 月 27 日新投稿；逐篇以 arXiv 摘要和提交记录核验，实验数字为作者报告，预印本尚待独立复现。

## 自动驾驶

### [Self-Evolving Agentic Verification of Driving VLAs via Action-Level Prior Corrections](https://arxiv.org/abs/2612.41273)

- **作者／时间：** Jiho Choi、Vijay Kumar BG、Sparsh Garg、Hyunjung Shim、Manmohan Chandraker、Abhishek Aich；2026-12-24 UTC，v1。
- **问题与机制：** 闭环模拟预算有限，而不同交通条件的失败率不能直接互相复制。TestDrive 让语言模型给每个条件独立生成先验，从实际驾驶结果学习动作级先验修正；单次验证中主动选择信息量高的实验，跨会话复用修正而非原始失败率。
- **实验与价值：** 在 B2D-VerQA-192 和 CVC-VerQA-50、SimLingo 和 ORION 上，每次 144 次模拟请求时比最强基线高 2.6—6.2 个百分点；跨会话在新条件的初始准确率分别提高 9.2 和 16.8 个百分点。适合研究如何把历史验证经验用于新场景。
- **局限／跟进：** 结果来自模拟和两种固定策略；需验证真实道路、不同策略版本及先验修正迁移失效时的检测。

### [Inferring counterfactual traffic worlds under heterogeneous driving styles: A diverse interactive world model](https://arxiv.org/abs/2612.40652)

- **作者／时间：** Jipu Li、Shan Tian、Marco Diana、Ye Li、Helai Huang、Zhongbin Luo；2026-12-24 UTC，v1。
- **问题与机制：** 生成式驾驶模拟常忽略其他车辆对干预的反应与持续的驾驶风格差异。DIWM 从同一场景状态并行递推事实和反事实世界；双路径时空交互网络分解常规运动和干预响应，再由风格标签调制控制，反馈给后续多车状态。
- **实验与价值：** Waymo Open Motion Dataset 上作者报告物理有效的风格多样性超过三倍；风格多样交通在闭环测试中发现的制动规划缺陷为同质模拟的 1.7—2.9 倍。该方法把互动多样性与可发现的规划缺陷联系起来。
- **局限／跟进：** 反事实本身缺少真实观测，模拟中的缺陷增量并不直接等于真实道路安全收益；需检验不同数据域、驾驶风格假设和真实事故场景。

## 机器人／具身智能

### [PPATO: Whole-Body Trajectory Optimization with a Tracking-Policy Prior for Humanoid-Object Interaction](https://arxiv.org/abs/2612.41247)

- **作者／时间：** Wenxuan Ma、Jens Beißwenger、Anna Manasyan、Georg Martius、Wieland Brendel；2026-12-24 UTC，v1。
- **问题与机制：** 含物体的人体全身动作重定向必须同时维持平衡和物体轨迹，搜索空间很大。PPATO 把通用运动跟踪策略引入轨迹优化循环，提供全身运动先验，让求解器集中处理物体交互。
- **实验与价值：** 在 OMOMO 上重定向成功率 87.2%，物体跟踪误差约为最强基线的一半；每轮采样减半、速度提高 1.4 倍。以生成动作训练的多片段搬箱策略仿真成功率 89.1%。它为规模化生成物理一致的全身操作数据提供路径。
- **局限／跟进：** 报告的搬箱结果为仿真；需检验真机接触误差、不同质量物体及对跟踪策略先验的依赖。

### [YanLing: Contact-Centric Humanoid Skill Learning from Language and Human Demonstrations](https://arxiv.org/abs/2612.41243)

- **作者／时间：** Minghua Liu、Bingqing Zhao、Han Yu、Yuchen Huang、Yifan Wang、LingTak Chung 等；2026-12-24 UTC，v1。
- **问题与机制：** 人体示范难以直接迁移到不同布局和机器人身体。YanLing 用机器人与可动表面的接触表达交互，指导灵巧重定向、布局搜索与轨迹细化，并为物体条件控制提供目标，同一示范可支持多种接近方式。
- **实验与价值：** GRAB 的 47 类物体中，受引导桌面重放成功 153/181（84.5%）；400 个布局请求生成 325 条通过独立自由底座重放的动作示范，为直接命令迁移的 6.5 倍。Unitree G1 实机展示开冰箱、取罐和丢纸。
- **局限／跟进：** 实机展示不等于大规模成功率验证；接触估计、物体反馈误差和长时间磨损需进一步测试。

### [What Makes a Good Harness for Robot-Use Agents?](https://arxiv.org/abs/2612.38661)

- **作者／时间：** Hengyi Liu、Jiawei Gu、Linjie Li、Benlin Liu 等；华盛顿大学、西北大学及清华大学；2026-12-23 UTC，v1。
- **问题与机制：** 机器人环境在模型推理期间仍在变化，等待下一次模型调用可能错过控制时机。Robo-Pi 用持久 Python 工作区运行模型代码，让控制器在推理间隙读取传感器并修正动作；运动前结合深度图与标定检查碰撞，文本 skill 指导检查选择。
- **实验与价值：** 作者在 481 项 EFE Standard 核心任务上报告，高推理强度下成功率接近 Codex，每次输入 token 少 48.8%。该结果提示执行层的时间尺度与安全检查值得单独研究。
- **局限／跟进：** 主要评价依赖基准环境和指定模型；持续运行、无重置条件下的恢复能力及真实机器人表现仍需验证。

## 交叉方向：导航与三维空间

### [Anytime Spatio-Semantic 3D Grounding for Online Navigation](https://arxiv.org/abs/2612.38041)

- **作者／时间：** Andrew Jong、Omar Alama、Junyang Zhang、Lihong Jin 等；2026-12-22 UTC，v1。
- **问题与机制：** “不要从桥下飞”一类语言约束无法仅靠碰撞检测表达。Quarry 在持续更新的地图中维护可自修复的开放词汇特征场，并延迟确定实例 ID；CHORA 把空间关系计算成连续评分的 3D 体积，供传统规划器使用。
- **实验与价值：** 仓库环路经过三次位姿修正后，延迟分配实例使幽灵实例减少一半以上；仿真四旋翼与四足机器人同时避开禁区并抵达目标的次数接近最强基线三倍，并有真实四足机器人演示。明确的空间体积接口便于接入不同规划器。
- **局限／跟进：** 单次实机展示不能证明复杂环境的可靠性；需测试动态禁区、地图大幅漂移以及自然语言歧义。

## 趋势

驾驶研究把评估预算和多车反事实反应纳入闭环；机器人研究则通过运动先验、接触表达和快速反馈提升动作可执行性。空间语言转成可供规划器消费的三维约束，是连接语义推理与物理执行的共同方向；模拟优势仍需跨场景和真机复核。

# GitHub Trending 晨报｜2026-12-27

## 数据口径

下列总 star 与“今日”增量均为 [githubtrending.today 转录 GitHub Trending 日榜](https://githubtrending.today/)在 **2026-12-26 07:50 UTC** 的同一快照，并非 12 月 27 日实时数字；GitHub 未公开榜单排序公式。用途依据榜单项目描述，“可能走红原因”是编辑推断，不是项目方或用户调查结论。star 高不代表安全、质量或真实使用量。

### [google-gemini/demolab](https://github.com/google-gemini/demolab)

- **快照：** 10,361 stars，日增 870；JavaScript／模型演示与 Skills。
- **用途：** 收集构建和复现 Gemini 模型演示使用的 skills、提示词及脚本。
- **可能走红原因（推断）：** 可复用的演示材料降低开发者复现实验的成本。**适合：** 多模态应用原型和 Gemini 开发者。

### [alibaba/open-code-review](https://github.com/alibaba/open-code-review)

- **快照：** 61,389 stars，日增 469；Go／代码审查。
- **用途：** 将确定性规则流水线与 LLM agent 结合，提供多语言规则和行级审查意见。
- **可能走红原因（推断）：** 团队希望在自动审查中同时获得规则覆盖和上下文分析。**适合：** 维护多语言代码库、希望试点自动审查的工程团队。

### [mlflow/mlflow](https://github.com/mlflow/mlflow)

- **快照：** 30,413 stars，日增 69；Python／AI 工程平台。
- **用途：** 面向 agent、LLM 和机器学习模型的调试、评估、监控及优化。
- **可能走红原因（推断）：** agent 上线后的观测与评估需求提高了成熟平台的关注度。**适合：** 需要管理模型实验和生产质量的 ML 团队。

### [pydantic/monty](https://github.com/pydantic/monty)

- **快照：** 10,322 stars，日增 294；Rust／代码执行沙箱。
- **用途：** 为 AI 编写的代码提供 Python 沙箱。
- **可能走红原因（推断）：** agent 需要执行生成代码，隔离边界因而成为采用条件。**适合：** 构建代码执行工具的 agent 平台开发者；集成前应自行核对支持范围与威胁模型。

### [thesysdev/openui](https://github.com/thesysdev/openui)

- **快照：** 26,247 stars，日增 354；TypeScript／生成式界面。
- **用途：** 提供面向生成式 UI 的开放标准和工具。
- **可能走红原因（推断）：** 开发者希望将模型输出变成结构化、可交互界面。**适合：** 构建对话式产品和前端组件系统的团队。

### [BerriAI/litellm](https://github.com/BerriAI/litellm)

- **快照：** 66,118 stars，日增 271；Python／LLM 网关与基础设施。
- **用途：** 统一调用多个模型 API，并提供成本追踪、护栏、负载均衡和日志。
- **可能走红原因（推断）：** 多模型接入与集中治理能减少应用层的重复集成。**适合：** 维护多供应商 AI 应用的平台团队。

### [Gamer92000/echo-dot-assist](https://github.com/Gamer92000/echo-dot-assist)

- **快照：** 3,858 stars，日增 281；C／本地智能家居。
- **用途：** 将指定 Amazon Echo 设备接入 Home Assistant，保留设备麦克风处理和唤醒词引擎，通过 ESPHome 或 Wyoming 通信。
- **可能走红原因（推断）：** 闲置硬件复用与本地语音控制对智能家居爱好者有吸引力。**适合：** 熟悉设备兼容性和本地部署的 Home Assistant 用户。

## 趋势

榜单体现 agent 生态从模型演示扩展到代码审查、隔离执行、模型网关和界面；观测与治理工具同样受到关注。本地语音项目展示了社区对既有硬件再利用的兴趣。这是单次榜单观察，不能证明各领域长期增长或 star 的来源。

## 历史归档

- 2026-12-27：[arXiv](reports/2026-12-27/arxiv.md) · [GitHub Trending](reports/2026-12-27/github-trending.md)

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
