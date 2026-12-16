# arXiv 自动驾驶、机器人与具身智能晨报｜2026-12-17

## 日期与证据口径

检索截至北京时间 2026-12-17。arXiv `cs.RO` 最新完整可索引批次为 **2026-12-15 UTC**；以下均为该日 v1，**不是 12-17 当天投稿**。标题、作者、日期、摘要及文中量化结果均逐篇以 [arXiv Atom API](https://export.arxiv.org/api/query?search_query=cat%3Acs.RO%26sortBy=submittedDate%26sortOrder=descending%26max_results=100)核验；原始元数据未稳定提供机构，故不臆测单位。

## 自动驾驶／移动自治

### [Policy-Conditioned Future-Failure Monitoring for Learned Driving Policies in Vulnerable Road User Interactions](https://arxiv.org/abs/2612.24487)

- **作者／时间：** Willams de Lima Costa、João Marcelo Xavier Natário Teixeira、Veronica Teichrieb；cs.RO，v1：2026-12-15。
- **问题、创新与机制：** 同一弱势道路参与者（VRU）场景会因驾驶策略不同而产生不同风险，固定 TTC／距离规则把风险错当成场景属性。论文从 policy rollout 生成 30-step 的碰撞／失败标签，以当前状态训练“策略条件化”的短期失败监视器，并与规则和学习式 Distance/TTC 基线比较。
- **实验、价值与局限／跟进：** 在 ScenarioNet VRU 中，相对学习式 Distance/TTC，完整上下文监视器的 failure/crash PR-AUC 分别提高 0.2545/0.2407；20% 告警预算下 recall 提高 0.2547/0.2809。两种 BC 策略的场景标签变化率仍达 46.5%/30.5%，而单独刹车会损失到达和路线完成。价值是把“会否失败”绑定到实际策略；局限是离线仿真监测并未给出安全干预律，需报告误报代价、闭环接管、分布漂移与告警后的可验证回退。

### [Modeling Interaction-Aware Driving Behavior using Graph-Based Representations and Multi-Agent Reinforcement Learning](https://arxiv.org/abs/2612.25046)

- **作者／时间：** Fabian Konstantinidis、Moritz Sackmann、Ulrich Hofmann、Christoph Stiller；cs.RO，v1：2026-12-15。
- **问题、创新与机制：** 环岛等密集交互中，参与者数目和道路关系可变。方法把每车局部道路结构与邻车编码为图，并令所有车辆共享 PPO 策略；目标只含沿路行驶、避碰和舒适加速度，以图表示吸收变长邻居集合，再与行为克隆比较。
- **实验、价值与局限／跟进：** 作者在 INTERACTION 数据集环岛场景展示其可穿越密集交通。它提醒多主体建模应将拓扑和交互显式交给策略，而非固定槽位；但摘要未给出碰撞率、通行效率、跨路口泛化或与人类行为的校准数字，后续应测混合交通、策略共享诱发的同质化和安全尾部事件。

## 机器人／具身智能

### [PokeBot: Physics-Ready Digital Twins from a Phone and a Poke](https://arxiv.org/abs/2612.25144)

- **作者／时间：** Yuze Cai、Zehao Wen、Justin Ely、Tuhin Basu、Yash Jangir、Homanga Bharadhwaj 等；cs.RO，v1：2026-12-15。
- **问题、创新与机制：** 外观重建无法唯一确定摩擦、质量分布等接触物性。PokeBot 让人用约 20 美元力探头推物体，同时以带 LiDAR 的手机／平板采集 RGB-D；视觉基础模型恢复几何与运动，主动挑选的推击提供系统辨识所需力信息，输出可用于 real2sim2real 的交互型数字孪生。
- **实验、价值与局限／跟进：** 35 个物体／关节件、404 次留出推击中，未见推击的运动预测误差较 VLM 猜测物性资产下降 58–72%；还在三种本体、129 次真机 rollout 展示 sim2real。价值是用低成本可追溯交互证据补足视觉；仍依赖人工推击、力传感和深度质量，应检验物性时变、软体／多接触、标定误差及人类采样偏差。

### [RoboRSIBench: Benchmarking Recursive Self-Improvement in Embodied Agents](https://arxiv.org/abs/2612.25122)

- **作者／时间：** Weiye Hu、Baijun Chen、Zhangzheng Tu、Chen Jing、Zeming Yang、Zihuan Peng 等；cs.RO，v1：2026-12-15。
- **问题、创新与机制：** agent 反复练习后变高分，可能只是记住单条轨迹。RoboRSIBench 用厨房、生物实验室和超市场景中的 30 个动态／时限／移动操作任务，构造三层技能依赖 DAG；Playground-Exam 协议给 6,000 控制步练习和分级 reset 反馈，将更新经验冻结为版本快照后再单次隔离考试。
- **实验、价值与局限／跟进：** 论文比较 EmbodiedEvo、RPent 的 zero-shot、直接练习和 DAG transfer，以识别可迁移增长与脆弱专化。它把“自我改进”改成可审计的训练—冻结—考试链；但仍为连续仿真，任务／reset 设计可能塑造结论，需补真实接触损害、版本回滚、跨环境迁移和自改代码的权限边界。

### [Grounding Dexterous World Action Models in Physical Representations](https://arxiv.org/abs/2612.24998)

- **作者／时间：** Chaojian Shi、Xulan Qiu、Hangxu Liu、Kaipeng Fang、Xuekun Jiang、Jinghao Yan 等；cs.RO，v1：2026-12-15。
- **问题、创新与机制：** 灵巧手中像素到关节动作经由手—物接触和手部运动学，单靠视频未来帧难以辨识。Sage-DexMan 同时预测视频、手物交互的 3D point flow、运动学手拓扑和动作，并用相机投影、局部 3D 运动及正运动学约束相邻环节，使每个关节命令可追到物体／手部后果。
- **实验、价值与局限／跟进：** 22 个仿真和 6 个真实灵巧操作任务中，平均成功率比最强 VLA/WAM 基线高 5.6 个点（仿真）和 16.7 个点（真实）。其价值是以物理中间状态限制 world-action 对齐；仍应公开点流、手模型和相机误差如何传入控制，及遮挡、触觉缺失、未见物体与碰撞恢复下的失败模式。

### [HWM-0 Technical Report: Scaling Robot Learning through Unified World Modeling](https://arxiv.org/abs/2612.24933)

- **作者／时间：** Xinjiang Wang、Xia Chen、Zhihao Sun、Taojun Ding、Wenhao Hu、Tingyang Xiao 等；cs.RO，v1：2026-12-15。
- **问题、创新与机制：** 通用机器人不应只依赖昂贵的机器人示范。HWM-0 将任务语义、视觉动力学和共享 task-space 动作并入统一世界模型，联合利用逾 10 万小时人类、机器人和仿真经验，让同一 checkpoint 兼顾理解、未来预测与动作预测。
- **实验、价值与局限／跟进：** 作者报告单 checkpoint 无基准专属后训练即可覆盖五个机器人基准，并展示真实泛化操作、灵巧适应和 agent 引导执行；摘要未给出各项具体分数。它验证异质经验可用共同动作接口汇聚；后续需核查数据许可与配比、跨本体动作定义、长尾接触、推理成本，以及“竞争性”对各基线和后训练预算是否公平。

## 交叉方向（SLAM／3D／长期自治）

### [CROSS 2: Multi-Session Mapping with Change-Robust Relocalization](https://arxiv.org/abs/2612.23926)

- **作者／时间：** Jiaming Wang、Jizhuo Chen、Zhiwei Xue、Volodymyr Shcherbyna、Linh Kästner、Harold Soh；cs.RO，v1：2026-12-15。
- **问题、创新与机制：** 光照、季节和布局变化会使旧地图无法重定位。CROSS 2 保留多个 `SE(3)` 位姿假设的拓扑记忆，用微调后的 VGGT-X 提议跨 session 配准与共视性，从机载测量恢复尺度，并仅在统计验证及随时间运动一致后写入地图，过滤感知混淆时的高置信错配。
- **实验、价值与局限／跟进：** ROVER 跨 14 个月、夜间测试中，带里程计的系统重定位 95–96%，同系统特征匹配为 76%、CROSS 为 53%、其他 SLAM 至多 33%；真实四足机器人 1.5 km 室内外路线的 207 次试验为 96–99.5%。它将“生成候选”与“允许写入持久地图”分离；仍须测极端动态改造、传感器失效、算力／尾延迟和错误假设如何隔离、撤销。

## 趋势总结

- 本批论文共同将不可见的学习状态变成可审计资产：驾驶风险要条件化于实际策略，RSI 要冻结经验版本后考试，数字孪生要留下交互力证据，长期地图要经时间验证才写入。
- 机器人世界模型不再只争论预测画面质量：Sage-DexMan 把交互点流和运动学作为动作责任链，HWM-0 用共享 task-space 接口汇集异质经验。下一步应同时验收中间状态质量、真机伤害、p95 时延和失败回退。
- 自动驾驶与 SLAM 都强调“场景不足以定义安全”：风险及重定位权取决于策略、时序一致性与可证伪的状态。部署应记录模型／地图版本、传感时间、阈值、拒绝原因和保守控制后果。

## 来源与异常

- [arXiv Atom API](https://export.arxiv.org/api/query?search_query=cat%3Acs.RO%26sortBy=submittedDate%26sortOrder=descending%26max_results=100)：本期使用新出现的 12-15 UTC 批次，未复用 12-14 批次论文。
