# 自动驾驶、机器人与开源趋势日报

## 最新一期｜2026-12-31

- [arXiv 独立报告](reports/2026-12-31/arxiv.md)
- [GitHub Trending 独立报告](reports/2026-12-31/github-trending.md)
- [分类趋势总结](CATEGORY_SUMMARY.md)

以下直接展示本期两份报告正文。

# arXiv 自动驾驶、机器人与具身智能晨报｜2026-12-31

本期回溯 2026-12-25—28 UTC 首次提交的论文，含一篇 12-29 更新版本；日期依据 arXiv 原始记录，并非当日新稿。结果均为作者报告，预印本尚待独立复核。

## 自动驾驶

### [DAP-R2: Autoregressive Driving Policies via Reinforcement Learning and Test-Time Reflection](https://arxiv.org/abs/2612.43249)

- **作者／时间：** Bin Zhang、Ruixun Liu、Bowen Ye、Hang Zhao；2026-12-27 UTC v1。
- **问题：** 自回归动作 token 的监督模仿目标与闭环驾驶的安全指标不一致。
- **机制与创新：** 训练时以未来鸟瞰图预测提供密集监督，部署时只展开动作；用与指标对齐的无 critic 强化学习优化策略，并在 token 层引入轻量风险反思以修正动作。
- **实验与价值：** 作者报告 NAVSIM v1 PDMS 94.0、v2 EPDMS 91.1；展示把生成式离散动作预测转成闭环优化策略的路径。
- **局限／跟进：** 结果为基准分数，不能推断真实道路安全；应核查反思模块的延迟、闭环误差及长尾表现。

### [RaTrack2: Revisiting Moving Object Detection and Tracking with 4D Radar Point Cloud](https://arxiv.org/abs/2612.42403)

- **作者／时间：** Aldrich Zhijun Pan、Hantao Zhong；2026-12-25 v1，12-29 UTC 更新 v2。
- **问题：** 动态目标跟踪往往依赖类别标签和三维框，雷达点稀疏时可能引入额外误差。
- **机制与创新：** 以跨帧多普勒特征轻量网络分割运动点，采用尺寸感知聚类和卡尔曼滤波关联，按统一点级口径评估，而非先拟合三维框。
- **实验与价值：** View-of-Delft 上报告 HOTA 88.7、sAMOTA 96.8；最佳框方法为 69.7、80.5；网络 0.52M 参数、笔记本 GPU 约六分钟训练。适合关注低成本动态感知的读者。
- **局限／跟进：** 点级指标与标准框级跟踪不能直接互换；需跨雷达、天气和密集交通场景验证。

## 机器人／具身智能

### [PointmapVLA: Scaling Robot Learning with Robot-Centric Pointmaps](https://arxiv.org/abs/2612.43639)

- **作者／时间：** Dongyoon Hwang、Dongjin Kim、Byungkun Lee 等；2026-12-27 UTC v1。
- **问题：** 二维图像不直接提供操作所需的度量三维几何，预训练视觉语言模型也缺乏理解点图的先验。
- **机制与创新：** 把机器人坐标系点图配对到示范与空间问答，同时监督三维定位、空间关系和动作；构建 210.3K 机器人示范及 10.7M 三维问答训练样本。
- **实验与价值：** 作者报告 LIBERO 99.0%、LIBERO-Plus 92.4%、RoboCasa 78.2%，真机在未见高度、光照和视角下超过比较基线；说明显式几何与动作联合预训练值得关注。
- **局限／跟进：** 依赖点图质量及坐标标定，需核验深度噪声、遮挡和跨机器人迁移。

### [VGN: Value-Guided Navigation from RGB for Robot Motion Planning](https://arxiv.org/abs/2612.43132)

- **作者／时间：** Md. Al-Masrur Khan、Mahmoud Ali、Lantao Liu；2026-12-27 UTC v1。
- **问题：** 单目导航既需要可通行性，又难以低成本获得交互或轨迹监督。
- **机制与创新：** 用视觉基础模型和经典规划器从静态 RGB 图像生成稠密可通行性与到目标代价伪标签，训练与下游规划器解耦的表示，无需机器人交互采样轨迹。
- **实验与价值：** 作者在多个户外数据集、闭环仿真与 Unitree Go2 真机上报告有效的局部规划；摘要未给统一数值，因此不作量化比较。该结构便于研究低成本视觉导航。
- **局限／跟进：** 伪标签误差与单目深度歧义可能传播到规划；应测试湿滑地面、遮挡和新地形。

## 交叉方向：视觉注意力与导航

### [Learning Task-Relevant Gaze for Robust Visual Navigation](https://arxiv.org/abs/2612.42457)

- **作者／时间：** Seongjun Bae、Junyoung Kim、Seongil Hong、Jungill Kang；2026-12-26 UTC v1。
- **问题：** 行为克隆可能依赖环境变化后失效的视觉线索，专家轨迹并不提供注视标注。
- **机制与创新：** FoveaNav 的注视策略选择图像区域，导航 Transformer 对全图特征的交叉注意力重加权，同时保留周边上下文；交替用强化学习最小化专家轨迹预测误差、用行为克隆训练导航器。
- **实验与价值：** 850 次室内外真机试验；四项分布外视觉变化任务中成功率 90%—100%，全图行为克隆为 0%—38%。展示无需人工注视标签的任务相关感知。
- **局限／跟进：** 数字限于所测任务与扰动；需考察注意力选错、动态障碍及跨平台泛化。

## 趋势

驾驶策略正将训练目标接近闭环指标，导航和操作则更明确地暴露几何、可通行性与任务相关视觉区域。上述结论来自不同基准，不能横向比较分数；真机安全和跨场景鲁棒性仍需验证。

# GitHub Trending 开源趋势晨报｜2026-12-31

以下数字来自 [The AI Gazette 2026-12-30 08:00 CET 快照](https://luongnv.com/news/trending/reports/2026-12-30.html)：总 star 为快照时值，“今日”增量为 GitHub Trending 显示的日窗口，并非经审计的滚动 24 小时。走红原因是编辑推断，不能仅凭 star 判定质量或排除操纵。

### [0x0funky/agent-sprite-forge](https://github.com/0x0funky/agent-sprite-forge)

- **数据／类别：** 13,714 stars，日榜 +2,086；Python，创作类 agent skills。
- **用途：** 从请求生成 2D 游戏角色、动作、地图及可在浏览器运行的游戏。
- **原因推断／人群：** 可快速产出可见成果，适合独立游戏开发者和原型设计师。

### [Thysrael/Horizon](https://github.com/Thysrael/Horizon)

- **数据／类别：** 24,132 stars，日榜 +1,197；Python，个人资讯工具。
- **用途：** 用 AI 组织个性化新闻雷达。
- **原因推断／人群：** 对信息过载的即时价值较易理解；适合需要筛选资讯的研究者和开发者。

### [thisnick/agent-wechat](https://github.com/thisnick/agent-wechat)

- **数据／类别：** 5,481 stars，日榜 +1,877；Rust，消息客户端和 agent 接口。
- **用途：** 提供桌面、CLI、API 和 agent 场景的开源微信客户端替代方案。
- **原因推断／人群：** 把消息工作流接到自动化工具有吸引力；适合研究消息集成的开发者，部署前需自行评估账户与数据权限。

### [shinyobjectz/raea](https://github.com/shinyobjectz/raea)

- **数据／类别：** 8,291 stars，日榜 +295；TypeScript，图形与视频开发工具。
- **用途：** 通过 TypeScript、Solid 和 Three.js 制作视频、动态图形、3D 及游戏，使用本地 GPU 渲染。
- **原因推断／人群：** 程序化媒介易与编码 agent 协作；适合前端开发者和动态设计团队。

### [infiniflow/ragflow](https://github.com/infiniflow/ragflow)

- **数据／类别：** 96,854 stars，日榜 +280；Go，检索与上下文基础设施。
- **用途：** 为文档问答和 agent 构建检索增强上下文。
- **原因推断／人群：** 文档解析与检索是生产系统常见需求；适合自托管知识库和 RAG 工程团队。

### [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach)

- **数据／类别：** 130,699 stars，日榜 +1,676；Python，agent 数据访问工具。
- **用途：** 为 agent 提供读取和搜索多个互联网平台的命令行入口。
- **原因推断／人群：** 统一外部资料入口减少集成工作；适合研究助手和跨平台信息工具开发者，需核查各来源使用规则。

### [pbakaus/impeccable](https://github.com/pbakaus/impeccable)

- **数据／类别：** 133,284 stars，日榜 +561；Rust，编码 agent 设计工具。
- **用途：** 为编码 agent 提供设计指令及界面检查工具。
- **原因推断／人群：** 生成界面后仍需一致的设计审查，适合产品设计师和前端团队；部分视觉检查需要渲染页面。

## 趋势

榜单偏好能直接完成具体任务的 agent 工具：信息采集、媒体产出、界面审查与消息集成共同出现；检索基础设施仍受关注。日榜反映注意力，不能单独证明项目成熟度、持续活跃度或增长真实性。

## 历史归档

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
