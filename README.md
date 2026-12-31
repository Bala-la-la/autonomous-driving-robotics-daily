# 自动驾驶、机器人与开源趋势日报

## 最新一期｜2027-01-01

- [arXiv 独立报告](reports/2027-01-01/arxiv.md)
- [GitHub Trending 独立报告](reports/2027-01-01/github-trending.md)
- [分类趋势总结](CATEGORY_SUMMARY.md)

以下直接展示本期两份报告正文。

# arXiv 自动驾驶、机器人与具身智能晨报｜2027-01-01

本期回溯 2026-12-26—28 UTC 首次提交的论文，并非当日新稿；作者结果来自预印本，尚待独立复核。已与本仓库历史报告按 arXiv 编号去重。

## 自动驾驶

### [Agentic Iterative Training of Driving Controllers on Imperfect Behaviors](https://arxiv.org/abs/2612.42925)

- **作者／时间：** Yuang Geng、Jianan Gu、Zhongzheng Ren Zhang 等；2026-12-26 UTC v1。
- **问题：** 人类驾驶示范含错误动作，人工过滤费力，还可能误删有价值的罕见行为。
- **机制与创新：** 智能体串联数据整理、训练、部署、再收集和超参选择；视觉—动作自编码器无监督打分，依据分布与部署反馈调整阈值，只把灰区交给视觉语言模型复核。
- **实验与价值：** DonkeyCar 实验报告初始检测 AUC 0.94，四轮部署横向误差从 0.13 降至 0.09 米；最终较固定规则最多下降 10%，四轮选择性复核比一次全数据 VLM 清洗少用 92% token。提供将数据质量反馈纳入驾驶训练闭环的实例。
- **局限／跟进：** 小型车辆与受控场地不能代表真实道路；需检查罕见危险场景误删率和跨域阈值稳定性。

### [DriveMem: Graph Memory for Experience-Guided Trajectory Selection in Autonomous Driving](https://arxiv.org/abs/2612.42869)

- **作者／时间：** Haipeng Liu、Ben Lu、Huimin Wang 等；2026-12-26 UTC v1。
- **问题：** 多模态规划器有多条候选轨迹，却难以可靠选出安全有效的一条。
- **机制与创新：** 离线评估候选，把成功选择及更优替代组织成按驾驶条件索引的图记忆；推理时稀有度感知检索原型，残差评估器融合场景与轨迹特征预测相对收益，再由风险门控限制安全分数下降后才允许切换。
- **实验与价值：** 作者报告 NAVSIM v1 的 PDMS 91.6、v2 的 EPDMS 88.1，以及 NAVHARD 的 combined EPDMS 24.67；无需重训基础规划器即可利用历史评估经验。
- **局限／跟进：** 无法产生候选集之外的轨迹；离线评分与风险阈值的可靠性、真实闭环安全仍需验证。

## 机器人／具身智能

### [AnchorWAM: Imagining Key Events for Faster and Reliable Robotic Manipulation](https://arxiv.org/abs/2612.42918)

- **作者／时间：** Jiaming Huang、Sicheng He、Sunlai Chen 等；2026-12-26 UTC v1。
- **问题：** 固定示范节奏既拖慢动作，又可能在抓取、释放等关键事件附近因提速而失败。
- **机制与创新：** 远离事件时逐步拉大训练目标间隔，关键事件附近保留原速；锚点 token 预测下一关键帧的视觉特征，并同时引导未来帧预测和动作专家，推理时不生成未来帧。
- **实验与价值：** LIBERO、LIBERO-Plus 和 RoboCasa 的每次成功所需模型调用减少 23.7%—35.3%；真机完成时间从 40.1 降到 26.3 秒，成功率从 75% 升到 90%。说明可按事件风险分配控制时间。
- **局限／跟进：** 关键事件识别及其标注成本、复杂接触和分布外任务的稳定性仍需检验。

### [Multi-Arm Coordination With Unknown Payloads Using Self-Organizing Rough Neural Networks](https://arxiv.org/abs/2612.42899)

- **作者／时间：** Abderraouf Maoudj、Brahim Brahmi、Abdelaziz Khater 等；2026-12-26 UTC v1。
- **问题：** 未知负载造成跟踪误差，固定安全裕量降低共享工作区的多臂效率。
- **机制与创新：** 各臂力矩环中的自组织粗糙神经网络估计未建模力矩区间，仅在跟踪足够准确的区域积累可信度并缩小裕量，且不低于实测误差；协调图据此决定前进、等待或延后。
- **实验与价值：** 作者报告最多十臂的文献基准、负载变化和真实工作站迁移实验；相较按数据覆盖直接缩小的裕量，其可信裕量在负载改变后较少被突破，并证明给定裕量内的安全性和活性。
- **局限／跟进：** 理论保证依赖误差处于裕量内；应检查突发负载、传感延迟与真机规模扩展。

## 交叉方向：导航、操作与世界模型

### [Where to Stand for Manipulation](https://arxiv.org/abs/2612.44096)

- **作者／时间：** Zehao Wu、Shoubin Chen、Xiandong Wu、Kai Zhang、Qingquan Li；2026-12-28 UTC v1。
- **问题：** 移动机器人到达物体附近，并不意味着其站位足以完成后续操作。
- **机制与创新：** StandReady 从单帧第一人称观测与指令预测可操作站位；训练时利用参考末端执行器轨迹评估候选站位，并用轨迹级奖励修正可供性监督，使导航终点受操作可行性约束。
- **实验与价值：** 作者报告 RoboCasa 测试中，终点站位及下游操作成功率均优于比较基线，消融支持轨迹奖励和可行性修正；为导航与操作接口提供明确训练信号。
- **局限／跟进：** 摘要未给出量化提升；依赖参考轨迹与仿真，需验证真实底盘定位、遮挡及跨平台迁移。

### [AeroEVA: Unified World Modeling and VLM Policy Learning for Embodied Aerial Search](https://arxiv.org/abs/2612.44292)

- **作者／时间：** Tianyi Gao、Danielle Beaulieu、Chih-Chuan Hsu 等；2026-12-28 UTC v1。
- **问题：** 空中搜索需预测一次移动会揭示什么，同时结合任务目标和观测历史选择下一步。
- **机制与创新：** 视觉塔按候选动作预测相邻区域的局部特征，文本状态转移与动作共同监督解码器；同一预测器还对候选动作相对目标打分，策略再判断何时采用一步预测与历史信息。
- **实验与价值：** 作者报告模仿学习超过以往搜索方法，多轮强化学习将成功率优势扩大到近 20 个百分点；提出覆盖 13 种场景的 696 个 AeroTask 任务，并测试未见区域、文字及地面照片目标与灾害外观变化。
- **局限／跟进：** 局部一步预测对长程遮挡与真实飞行动态的外推有限；需检验部署延迟、机载算力及安全避障。

## 趋势

近期工作更重视可执行接口：驾驶用离线经验和风险门控筛选轨迹，移动操作把终点质量绑定后续任务，机器人控制按事件分配时间，空中搜索用可复用的一步预测辅助决策。这些作者报告的基准与小规模实验证据仍不能直接等同于真实环境安全。

# GitHub Trending 晨报｜2027-01-01

数据为 [Noozlet 2026-12-31 GitHub Trending 日榜快照](https://noozlet.com/c/tech@noozlet.com/p/14946/trending-on-github-31-december-2026)所列 star 总数与当日增量，属于第三方记录，并非本次实时 API 计数；趋势榜不等于严格滚动 24 小时统计。用途以项目描述为依据，走红原因是推测，不能据 star 增长判断质量或真实性。

### [cursor/plugins](https://github.com/cursor/plugins)

- **快照：** 33,422 stars，日增 2,574；TypeScript／开发工具。
- **用途：** Cursor 插件规范及官方插件。**推测走红原因：** 编码代理生态需要可复用的能力扩展。**适合：** 构建或维护 Cursor 工作流的开发者。

### [0x0funky/agent-sprite-forge](https://github.com/0x0funky/agent-sprite-forge)

- **快照：** 15,263 stars，日增 2,326；Python／游戏素材与 agent skills。
- **用途：** 通过 agent skills 将需求转为二维游戏角色、动作、地图等素材。**推测走红原因：** 可见的创作成果降低了试用门槛。**适合：** 独立游戏开发者和生成式素材实验者。

### [mattpocock/skills](https://github.com/mattpocock/skills)

- **快照：** 362,865 stars，日增 1,689；Shell／编码技能。
- **用途：** 面向软件工程的 agent skills 集合。**推测走红原因：** 开发者希望复用工程流程和任务指引。**适合：** 使用编码代理并愿意审核技能内容的工程团队。

### [OpenBMB/VoxCPM](https://github.com/OpenBMB/VoxCPM)

- **快照：** 46,985 stars，日增 495；Python／语音生成。
- **用途：** 多语言语音合成、声音设计及语音克隆模型。**推测走红原因：** 语音能力可嵌入多种交互产品。**适合：** 语音研究者及有授权音频应用开发者。

### [pbakaus/impeccable](https://github.com/pbakaus/impeccable)

- **快照：** 134,338 stars，日增 1,065；Rust／设计与编码代理。
- **用途：** 为编码代理提供设计语言、审查与界面打磨指引。**推测走红原因：** AI 生成界面的视觉质量需要更明确的反馈。**适合：** 前端工程师及设计系统维护者。

### [infiniflow/ragflow](https://github.com/infiniflow/ragflow)

- **快照：** 97,387 stars，日增 635；Go／检索与 agent 上下文基础设施。
- **用途：** 提供面向 agent 的检索增强生成及上下文处理能力。**推测走红原因：** 企业知识接入与长上下文管理需求持续。**适合：** 构建文档问答和检索应用的工程师。

### [opendatalab/MinerU](https://github.com/opendatalab/MinerU)

- **快照：** 90,082 stars，日增 403；Python／文档解析。
- **用途：** 将 PDF、Office 等复杂文档转换为适合模型使用的 Markdown 或 JSON。**推测走红原因：** 可靠的数据摄取是检索与 agent 流程的共同瓶颈。**适合：** 数据工程师、研究人员及知识库维护者。

## 趋势

榜单偏好可直接安装或复用的代理扩展，以及将文档、语音和设计接入工作流的工具；这些推断仅描述所选快照，不能代表整个开源社区。采用第三方技能和插件前，应检查来源、权限及维护状态。

## 历史归档

- **2027-01-01**：[arXiv](reports/2027-01-01/arxiv.md) · [GitHub Trending](reports/2027-01-01/github-trending.md)

- 2026-12-31：[arXiv](reports/2026-12-31/arxiv.md) · [GitHub Trending](reports/2026-12-31/github-trending.md)

- 2026-12-30：[arXiv](reports/2026-12-30/arxiv.md)｜[GitHub Trending](reports/2026-12-30/github-trending.md)

- 2026-12-29：[arXiv](reports/2026-12-29/arxiv.md)｜[GitHub Trending](reports/2026-12-29/github-trending.md)

- [2026-12-28 arXiv](reports/2026-12-28/arxiv.md) · [GitHub Trending](reports/2026-12-28/github-trending.md)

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
