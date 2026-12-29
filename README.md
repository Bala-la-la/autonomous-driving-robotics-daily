# 自动驾驶、机器人与开源趋势日报

## 最新一期｜2026-12-30

- [arXiv 独立报告](reports/2026-12-30/arxiv.md)
- [GitHub Trending 独立报告](reports/2026-12-30/github-trending.md)
- [分类趋势总结](CATEGORY_SUMMARY.md)

以下直接展示本期两份报告正文。

# arXiv 自动驾驶、机器人与具身智能晨报｜2026-12-30

本期选取 **2026-12-25、12-28 UTC 首次提交**的论文，均为回溯而非今日新稿；与已有报告去重。实验数字均为作者报告，预印本结论仍需独立复核。

## 自动驾驶与交叉方向

### [Scaling Physical Intelligence through Verifiable Experience](https://arxiv.org/abs/2612.41881)

- **作者／时间：** Wei Chen、Ruihao Xiao、Rufeng Xiao 等；2026-12-25 UTC v1。
- **问题：** 大量机器人示范采集昂贵，而在线调用大模型存在延迟和持续成本；驾驶与操作是否能复用改进流程？
- **创新与机制：** 把前沿模型的探索前置到并行仿真：从真实采集重建经物理校准的场景，在传感器噪声下只允许策略使用硬件可获得的信息；得到的本地策略零样本部署，再以真实运行数据反馈迭代。作者强调泛化的是改进循环，而非单一通用策略。
- **实验与价值：** 报告 LIBERO 100.0%、RoboTwin 2.0 94.80%；驾驶 NAVSIM v1 为 95.84 PDMS，v2 为 56.98 Combined EPDMS。把可验证仿真搜索与端侧执行连接起来，值得驾驶规划和具身策略共同关注。
- **局限／跟进：** 基准分数不能视为实车安全证明；重建精度、验证器偏差、长尾场景及跨环境复现成本需独立检验。

## 机器人／具身智能

### [PodeRUA: Pointing and Coding Turn Small VLMs into Robot-Use Agents](https://arxiv.org/abs/2612.45377)

- **作者／时间：** Chongyu Fan、Gaowen Liu、Ramana Rao Kompella、Sijia Liu；2026-12-28 UTC v1。
- **问题：** 长任务既需要空间定位和控制，又受大模型延迟及外部检测器依赖限制。
- **创新与机制：** 2B 视觉语言模型每轮生成 Python 单元，输出图像二维位置和三维偏移；由状态管理、三维视觉求解与运动控制组成的九个原语负责反投影、相机切换和控制。代码生成器从仿真轨迹合成多轮训练数据，模板推测解码配合量化降低延迟。
- **实验与价值：** 82 项任务中 LIBERO 成功率 90.2%、LIBERO-PRO 58.7%；单 GPU 每轮模型延迟 1.17 秒降至 0.22 秒，真实 Franka 三任务成功率 84.4%。展示小模型通过明确几何接口执行多步操作的路径。
- **局限／跟进：** 真机只有三项任务；计时是模型时间而非完整物理任务时间，依赖深度、标定及原语的鲁棒性也需测试。

### [Learning Which Experiences to Reuse in World Action Models](https://arxiv.org/abs/2612.45018)

- **作者／时间：** Wenzhan Li、Haomin Zuo、Zijie Zheng 等；2026-12-28 UTC v1。
- **问题：** 同一画面可能处于任务不同阶段，仅按外观检索示范会选错动作。
- **创新与机制：** WARM 根据本次任务历史预测下一步应发生的变化，以动作造成的效果检索示范；候选动作适配当前场景后，再比较预测效果，并以共享门控控制候选对初始采样和后续优化的影响。
- **实验与价值：** 40 个 LIBERO 任务成功率 99.3%，9 个 RMBench 任务 86.6%；在需要多帧历史的 RMBench 任务上比 MemoryWAM 高 5.8 个百分点。效果条件检索为有阶段歧义的操作提供具体设计。
- **局限／跟进：** 结果主要基于所列基准；效果预测错误、示范库覆盖不足及真实机器人迁移有待检验。

### [MXI-Heft: Outcome-Driven Dexterous Control from Incomplete Intents](https://arxiv.org/abs/2612.44851)

- **作者／时间：** Yang Li、Wenyuan Sheng、Hao Zhou 等；2026-12-28 UTC v1。
- **问题：** 上层意图通常没有指定接触力或完整手指轨迹，物体位姿还可能延迟和带噪。
- **创新与机制：** Heft 将手与物体意图编码成离散动作码，利用本体感觉和触觉在每个控制步闭环；训练时借助预测各连杆接触力的世界模型，按物体最终结果而非单纯手指轨迹定义回报。
- **实验与价值：** 仿真 22 关节手、939 条保留参考中，意图完成率 53.6%，对照 Dexify 为 31.3%；手内重定向为 33.9% 对 4.1%。为上层不完整指令与底层接触控制之间建立接口。
- **局限／跟进：** 所列结果是仿真，Dexify 在粗粒度轨迹指标上更好；需实测触觉误差、接触模型偏差和真实物体。

## 交叉方向：多机器人协作

### [Look Ahead Together, Act Locally: Learning a Shared Predictive Brain for Multi-Robot Manipulation](https://arxiv.org/abs/2612.45387)

- **作者／机构／时间：** Yu-Yang Sheng、Chang-Hsun Wu 等；台湾大学、NVIDIA；2026-12-28 UTC v1。
- **问题：** 独立机器人策略缺少全局协作信息，集中式联合控制则使不同机器人的控制器难以替换。
- **创新与机制：** 共享 Brain 读取各机器人观测和语言指令，以未来多视角三维特征对齐来学习协作未来预测，并向各 Action Expert 发出条件指导；冻结 Brain 后可分别适配单机器人策略。
- **实验与价值：** RoboFactory 和 RoboTwin 2.0 双臂任务平均成功率分别为 86.8%、73.5%，作者报告超过集中与分散基线。协作预测与局部控制分离，为异构系统的可替换性提供思路。
- **局限／跟进：** 报告的主要数字来自仿真，集中观测、通信延迟和真机协作误差的影响仍需研究。

## 趋势

机器人方法正在把预测结果转化为可检查接口：以动作效果选择经验、以触觉补全接触、以共享预测指导局部控制；跨驾驶与操作的仿真改进循环则提醒我们同时关注验证器和现实迁移。单期基准不代表部署成熟度。

# GitHub Trending 开源趋势晨报｜2026-12-30

数据取自 [githubtrending.today 的 2026-12-29 07:52 UTC 快照](https://githubtrending.today/)，该站称复制 GitHub Trending 日榜的总 star 和日增；以下数字是当时快照，不是 12 月 30 日实时值。用途依据榜单描述，走红原因均为推测；榜单不证明代码质量或安全性。

### [NVIDIA/warp](https://github.com/NVIDIA/warp)

- **快照：** Python；8,852 stars，日榜 +680；GPU 仿真／机器人。
- **用途：** 用 Python 编写 GPU 加速仿真与机器学习程序。**推测原因：** 机器人训练和物理仿真对可编程 GPU 工具需求增加。**适合：** 机器人仿真和计算物理研究者。

### [google/or-tools](https://github.com/google/or-tools)

- **快照：** C++；16,741 stars，日榜 +605；运筹优化。
- **用途：** 提供约束规划、路线与组合优化工具。**推测原因：** 排程和路径问题仍需成熟求解器配合智能系统。**适合：** 物流、规划和优化工程师。

### [opendatalab/MinerU](https://github.com/opendatalab/MinerU)

- **快照：** Python；88,700 stars，日榜 +1,071；文档解析／数据。
- **用途：** 将 PDF、Office 等复杂文档转换为面向模型工作流的 Markdown 或 JSON。**推测原因：** Agent 检索链路需要结构化输入。**适合：** 知识库、文档处理和 RAG 开发者。

### [Thysrael/Horizon](https://github.com/Thysrael/Horizon)

- **快照：** Python；23,061 stars，日榜 +1,853；信息聚合／生产力。
- **用途：** 构建个人 AI 新闻雷达。**推测原因：** 多源信息过滤和简报自动化需求旺盛。**适合：** 研究者和自托管信息流用户。

### [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach)

- **快照：** Python；129,252 stars，日榜 +2,232；Agent 数据接入。
- **用途：** 通过 CLI 读取和搜索多个公开平台。**推测原因：** Agent 需要统一的外部信息入口。**适合：** 构建检索工作流的开发者，接入时需核查平台权限及依赖。

### [0x0funky/agent-sprite-forge](https://github.com/0x0funky/agent-sprite-forge)

- **快照：** Python；11,597 stars，日榜 +1,492；Agent Skills／游戏素材。
- **用途：** 以技能包将请求转成二维角色、动作、地图及浏览器游戏。**推测原因：** 可直接展示的创作成果降低了尝试门槛。**适合：** 游戏原型制作者和 Agent 工具开发者；安装前应审阅技能脚本。

### [lusor-ai/lusor](https://github.com/lusor-ai/lusor)

- **快照：** TypeScript；2,879 stars，日榜 +920；移动设备／Agent 基础设施。
- **用途：** 为自动化工作流提供云端 iPhone 和 Android 真机。**推测原因：** 桌面 Agent 开始延伸至移动应用测试和操作。**适合：** 移动端测试及设备自动化团队；实际服务成本和权限需自行核查。

## 趋势

社区同时关注 Agent 的数据入口、文档转换和可见产物，也关注 GPU 仿真、优化求解与移动设备等可执行基础设施。短期 star 热度反映关注，不等同长期维护质量；项目用途为公开描述，原因是编辑推断。

## 历史归档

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
