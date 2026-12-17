# arXiv 自动驾驶、机器人与具身智能晨报｜2026-12-18

## 日期与证据口径

检索截至北京时间 2026-12-18。arXiv `cs.RO` 最新完整可索引批次为 **2026-12-16 UTC**；以下均为该日 v1，**不是 12-18 当天投稿**。标题、作者、时间、摘要与下列数字来自 [arXiv Atom API](https://export.arxiv.org/api/query?search_query=cat%3Acs.RO%26sortBy=submittedDate%26sortOrder=descending%26max_results=80) 的逐篇记录；未可靠取得机构信息，故不臆测单位。

## 自动驾驶／移动自治

### [Sampling-Based Motion Replanning for End-to-End Autonomous Driving](https://arxiv.org/abs/2612.26754)

- **作者／时间：** Yuhong Jiang、Junzhi Zhang、Shijie Zhao、Xinhan Li、Chengkun He、Ruihai Ma；cs.RO，v1：2026-12-16。
- **问题、创新与机制：** 端到端驾驶常在一次前向中回归／挑选轨迹，难以在执行前做连续控制细化。该方法不重训原规划器：以预测轨迹 warm start，在加速度和前轮转角上采样时间相关、对称扰动；用运动学自行车模型并行 rollout，以缓存场景特征的冻结神经评分器评价，保留每轮 MPPI 候选并与初始轨迹共同终选。
- **实验、关注价值、局限／跟进：** 在 NAVSIM-v1 全部 12,146 个 navtest 场景、12 个规划器上均有提升，DrivoR PDMS 从 94.65 到 95.27。它提供可插拔的连续动作后处理，但仍是离线 NAVSIM 与冻结 scorer；需报告实时预算、碰撞／违规分项、模型失配、候选是否钻 scorer 漏洞及真实车闭环结果。

## 机器人／具身智能

### [Cardea: Learning How Much Robot Policies Should Rely on Imagination](https://arxiv.org/abs/2612.27229)

- **作者／时间：** Xiuyu Yang、Haoyu Zhen、Yuncong Yang、Junyi Cao、Xueyang Yu、Chuang Gan；cs.RO，v1：2026-12-16。
- **问题、创新与机制：** world-action model 的未来想象有时帮助、有时误导；永远使用或从不使用都不是通解。Cardea 在冻结联合视频—动作模型上以轻量 gate 缩放动作 token 对 imagined future 的注意力，两个端点严格复现固定策略；只在端点训练动作，再以任务成功学习逐 action chunk 的 gate。
- **实验、关注价值、局限／跟进：** RoboTwin 2.0 七个难任务成功率 63.8%，高于最佳端点 59.7% 和三档固定 gate oracle 61.3%；真实机器人为 45%，高于 25.0%／30.0%。价值是将“何时信任想象”显式化；但 gate 的训练信号、错判代价、推理延迟与分布外视觉误差仍需逐状态剖析。

### [MOSAIC: Benchmarking Late-Bound Robotic Manipulation](https://arxiv.org/abs/2612.27226)

- **作者／时间：** Tingyi Yang、Yinghua Zhou、Hao Gu、Hao Dong、Maulik Bhatt、Thang Vu、Charles Ochoa、Rowan McAllister、Igor Vasiljevic、Vitor Guizilini、Junjie Ye、Yue Wang；cs.RO，v1：2026-12-16。
- **问题、创新与机制：** 机器人先经历环境、后收到任务时，完整历史既耗显存又会干扰；提前压缩又可能丢失日后才相关的细节。MOSAIC 为同一历史／起始状态配不同后发指令，并标出真正相关事件；ReWAM 保留细视觉片段、在推理时稀疏检索少量 task-relevant chunks，含 Native、Sup、Agent 三基线及受控干预以分离“没找到证据”和“不会用证据”。
- **实验、关注价值、局限／跟进：** 论文显示简单任务可吃全历史，时间、关系、轨迹任务更受益于选择性回忆，长历史下稀疏访问使延迟近似不随长度增长。它为 agent 记忆评测补上可归因标签；仍需检验检索漏召回、记忆污染／删除、真实长时任务的尾延迟和不同传感器历史。

### [You Only Denoise Once: L1 Fine-Tuning for One-Step Action Prediction in World Action Models](https://arxiv.org/abs/2612.27170)

- **作者／时间：** Haodong Li、Shaoteng Liu、Wei Huang、Tianyu Wang、Chongjian Ge、Shuai Yang、Chenzhi Liu、Zanyi Wang、Xi Chen、Xiaojuan Qi、Yukang Chen、Zhe Lin、Manmohan Chandraker；cs.RO，v1：2026-12-16。
- **问题、创新与机制：** 迭代动作去噪已成 WAM 推理瓶颈，直接改单步会明显掉成功率。L1FT 仅以示范 action chunk 的 L1 损失监督一步去噪，保留原模型架构、任务条件和非动作目标，不加 teacher distillation 或 critic；将 FastWAM、ImageWAM、FasterWAM 的多步策略转换为单次预测。
- **实验、关注价值、局限／跟进：** 在 LIBERO、RoboTwin 2.0 上达到或超过原多步策略；RoboTwin 上比原生单步分别高 22.2、57.4、24.6 个点，较原多步快 3.3–4.3 倍（不计 I/O 的硬件加速为 15.6–24.4 倍），并给出真实动态抓取。速度收益有吸引力，但应公开 I/O、p95、未见接触及不同 chunk 长度下的稳定性，避免只以平均吞吐掩盖闭环失误。

### [Act to See: Evolving Articulated Memory for Vision-Language Manipulation](https://arxiv.org/abs/2612.27082)

- **作者／时间：** Yifeng Liu、Yuzhen Chen、Bingyang Wang、Chengqi Li、Jingyi Lu、Han Li、Yuelei Li、Mazeyu Ji、KC Zhou、Mengyu Wang、Fangneng Zhan；cs.RO，v1：2026-12-16。
- **问题、创新与机制：** 物体外观不足以确定铰接运动，短探测的运动学证据又需长期保留。Act2See 将几何与关节参数写为显式 URDF，并与任务进度、交互结果分开存储；VLM planner 决定继续 probe、操作或停止，RGB-D 与 TCP 轨迹更新关节估计，配准深度更新部件几何，再用该结构指导直线／圆弧动作。
- **实验、关注价值、局限／跟进：** 固定真实机器人设置中，抽屉 5/5、门 4/5 达到定性视觉成功。它使具身记忆可检查、可更新；但样本小且成功判据偏定性，需在遮挡、结构变化、估计错写、URDF 版本回滚和安全探索成本上扩展验证。

## 交叉方向（SLAM／3D／长期自治）

### [Conformal Prediction for Reliable Visual Place Recognition](https://arxiv.org/abs/2612.26890)

- **作者／时间：** Amanuel S. Gebreyesus、Amr Alkhatib、Stephanie Lowry；cs.RO，v1：2026-12-16。
- **问题、创新与机制：** VPR 的 top-k 匹配常过度自信，错位会传入导航。论文将 conformal prediction 用于五种 VPR 方法，输出随不确定性变化大小的匹配集合，并以用户设定置信水平保证真匹配被集合覆盖；再与阈值化和传统最近邻比较覆盖率及集合特征。
- **实验、关注价值、局限／跟进：** 在五个基准上评测五种 VPR，作者报告不确定性集合优于单阈值／固定 top-k 的可靠性处理。它为“是否允许重定位驱动行动”提供统计 gate；保证依赖校准分布，仍须报告季节变化、动态遮挡、相关样本、计算延迟与集合过大时的拒绝／恢复策略。

### [LORE: Streaming 3D Reconstruction with Local Recurrent Memory](https://arxiv.org/abs/2612.26849)

- **作者／时间：** Haolong Li、Joerg Stueckler；cs.RO，v1：2026-12-16。
- **问题、创新与机制：** 流式几何模型若把无限历史压进固定状态，长轨迹容易漂移。LORE 用局部几何监督将 recurrent state 训练为 observer-centric working memory：随相机移动重锚近处几何，并逐步忘却离开视野的区域，而非加入专门内存管理器或复杂更新规则。
- **实验、关注价值、局限／跟进：** 作者报告其长时预测精度高于先前 recurrent 方法。它把有限状态明确为“局部工作记忆”而非全局真值；摘要未给出误差、内存、速度或重访指标，后续需与全局地图结合，测回环、动态环境、遗忘误触发和跨 session 恢复。

## 趋势总结

- 新一批的核心是**选择性使用内部状态**：Cardea 选择何时信任想象，MOSAIC 选择何段历史，LORE 选择何种局部几何留下，VPR 则选择何时不给单点定位答案。
- 速度和可执行性被推到同一验收面：L1FT 压缩动作去噪，MPPI 重规划补连续控制，二者都必须同时公开 p95、约束违规和错误回退，不能只报成功率／平均耗时。
- 显式、版本化的世界状态继续成为具身接口：Act2See 的 URDF 和记忆更新可审计，但也要求对错误写入、来源、版本和撤销建模。

## 来源与异常

- [arXiv Atom API](https://export.arxiv.org/api/query?search_query=cat%3Acs.RO%26sortBy=submittedDate%26sortOrder=descending%26max_results=80)：本期只选 2026-12-16 UTC 新 v1，未重用 12-15 报道条目。
