# 自动驾驶、机器人与开源趋势日报

## 最新一期｜2027-01-02

[arXiv 独立报告](reports/2027-01-02/arxiv.md) · [GitHub Trending 独立报告](reports/2027-01-02/github-trending.md) · [跨期分类总结](CATEGORY_SUMMARY.md)

# arXiv 自动驾驶、机器人与具身智能晨报｜2027-01-02

本期回溯 2026-12-29 UTC 首次提交的论文，其中两篇随后更新；并非当日新稿。已按编号与仓库历史去重；结果为作者报告，尚待独立复核。

## 自动驾驶

### [OmniNWM-fast: Real-Time Interactive 4D World Modeling for Autonomous Driving](https://arxiv.org/abs/2612.46525)

- **作者／时间：** Bohan Li、Hongsi Liu、Shu Han 等；12 月 29 日 v1，12 月 30 日 v2，UTC。
- **问题：** 单一自车轨迹的视频生成把场景演化与观察视角绑定，难以交互检查其他视点。
- **机制与创新：** 将 50 步双向生成器蒸馏为带滚动 KV 缓存的少步因果模型；逐帧更新四层 4D Gaussian 场景，将时间与视角解耦，并通过共享编码器预测语义占据和激光回波。几何保护校准兼顾图像清晰度与深度对齐。
- **实验与价值：** nuScenes 上八张 H100 的四步生成达 19.2 FPS，长时 FVD 较 OmniDreams 下降 70.3%；作者报告未见 nuPlan 相机布局的零样本迁移。可供探索交互式驾驶仿真。
- **局限／跟进：** 完整生成速度依赖八张高端 GPU；生成质量并不证明闭环驾驶安全，需检验罕见事件和物理一致性。

### [Local Conflict-Based Trajectory Repair for Coordinating Fleets of Car-Like Unmanned Ground Vehicles](https://arxiv.org/abs/2612.47115)

- **作者／时间：** Batbaina Guikoura、Daniel Bonilla Licea、Giuseppe Silano；12 月 29 日 UTC v1。
- **问题：** 车式车辆冲突常集中在短时间窗口，整条轨迹重规划随规划时域变长而昂贵。
- **机制与创新：** 将考虑轨迹的任务分配与局部冲突修复结合，只重规划冲突附近有限窗口，保留不受影响的前后段；局部不可行时回退到全时域重规划。
- **实验与价值：** 500 个可行实例、最多 30 辆车；最大地图上相同冲突的搜索扩展和低层查询时间中位数分别减少 75% 和 76%，路径长度增加 0.3%。但整问题中位耗时仅减少 0.46%，因为大多数实例不触发冲突修复。这一差异有助判断何时值得采用。
- **局限／跟进：** 局部收益不等于全系统收益；动态障碍、通信延迟及真实车辆误差仍需验证。

## 机器人／具身智能

### [Unlocking reliable dexterous manipulation from real-world online learning through a soft hand](https://arxiv.org/abs/2612.47051)

- **作者／时间：** Longyan Wu、Jieji Ren、Jun Jiang 等；12 月 29 日 UTC v1。
- **问题：** 多自由度灵巧操作的示范覆盖不足，真实在线强化学习代价高。
- **机制与创新：** SoftSkill 利用软手顺应不同几何和接触，以动作基元取代逐关节控制；示范策略负责整体任务，再用分阶段强化学习调整关键接触动作。
- **实验与价值：** 作者称抓取示范较逐关节控制减少 72%；在线适应后原环境 30/30、新环境 180/180 成功，书签翻页 30/30。体现机械顺应性与学习策略的联合设计。
- **局限／跟进：** 结果受任务和物体集合限制；应核查在线训练成本、长期磨损和更复杂物体上的成功率。

### [TCR-ARM: Tactile Context Representation and Action Refinement for Contact-Rich Robotic Manipulation](https://arxiv.org/abs/2612.46047)

- **作者／时间：** Shilin Zhu、Xincheng Yang、Haonan Jiang 等；12 月 29 日 UTC v1。
- **问题：** 触觉既可表达持续接触状态，也可纠正局部动作，但不应对所有控制步骤一律施加相同影响。
- **机制与创新：** 共享触觉编码器产生紧凑上下文和稠密特征；前者持续输入 VLM，后者经学习门控更新腕部视觉 token。预训练采样无触觉、仅上下文和完整触觉三种路由，避免上下文只在局部修正存在时有效。
- **实验与价值：** 1,500 小时触觉数据预训练、每任务 100 条示范后，六项真机接触任务平均成功率 70.3%，比最强比较基线高 15.9 个百分点；路由训练相对全触觉训练高 10.9 点。
- **局限／跟进：** 大规模触觉数据与传感硬件成本较高，需检查跨传感器迁移和故障情况下的退化。

### [Deixis: Following Counterfactual Robot Instructions through Two Points](https://arxiv.org/abs/2612.46275)

- **作者／时间：** Zijie Jin、Shuai Zhao、Chaomin Huang 等；12 月 29 日 UTC v1。
- **问题：** 微调后的机器人策略可能忽略新指令，重复训练时的默认动作。
- **机制与创新：** 单独训练的视觉语言指针读取图像与指令，标出抓取和放置两点；策略在固定提示下只接收以这两点为中心或掩码后的图像。语言解释可通过重训指针更新，而不必重训动作策略。
- **实验与价值：** LIBERO-CF Spatial 中 X-VLA 成功率从 7% 到 53%，π0.5 从 20% 到 61%；指针重训改善否定和中德文指令，为指令落地提供模块化接口。
- **局限／跟进：** VLABench 上 X-VLA 原指令成功率下降；两点不能表达所有长时、接触丰富任务，且指针错误会传递给策略。

## 交叉方向：世界模型与执行

### [MixWorld: Sim-and-Real Co-Training for Robotic World Models](https://arxiv.org/abs/2612.47093)

- **作者／时间：** Lei Huang、Abhay Deshpande、Samuel M. Bateman 等；12 月 29 日 v1，12 月 31 日 v2，UTC。
- **问题：** 真实机器人数据难以覆盖失败抓取、物体碰撞和不同视角，而纯仿真存在域差。
- **机制与创新：** 将真实与仿真轨迹混合训练动作条件世界模型；真实样本锚定部署域，仿真扩充非正常交互及相机视角，再将模型用于候选策略评分和测试时搜索。
- **实验与价值：** 三个真实数据集上作者报告视频预测和人工偏好优于 Ctrl-World；策略评估 Spearman 相关从 0.196 升至 0.475，四任务 Best-of-N 平均成功率提高 16.7 个百分点。
- **局限／跟进：** 搜索效果依赖候选质量与模型偏差；需验证仿真占比、接触物理误差和真实部署开销。

### [Resume, Don't Restart: Replanning without Progress Regression in Action-Chunked Robot Policies](https://arxiv.org/abs/2612.46317)

- **作者／时间：** Weijue Bu、Jingfeng Zhang、Jilong Wang 等；12 月 29 日 UTC v1。
- **问题：** 物理执行状态滞后于已发命令，短周期重规划会从旧状态重复动作，即使推理延迟为零也存在。
- **机制与创新：** 无需训练的 ChunkResume 对齐旧动作块与新动作块，定位与当前命令匹配的位置并从该位置续执行，兼顾重规划频率与动作进度。
- **实验与价值：** 七项仿真双臂任务测试 ACT、π0 和 π0.5；其中五项在适用的固定及自适应执行基线中取得最高总成功率，真机 π0.5 实验也缩短任务时间。
- **局限／跟进：** 动作对齐错误可能跳过必要步骤；应测试碰撞后恢复、突变任务和不同控制频率。

## 趋势

本期共同关注模型与物理执行之间的接口：局部冲突修复要区分单次查询收益与整体收益；触觉上下文、动作块续执行与指针接口分别处理接触状态、时间进度和指令落地。仿真数据能扩展世界模型覆盖，但真实安全仍需闭环验证。

---

# GitHub 开源趋势晨报｜2027-01-02

数据来源：[RepoRadar 2027-01-01 日报](https://reporadar.spreix.com/reports/daily/2027-01-01)，第三方汇总 GitHub Trending 日榜，数字为其报告时点的总 star 和榜单标示的「today」增量，并非本次实时值或严格滚动 24 小时。项目用途来自榜单描述；走红原因均为编辑推断，star 不证明质量或排除异常增长。

### [mattpocock/skills](https://github.com/mattpocock/skills)

- **快照：** 364,201 ★，日榜 +1,052；Shell／Agent skills。
- **用途：** 汇集可复用的工程师 Agent 指令和技能。**推测走红：** 将工作流程整理成可直接采用的小单元，贴合编码助手普及。**适合：** 想规范 Agent 工作方式的开发者。

### [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl)

- **快照：** 227,861 ★，日榜 +912；TypeScript／网页数据基础设施。
- **用途：** 为 Agent 获取网页内容。**推测走红：** 检索和数据接入是 Agent 的常见基础需求。**适合：** 构建检索增强和网页研究工具的团队。

### [t8y2/motty](https://github.com/t8y2/motty)

- **快照：** 6,623 ★，日榜 +160；Go／远程运维工具。
- **用途：** 在原生桌面窗口整合 SSH、SFTP、端口转发、远程桌面、AI 助手及 MCP。**推测走红：** 合并日常连接与辅助工作流减少工具切换。**适合：** 管理多台机器的开发和运维人员。

### [AlexsJones/llmfit](https://github.com/AlexsJones/llmfit)

- **快照：** 42,300 ★，日榜 +37；Rust／本地模型工具。
- **用途：** 帮助判断哪些模型适合本机硬件。**推测走红：** 本地推理的内存和算力匹配问题普遍。**适合：** 在不同设备上测试本地模型的开发者。

### [OpenBMB/MiniCPM-o](https://github.com/OpenBMB/MiniCPM-o)

- **快照：** 28,225 ★，日榜 +365；Python／多模态模型。
- **用途：** 探索视觉、听觉和语音交互。**推测走红：** 社区对实时多模态助手和端侧模型持续关注。**适合：** 多模态模型研究者和应用原型开发者。

### [google/osv-scanner](https://github.com/google/osv-scanner)

- **快照：** 12,424 ★，日榜 +160；Go／依赖安全。
- **用途：** 使用 OSV 漏洞数据扫描依赖。**推测走红：** 供应链漏洞排查需求持续增长。**适合：** 维护依赖清单、构建流水线和软件供应链的团队。

### [hatchet-dev/hatchet](https://github.com/hatchet-dev/hatchet)

- **快照：** 8,942 ★，日榜 +313；Go／任务编排基础设施。
- **用途：** 编排后台任务、Agent 和持久化工作流。**推测走红：** 长时间运行的 Agent 工作流需要可靠执行与恢复。**适合：** 构建异步作业和自动化平台的后端团队。

### [NVIDIA/SkillEvaluator](https://github.com/NVIDIA/SkillEvaluator)

- **快照：** 5,486 ★，日榜 +153；Python／Agent 技能评估。
- **用途：** 提供技能与插件的分层评估、质量门槛和安全扫描。**推测走红：** 随技能数量增长，团队开始关注安装前验证与运行质量。**适合：** 维护 Agent 技能库和评估流程的团队。

## 趋势

本期榜单呈现 Agent 技能、网页数据、长任务编排和技能评估相互配套的需求；本地模型适配与依赖安全也受到关注。上述原因属于推断，榜单是发现线索，选型仍应审查维护状态、许可证与实际测试结果。

---

## 历史归档

- 2027-01-02：[arXiv](reports/2027-01-02/arxiv.md) · [GitHub Trending](reports/2027-01-02/github-trending.md)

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
