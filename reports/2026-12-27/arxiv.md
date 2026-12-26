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
