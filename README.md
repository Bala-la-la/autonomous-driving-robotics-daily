# 自动驾驶、机器人与开源趋势日报

## 最新一期｜2026-12-03

- [arXiv 独立报告](reports/2026-12-03/arxiv.md)
- [GitHub Trending 独立报告](reports/2026-12-03/github-trending.md)
- [分类趋势总结](CATEGORY_SUMMARY.md)

# arXiv 自动驾驶、机器人与具身智能晨报｜2026-12-03

## 日期与证据口径

检索截至北京时间 2026-12-03 06:00。本期覆盖 arXiv **2026-12-01 UTC 提交的 v1**；并非把上一期的 11-30 批次重标为新稿。题目、作者、日期、机制和数值来自 arXiv 页面/摘要；摘要未完整披露机构时明确不推断，所有数字均为作者报告。

## 自动驾驶／移动自治

### 1. [Can Policy Structure Compensate for Simplified Training Environments in Autonomous Driving?](https://arxiv.org/abs/2612.02001)

- **作者／机构／提交：** 机构未完整披露；v1，2026-12-01 UTC。
- **问题与创新：** 高保真驾驶仿真覆盖昂贵。论文把连续动作策略写为学习化的交叉熵轨迹优化器（LCEM），只在含直路的轻量模拟器中用模仿学习与 RL 训练，再直接迁移至 CARLA。
- **机制／实验与结果：** 输入为特权 actor 位置/速度和车道边界；在 Longest6 v2，作者报告无微调迁移获得 **61 driving score、91% route completion**，预处理路线参考线后为 **68、98%**。
- **关注价值／局限／跟进：** 为“以策略结构换取场景复杂度”给出实证，但特权状态、路线预处理与 CARLA 内评测限制现实外推；应以感知误差、动态长尾、碰撞/接管和真实道路闭环复核。

## 机器人／具身智能

### 2. [WASD: Writing Agents Steer Dreams](https://arxiv.org/abs/2612.02446)

- **作者／机构／提交：** Xi Lin、Zhixu Li、Wenqian Zhang、Zhenghao Ni、Dayong Fang、Jiachen Li；机构未完整披露；v1，2026-12-01 UTC。
- **问题与创新：** 通用 Agent 推理强但控制慢，RFM/WAM 控制快但 OOD 恢复弱。WASD 让 Agent 改写世界动作模型所想象的未来，而非用长语言提示直接干预动作。
- **机制／实验与结果：** WASD-Zero 在执行前和执行中各读取/编辑一次未来；WASD-Tune 将引导成功 rollout 与少量 Agent 技能数据用于后训练并校准何时启用。LIBERO-Recover 上 OpenWAM **52.2→67.0%**、Cosmos **42.7→61.4%**；Tune 达 **71.8%**，高于 naive post-training 的 **50.1%**，并有真机试验。
- **关注价值／局限／跟进：** 以低 token 接口将慢推理接入快控制；作者也指出 oracle 引导无法弥补缺失执行技能。应测量未来编辑错误、在线延迟、风险动作拦截和跨任务/本体迁移。

### 3. [Relate2Act: A Relationship-Conditioned Policy for Long-Horizon Manipulation](https://arxiv.org/abs/2612.02433)

- **作者／机构／提交：** Daniel Ekpo、Pranav Puranik、Prateksha Udhayanan、Anubhav Gupta、Pulkit Kumar、Abhinav Shrivastava；机构未完整披露；v1，2026-12-01 UTC。
- **问题与创新：** 长程操作会因对象角色和阶段改变而失去 grounding。Relate2Act 显式预测当前命令及其源/目标对象，并以关系是否满足来更新进度和对象绑定。
- **机制／实验与结果：** 关系编码器输出状态，选中对象几何与目标关系条件化 diffusion action decoder；新建 RoboCasa-Relations。作者报告全任务成功 **78.9% vs. 3DDA 46.0%**，新组合 **47.4% vs. 12.1%**，真机 **81.0% vs. 70.0%**。
- **关注价值／局限／跟进：** 将“下一步是什么”与“哪个物体承担角色”分开，适合审计长程故障；仍需覆盖关系识别错、遮挡/多实例、接触安全和未见关系组合。

### 4. [GigaEvo-Robotics: From Failed Rollouts to Reusable Skills for Long-Horizon Tasks in Simulation and on Real Robots](https://arxiv.org/abs/2612.02290)

- **作者／机构／提交：** Egor Cherepanov 等；机构未完整披露；v1，2026-12-01 UTC。
- **问题与创新：** 长程控制器开发依赖反复调试且经验难复用。GigaEvo-Robotics 将 coding agent、成对 rollout 的程序改进与 quality-diversity 搜索结合，并把结果蒸馏进持续技能库。
- **机制／实验与结果：** 子代与父代在相同任务配置运行以暴露回归；库保存可执行 skill、文本洞见和 planner。作者报告 14 个 BEHAVIOR-1K 任务平均 Q-score **0.689**，90 个 MIKASA-Robo-VLA 任务 **98.36%**、RoboMME Original **99.63%**。
- **关注价值／局限／跟进：** 是失败—修复—资产化的完整工程闭环；应独立审计代码执行权限、搜索预算、失败样本偏差、真机损伤和技能库污染/回滚。

### 5. [LeanWAM: Lean Imagination for Efficient World Action Model Training](https://arxiv.org/abs/2612.02077)

- **作者／机构／提交：** Ruonan Yu、Junyi Hu 等；机构未完整披露；v1，2026-12-01 UTC。
- **问题与创新：** WAM 通常继承视频生成器对未来 token 的全深度计算，训练成本高。LeanWAM 认为未来 token 可读取逐层改善的当前观察表征，无须层层更新。
- **机制／实验与结果：** 用 boundary-anchored sparse depth routing 在共享 backbone 中做非对称计算，保留未来视频监督；覆盖 joint prediction、inverse dynamics、representation-only 三种耦合及 LIBERO、RoboTwin 2.0/真机任务。作者报告训练计算最多降 **2.04×** 且成功率提高。
- **关注价值／局限／跟进：** 有利于将 WAM 训练预算用于更多真实/失败数据；“更少想象层”是否损害长尾预测、遮挡恢复、端到端延迟与跨硬件稳定性仍须分项报告。

### 6. [SpeedWAM: Motion-Aware Adaptive Speed Control for Robot Manipulation](https://arxiv.org/abs/2612.02078)

- **作者／机构／提交：** Zihan Guan 等；机构未完整披露；v1，2026-12-01 UTC。
- **问题与创新：** 模仿 WAM 会继承演示的慢节奏，固定高速又损伤成功率。SpeedWAM 令同一 WAM 学习不同时间间隔下的动作/视频，并在运行中选择速度条件。
- **机制／实验与结果：** 从不同 speed 条件生成 action chunk，再用当前状态和历史比较候选。作者报告 RoboTwin 任务时间平均 **1.77×** 加速，相较始终最高速成功率高 **6.38** 点；真机为 **1.67×** 加速、成功率高 **21.67** 点。
- **关注价值／局限／跟进：** 把时序作为策略可调变量而非后处理；应重点测试候选选择的算力时延、接触/力控阶段误加速、紧急减速和 p95 而非均值。

### 7. [Persistent Belief Filtering for Proprioceptive Humanoid Locomotion over Structured Terrain](https://arxiv.org/abs/2612.02168)

- **作者／机构／提交：** Lee Seokju 等；机构未完整披露；v1，2026-12-01 UTC。
- **问题与创新：** 无外感知的人形可用短期本体历史推测地形，却难跨步保存空间对齐的估计。PBF 递归融合当前短窗估计和累积地形 belief，并估计其形状一致性置信度。
- **机制／实验与结果：** belief 与 confidence 直接输入步态策略；仿真提升楼梯攀爬和地形重建，真机覆盖楼梯和斜坡，并含消融。摘要未给出具体数值，不能补写为已证实增益。
- **关注价值／局限／跟进：** 对视觉失效或低成本本体提供持久状态接口；结构规则地形以外的松软/动态表面、漂移累积、跌倒代价和视觉融合仍待检验。

## 趋势总结

- **世界模型正被拆成可编辑、可省算和可变速的控制接口。** WASD、LeanWAM、SpeedWAM 分别处理高层修正、训练计算和执行节奏，评估应同步给出干预错误、p95 延迟和接触安全。
- **长期自治开始把关系、失败和信念作为一等状态。** Relate2Act、GigaEvo 与 PBF 的价值在于状态可更新、经验可复用；关键风险转为状态污染、错误绑定和不可逆试错。
- **驾驶的“简化训练”收益取决于接口假设。** LCEM 的迁移结果值得追踪，但不应把特权观测和 CARLA 分数误读为传感闭环或真实道路安全。

# GitHub 开源趋势晨报｜2026-12-03

## 时间与证据口径

检索截至北京时间 2026-12-03 06:00。下列“日增”来自 GitHub Trending **Today** 页面，非 REST API 字段；当前 stars、forks、语言、许可证和描述由 GitHub Repository API 复核。Trending 页面和 API 的抓取时点不同，不能把两者相减当作精确增量。走红原因均为编辑推断，不代表安全或生产采用背书。

| 项目 | 当前 stars | Trending 当日星增 | 语言／类别 |
| --- | ---: | ---: | --- |
| [Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) | 33,057 | +1,593 | Python／安全 Skills |
| [superpowers](https://github.com/obra/superpowers) | 331,362 | +975 | Shell／Agent 工程方法 |
| [CLI-Anything](https://github.com/HKUDS/CLI-Anything) | 69,918 | +578 | Python／Agent-native CLI |
| [Firecrawl](https://github.com/firecrawl/firecrawl) | 215,320 | +842 | TypeScript／网页知识基础设施 |
| [diagram-design](https://github.com/cathrynlavery/diagram-design) | 77,831 | +807 | HTML／可编辑图表 Skill |
| [last30days-skill](https://github.com/mvanhorn/last30days-skill) | 79,515 | +691 | Python／跨源研究 Skill |
| [stitch-skills](https://github.com/google-labs-code/stitch-skills) | 15,663 | +399 | TypeScript／设计 Agent Skills |
| [opensre](https://github.com/Tracer-Cloud/opensre) | 17,569 | +303 | Python／CI/CD 可靠性 Agent |

## 精选项目

### 1. [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter)

- **确认信息：** 33,057 stars、3,303 forks，Python、MIT；Trending Today **+1,593**。仓库自述为 bug hunting/red-team 的 Claude Code Skill 包，含 85 Skills、16 slash commands 与漏洞报告模式。
- **用途／适合人群：** 需要把安全审查流程系统化的应用安全和平台团队。
- **走红原因（推断）与提醒：** 将公开漏洞知识封装为可调度步骤；使用前须隔离目标范围、网络/凭据、扫描速率和输出留存，且不可将 Skill 结果替代人工授权测试。

### 2. [obra/superpowers](https://github.com/obra/superpowers)

- **确认信息：** 331,362 stars、29,652 forks，Shell、MIT；Trending Today **+975**；定位为 Agentic Skills 框架与软件开发方法。
- **用途／适合人群：** 希望把规格、计划、TDD、复核接入 coding agent 的个人/团队。
- **走红原因（推断）与提醒：** 工程仪式被做成可安装路径，降低重复协作成本；应审核执行命令、模板来源、规则绕过、版本固定与审批边界。

### 3. [HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything)

- **确认信息：** 69,918 stars、6,558 forks，Python、Apache-2.0；Trending Today **+578**。项目目标是让软件具备 Agent 可操作 CLI。
- **用途／适合人群：** 要把 GUI/专业软件流程转为脚本和 Agent 工具合同的开发者。
- **走红原因（推断）与提醒：** 抓住 Agent 难进入真实软件操作面的瓶颈；必须用参数 allowlist、路径限制、子进程/网络控制及 destructive action 确认来约束生成接口。

### 4. [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl)

- **确认信息：** 215,320 stars、11,480 forks，TypeScript、AGPL-3.0；Trending Today **+842**。自述为将 web 与资料库接入 Agent 的知识基础设施。
- **用途／适合人群：** 搜索、抓取、RAG 与研究型 Agent 团队。
- **走红原因（推断）与提醒：** 生产 Agent 更缺可靠外部输入而非单次模型调用；应处理 robots/条款、版权、提示注入、抓取凭据、留存和 AGPL 义务。

### 5. [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design)

- **确认信息：** 77,831 stars、5,423 forks，HTML、MIT；Trending Today **+807**。提供面向多种 coding agent 的 54 类 self-contained HTML/SVG 图表设计。
- **用途／适合人群：** 希望由 Agent 产出可编辑技术图、流程图和设计交付物的团队。
- **走红原因（推断）与提醒：** “能编辑的成品”比纯文字建议更容易融入工作流；仍需审查品牌资产、SVG/HTML 内嵌脚本、可访问性及来源版权。

### 6. [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill)

- **确认信息：** 79,515 stars、7,252 forks，Python、MIT；Trending Today **+691**。自述从 Reddit、X、YouTube、HN、Polymarket 与 web 调研并综合摘要。
- **用途／适合人群：** 需要多源时效研究和可回查线索的分析人员。
- **走红原因（推断）与提醒：** 迎合“把检索变成可复用工作流”的需求；输出应保留原始来源、时间窗和冲突证据，并防范网页提示注入、平台条款与事实拼接。

### 7. [google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills)

- **确认信息：** 15,663 stars、1,854 forks，TypeScript、Apache-2.0；Trending Today **+399**。这是为 Stitch MCP 设计、遵循 Agent Skills 开放标准的 Skills 库。
- **用途／适合人群：** 使用设计/界面 MCP 并希望跨 coding agent 复用能力的开发者。
- **走红原因（推断）与提醒：** 标准化 Skill 分发降低跨工具迁移成本；仍要按 Skill 逐项审计远程调用、文件写入、遥测、模型/素材许可与供应链版本。

### 8. [Tracer-Cloud/opensre](https://github.com/Tracer-Cloud/opensre)

- **确认信息：** 17,569 stars、2,392 forks，Python、Apache-2.0；Trending Today **+303**。自述为开源 CI/CD 可靠性 Agent。
- **用途／适合人群：** 需要把构建/部署故障诊断接入可审计自动化的 SRE 与开发效能团队。
- **走红原因（推断）与提醒：** 将 agent 从编码扩展到 CI/CD 反馈环；接入前应最小化 token/密钥、限制写操作、隔离不可信日志提示、设置变更审批及回滚。

## 技术趋势与社区偏好

- **Skills 从提示集合升级为受治理的执行与交付单元。** superpowers、BugHunter、stitch-skills 和 diagram-design 覆盖工程流程、安全、设计工件；安装便利不替代权限、版本、许可证与证据审计。
- **Agent 的瓶颈继续外移到输入与操作面。** Firecrawl、last30days-skill 解决外部信息，CLI-Anything 和 opensre 进入软件/CI 执行；因此网页注入、凭据、写权限、外部副作用和回滚是共同验收项。
- **热度偏好“立即接入工作流”的组件。** 今日高增项目大多给出直接可调用的接口或模板；star 增长只说明关注度，不说明成熟度、维护质量或适用性。

## 证据链接

- [GitHub Trending Today](https://github.com/trending)：本期日增依据。
- [GitHub Repository API 文档](https://docs.github.com/rest/repos/repos#get-a-repository)：当前 metadata 复核依据。

# 分类总结

## 2026-12-03 新增判断

- **自动驾驶／自主系统：** LCEM 表明简化训练环境可因轨迹优化式策略结构而迁移，但特权 actor/车道状态和路线预处理仍是结果的一部分。今后应将观测假设、参考线质量、闭环碰撞/接管和现实 ODD 分开报告，避免将仿真迁移分数误读成感知闭环安全。
- **机器人／具身智能：** WASD、LeanWAM、SpeedWAM 把世界动作模型拆为高层未来编辑、稀疏训练计算和自适应速度三种接口；Relate2Act、PBF 将关系/地形信念显式留存，GigaEvo 则把失败修复写为可执行资产。新判断是：效率提升只有连同编辑误差、状态污染、接触风险、p95 延迟、权限与回滚才构成自治收益。
- **SLAM／3D／长期自治：** 本期无独立 SLAM 论文改变既有结论；PBF 的本体空间信念补充了“持久状态应带置信度、对齐方式与失效边界”，但不能等同于开放环境地图能力。
- **GitHub Agent／Skills／基础设施／生产力：** BugHunter、superpowers、stitch-skills、diagram-design 将安全流程、工程方法、规范化能力和可编辑工件一并 Skills 化；Firecrawl、last30days-skill、CLI-Anything、opensre 把它们接到外部知识、软件/CI 行动面。采用门槛已从 prompt 质量转为不可信输入隔离、最小权限、不可变证据、变更审批/回滚和许可治理。

依据：[本期 arXiv](reports/2026-12-03/arxiv.md)／[本期 GitHub](reports/2026-12-03/github-trending.md)。

## 2026-12-02 新增判断

- **自动驾驶／自主系统：** AMC-Drive 以 action-conditioned 未来关系消解候选冗余，spatialBSF 再把驾驶世界模型 latent 对齐到可干预的道路实体／关系。新趋势不是增加轨迹或解释标签，而是让候选覆盖与表征干预对 at-fault 后果负责；冻结预测器偏差、关系图谱误标、校准和长尾闭环必须同步公开。
- **机器人／具身智能：** Art2Sim、TGI、RAAG 与 RoboFailAtlas 分别将接触、已知地形、可迁移 gripper—object 关系和失败事件外置为结构化接口。近期效率／泛化不再主要依赖端到端容量，而在于哪些物理状态可查询、复用、拒绝或回滚；真机伤害、跌倒、错误检索与 p95 时延是不可省略的验收项。
- **SLAM／3D／长期自治：** Nav3R 用几何置信度和目标持久性 gate 限制何种重建可写入导航记忆，强化了“地图是受控决策状态而非累计可视化”的判断。空间状态应携带深度来源、时效、上限、拒绝原因与重定位／回滚证据。
- **GitHub Agent／Skills／基础设施／生产力：** superpowers、Cursor plugins、CLI-Anything 将流程、插件和软件操作面资产化，Firecrawl、nginx、OpenVINO 则补齐网页输入、网关和端侧执行。社区正在把 Agent 放进完整工程栈；工具最小权限、网页注入隔离、数据／凭据留存、依赖固定及 AGPL／未声明许可审计应随能力包一同交付。

依据：[本期 arXiv](reports/2026-12-02/arxiv.md)／[本期 GitHub](reports/2026-12-02/github-trending.md)。

## 2026-12-01 新增判断

- **自动驾驶／自主系统：** Argus 把驾驶技能留在低成本 raster 自博弈中，再以少量真实相机对齐移植；这强化了“控制经验与观测外观可分层”的路线，但标签生成、重建、传感延迟和真实道路长尾会在层间积累误差。部署评测必须同时给出闭环风险、接管/碰撞和失配诊断。
- **机器人／具身智能：** BeliefAct 的可证伪假设、COMPASS 的编译 task field、ALV 的执行 grounded action space，均将高层语义变成可在快速执行层消费的中间状态；CogACT2/Parvulus 又把坐标与物理预测作为监督接口。近期重点从“更大 VLA”转向可验证、可撤销的语义—动作编译层，仍须审计状态漂移、接触伤害、p95 时延和急停。
- **SLAM／3D／长期自治：** Mundo 将对象、布局和物性拆为可编辑的 scene program，辅以视觉验证与数值拟合。它支持此前“空间状态应可回查”的判断进一步落到可执行反事实；对象解析/物性估计失败、长期一致性和程序权限必须有来源、置信度与回滚接口。
- **GitHub Agent／Skills／基础设施／生产力：** inkworks-skill、unprompted、ratchet 和 robotics plugin 展示 Skills 由提示资产走向视觉交付、质量规则、确定性约束和物理流程；agent-desktop-fleet/Captae 则扩大沙箱桌面与本地媒体 MCP 执行面。采用前置条件仍是网络/文件/账号最小权限、不可变审计、许可和内容版权。

依据：[本期 arXiv](reports/2026-12-01/arxiv.md)／[本期 GitHub](reports/2026-12-01/github-trending.md)。

## 2026-11-30 新增判断

- **自动驾驶／自主系统：** failure-driven VLA flywheel 以闭环 failure map 分配合成数据预算，海事 latent probe 则把压缩表征直接接到广域移动目标判断。两者共同把“表征/数据是否有用”落回下游行动后果；重建偏差、时间对齐、长尾事件、空间误差和保守回退必须随平均指标一同公开。
- **机器人／具身智能：** RoboEvo² 把 coding-agent 搜索、验证轨迹和策略蒸馏写成递归 harness—policy 闭环，曲面触诊又把内禀几何、接触力与主动采样统一。近期系统不再只扩大策略，而是把失败、物理状态和可复用修复纳入运行资产；试错伤害、错误经验回灌、急停和 p95 成本是硬约束。
- **SLAM／3D／长期自治：** scene-graph EQA 的 answerability 与 AgenTAP 的主动点位复查均显示，记忆价值应按可保留、可验证并能支持下游行动的证据衡量，而非 object F1 或最终问答分数。空间状态需带来源、时效、置信度和撤销路径。
- **GitHub Agent／Skills／基础设施／生产力：** llm.asm、opengame 与 robotics plugin 体现从极简本地运行时到高层可执行工作流的两端扩张；100x-engineer-skill、inspect-robots、agentdream 则把约束、评测和记忆维护推向同一链条。可安装性不能替代构建复现、硬件/工具最小权限、历史记录版本化与许可证审计。

依据：[本期 arXiv](reports/2026-11-30/arxiv.md)／[本期 GitHub](reports/2026-11-30/github-trending.md)。

## 2026-11-29 新增判断

- **自动驾驶／自主系统：** ActRosetta 显示 action 编码细节足以令导航世界模型误差和排名翻转；序贯感知认证又把扫描预算直接系到安全证据。近期“证据进入控制”的问题已延伸到动作接口本身：必须同时固定训练—rollout 编码、传感偏置假设、footprint 和闭环风险，不能以离线视频误差替代。
- **机器人／具身智能：** SOLVE、ELMO 与 RePace 分别压缩空间关键位姿、语义阶段和演示时间，Agentic Robotics 则把 VLM—VLA harness 作为可比较系统。共同趋势是动作粒度可变且须可审计；接触冲击、插值碰撞、恢复策略和 p95 时延比平均成功率更重要。
- **SLAM／3D／长期自治：** BOP-Refer 中最佳模型的 2D/3D grounding 差距说明，语言视觉对齐不能直接充当公制空间状态。长期空间表征应公开尺度、深度、遮挡和下游抓取/规划后果。
- **GitHub Agent／Skills／基础设施／生产力：** 100x-engineer-skill 与 safe-anything 将验证/扫描前移；clipy、Captae、v2 又将屏幕、媒体和视频项目交给 Agent 消费。社区正扩大“真实工作证据”的可访问面，脱敏、最小权限、可撤销访问、许可证与保留周期须随接口一同交付。

依据：[本期 arXiv](reports/2026-11-29/arxiv.md)／[本期 GitHub](reports/2026-11-29/github-trending.md)。

## 2026-11-27 新增判断

- **自动驾驶／自主系统：** FeaXDrive2 将车体角点而非抽象参考点作为对场景取证的 query，并用车身几何反事实分析验证安全差异。它把近期“信息进入控制前须有证据”的判断推进到车体扫掠层；仍需以真实定位延迟、不同车型、动态体和近失事件检验。
- **机器人／具身智能：** Cairn 以持物 SE(3) 轨迹 steer 冻结 VLA，DexLink 以接触模板串联策略参考，RoboEvo²/DemoFoundry 又将验证过的程序和轨迹写回可复用资产。趋势是把可编辑几何、接触与失败筛选置于主策略外；接触力、试错伤害、沙箱权限和版本回滚必须成为同等一等指标。
- **SLAM／3D／长期自治：** MERLoc 将 3DGS 参考按机器人姿态离线扩展、预编码后检索；Memory Is Not Ground Truth 则在负视觉证据相关时撤销记忆的行动权而不宣告目标消失。长期空间状态的设计重点已从保存更多观测变为限定何种状态可驱动行动、何时恢复或隔离。
- **GitHub Agent／Skills／基础设施／生产力：** dsh-superagent、agent-autoloop、AgentRun、Orca 与 t3code 显示社区从 Agent “能做什么”转向后台持续执行、远程接管、fleet 与 durable control plane；raea 则将这一执行面延伸到本地 GPU 创作工件。便利性同步放大凭据、文件、网络、成本和不受信任代码风险，最小权限、取消语义、审计与许可证核验是采用前置条件。

依据：[本期 arXiv](reports/2026-11-27/arxiv.md)／[本期 GitHub](reports/2026-11-27/github-trending.md)。

## 2026-11-26 新增判断

- **自动驾驶／自主系统：** DriveAnswer 将“证据不足时拒答”与 grounding、语义正确性合并评测；MemAnchorWorld 再按预测时域检索历史占据证据，GeoVLDrive 则将几何、关键体运动和动作排序写入可分项的 latent 状态。近期趋势不再只问模型能否给出答案或轨迹，而是追问什么证据允许其进入控制；必须用闭环碰撞、误拒成本、记忆过期和 p95 时延检验这些中间门。
- **机器人／具身智能：** OmniAct 用运动学图把跨本体差异直接条件化，PyRUA-Dex 将 coding-agent 探索沉淀为程序技能，iWAM 只保留对动作有判别力的世界模型特征以压缩想象成本。规模化路径正转向形态—程序—算力的明确接口；合成形态覆盖、真机试错损伤、程序权限和尾延迟仍是同等重要的边界。
- **SLAM／3D／长期自治：** GOLD-SLAM 对 LiDAR 未覆盖的全景区域引入视觉跟踪，并以深度感知扩展／修剪控制增量高斯图污染。它强化既有判断：长期空间状态不应只提高重建分数，还应公开盲区补偿、内存增长、动态误配和跨时回环的隔离／回滚证据。
- **GitHub Agent／Skills／基础设施／生产力：** neonclipping、kurocat 和 sprite-stacking 反映社区对本地可交付媒体／桌面工件的偏好；deslop-please 与 Lean 形式化项目则代表把可执行约束和机器检查带入生成时代。无论输出是短视频、overlay、代码还是证明，素材权利、输入／MCP 权限、构建可复现性与许可证仍是采用前置条件。

依据：[本期 arXiv](reports/2026-11-26/arxiv.md)／[本期 GitHub](reports/2026-11-26/github-trending.md)。

## 2026-11-25 新增判断

- **自动驾驶／自主系统：** MoOP 将推理和动作能力拆开保留，CoSel 将协同信息限制为可追溯的候选重选，P2-TTA 则用规划后果拒绝不良在线更新。三者共同说明，部署自动驾驶基础模型的关键是明确哪些信息可改变控制、何时必须拒绝或回滚；候选覆盖、通信/传感失效、p95 时延仍须与平均分并列。
- **机器人／具身智能：** ACAP 按物理依赖划分 Agent 并发，WeaveVLA 将可演化的 3D 关系作为动作接口，Real2Worlds2Real 把仿真构建和学习过程沉淀为 Skills。具身能力正由单一策略扩展为可拆分、可累积的运行流程，但接触事故、标定漂移、生成世界偏差和真机验证成本不可被系统架构掩盖。
- **SLAM／3D／长期自治：** GlanceNav 的固定大小流式状态与关键帧选择补充了长期空间状态的资源维度：地图/记忆不只要可回查，还须明确其保留、替换和错误回退条件；平均步时不能替代最长任务和尾延迟证据。
- **GitHub Agent／Skills／基础设施／生产力：** 本期新仓库从 profile 后局部改写、session 蒸馏，到模拟器、桌面 Agent、本地训练和图表工件，形成“测量—生成—验证—复用”链条。社区仍偏好本地可控能力，但权限、秘密、数据/权重许可、模拟—真机差异与资源治理是共同准入门槛。

依据：[本期 arXiv](reports/2026-11-25/arxiv.md)／[本期 GitHub](reports/2026-11-25/github-trending.md)。

## 2026-11-24 新增判断

- **自动驾驶／自主系统：** GAC 将通用模型约束为只复核/重选专用规划器候选，赛车半参数学习再把物理参数和数据残差置于共同、单调接受的在线更新门。二者共同指向：把大模型或学习模型接入控制回路时，候选覆盖、风险校准、p95 推理时延和失效回退都要先于单一闭环分数审计。
- **机器人／具身智能：** Task2Hand 用证据化 gate 管住形态生成，NoPeWorld 从冻结视频 DiT 读出碰撞风险，受损机器人以 capability contract 向规划器交付风险—时间后果，EvoTER 又以新会话整任务收益验收 Skill 更新。具身世界模型/Agent 的核心不再只是生成能力，而是输出能否被下游验证、拒绝、组合与回滚。
- **SLAM／3D／长期自治：** 本期没有独立 SLAM 论文；神经形态 rover 把事件视觉、音频芯片和 ROS 2 行为调度接成端侧闭环，补充长期自治的系统要求：感知状态必须连同端到端时延、能耗、传感冲突与硬件降级策略一起报告，不能只给离线识别率。
- **GitHub Agent／Skills／基础设施／生产力：** CLI-Anything、Firecrawl、OpenSRE 将软件操作、网页数据和 CI/CD 排障串成 Agent 执行链；diagram-design、AFFiNE 与 OpenVINO 同时显示对可编辑工件、本地知识空间和端侧推理的偏好。命令 allowlist、网页提示注入隔离、生产审批、数据 ACL、AGPL/`NOASSERTION` 许可证核验仍是上线前置条件。

依据：[本期 arXiv](reports/2026-11-24/arxiv.md)／[本期 GitHub](reports/2026-11-24/github-trending.md)。

## 2026-11-22 新增判断

- **自动驾驶／自主系统：** BADAS-3.0 展示单前视相机时空头在跨相机 rig 上优于重型多相机模型，FastRoverVLA 用持久速度—曲率缓冲区将低频 VLA 接到高频越野控制，GeoPillars 则揭示检测头分辨率常掩盖复杂主干的真实贡献。工程迭代应优先分离接口收益、分辨率基线、开环与实车闭环差距。
- **机器人／具身智能：** PhyDEX 暴露前沿 VLA 在抛掷动力学外推上的物理盲区（成功率均低于 3%），TacInno 证明必须剥离视觉—动作可解释部分才能让触觉监督生效，RoC 与 SAFI 分别把“按需唤醒大模型”和“中途接管安全保持”写成显式运行契约。物理可靠性与过程态可中断性须作为独立评测维度。
- **SLAM／3D／长期自治：** I See You 用互相观测几何校验把多机无基础设施 LiDAR 配准的错误假设在建图前拒掉，与此前多期局部/全局图修剪判断一脉相承：防错边污染全局状态往往比事后优化更关键。
- **GitHub Agent／Skills／基础设施／生产力：** `ffmpeg-skill`、`app-store-compliance`、`last30days-skill`、`stitch-skills` 与 `bend` 显示社区正从通用提示词转向垂直工具契约、发版规则守卫与形式/确定性验证语言，同时 `nginx` 与 `minimind` 体现网关底座与可复现基础训练的回温；目录/API 写权限隔离、非标准许可证（如 OpenRoots Agent License 2.3）和合规条款复核不可跳过。

依据：[本期 arXiv](reports/2026-11-22/arxiv.md)／[本期 GitHub](reports/2026-11-22/github-trending.md)。

## 2026-11-21 新增判断

- **自动驾驶／自主系统：** SpecFlow 将多主体未来先放进加速度谱，AnyVIO 则让视觉基础模型接受 IMU 的度量约束。预测与定位的共同问题不再只是平均误差，而是动力学/尺度在低质观测、急剧状态变化和长程运行中何时失效；闭环评测应并报校准、尾延迟和保守退化。
- **机器人／具身智能：** AgentRoboCritic、R2-VLA、PGX 分别将动作意图审计、求助阈值、物理谓词切换变为运行时接口，Awaken-HI 再以大规模同步全身经验扩大可学习行为。规模化数据不能替代错误触发、恢复成本、接触伤害和人类介入延迟的可测契约。
- **SLAM／3D／长期自治：** AnyVIO 与 Accord 均让稠密/学习式几何回到 IMU、多视锚点和因子图可校核的尺度状态。长期地图应保存证据来源、同步与更新时间，并在动态物体、跨设备和重访变化下公开漂移、重定位和回滚成本。
- **GitHub Agent／Skills／基础设施／生产力：** Superpowers、Cursor plugins、CLI-Anything、Firecrawl、OpenSRE、diagram-design 与 AFFiNE 表明社区正拼接能力包、数据层、执行/运维和可编辑工件的完整交付链。权限最小化、数据权利、写入审批、可回放日志、依赖/许可证审计是跨层的共同准入门。

依据：[本期 arXiv](reports/2026-11-21/arxiv.md)／[本期 GitHub](reports/2026-11-21/github-trending.md)。

## 2026-11-19 新增判断

- **自动驾驶／自主系统：** 低频 V2X 预测、FIRE-Drive 的可行锚点与 ID-MAE 的驾驶员状态共同把通信、候选风险和人类状态带回闭环接口。部署评测应同时公开预测校准、候选遗漏、误报交互、p95 时延与真实道路的保守退化，不能由单一轨迹或聚合驾驶分数替代。
- **机器人／具身智能：** TCP4D 把视频压缩为跨本体 TCP 轨迹，SR-VLA 把推理空档变为可校验的投机计算，EvoNav 再将经历沉淀为可检索知识。数据、缓存和记忆只有具备尺度/时效来源、错误隔离与回滚时，才是长期自主能力而非新的状态污染源。
- **SLAM／3D／长期自治：** EvoNav 的经验原子和 TCP4D 的共享 4D 状态补强既有判断：可复用空间/动作表征应为下游任务保存时间、几何与证据来源；在环境重布置、遮挡与跨本体条件下，还须测状态过期、重定位和恢复成本。
- **GitHub Agent／Skills／基础设施／生产力：** uv、nvm、Appwrite、n8n、OpenVINO 与 Svelte 显示 Agent 热度正拉动从开发环境到交付界面的普通基础设施。可复现依赖、连接器凭据最小权限、可终止/可回放工作流、端侧 p95 与数据保留正在成为采用前置条件。

依据：[本期 arXiv](reports/2026-11-19/arxiv.md)／[本期 GitHub](reports/2026-11-19/github-trending.md)。

## 2026-11-18 新增判断

- **自动驾驶／自主系统：** FlowRow 把田间远期目标交给局部生成式路径策略，Polygraph 用跨 session 的证据门和增量图优化维护重访轨迹。两者共同说明，长期移动自治需要把目标条件、尺度/时间来源与错误约束的拒绝机制暴露出来；仿真成功或平均轨迹误差都不能替代打滑、外观变化和误回环的闭环恢复证据。
- **机器人／具身智能：** ScaleVLA 扩大视觉语言表征，Lazy-MOSAIC 将 learned world model 收窄为搜索假设，ForceHarness 又将毫秒级接触闭环置于冻结模型下方，WinDEX 则扩展世界坐标动作采集。近期扩展路线不只是参数或数据增加，而是把慢推理、快控制、验证门与采集几何分层；必须并报 p95 时延、校准误差、覆盖外状态与超力/碰撞代价。
- **SLAM／3D／长期自治：** Polygraph 的在线多 session 位姿图和 WinDEX 的视觉惯性世界坐标手部轨迹补强原有结论：可复用空间/动作状态应可回查其跨时约束和尺度来源，并允许错误边被隔离、修剪和重算。
- **GitHub Agent／Skills／基础设施／生产力：** LoopForge、Cursor plugins、Superpowers、AG-UI 与 ECC 从编排、扩展、工程流程、交互协议到跨 harness 记忆形成一条运行面。社区正在把 Agent 接入团队而非只提高单次生成；不可绕过的审批、工具最小权限、事件/日志治理、供应链固定与许可证仍必须贯穿各层。

依据：[本期 arXiv](reports/2026-11-18/arxiv.md)／[本期 GitHub](reports/2026-11-18/github-trending.md)。

## 2026-11-17 新增判断

- **自动驾驶／自主系统：** Disturbance-Aware Planning 只把观测预算投向会改变任务路径的扰动区域，PoliMop 则用策略 rollout 而非静态几何界定可达性。规划质量应同时暴露不确定性是否校准、控制策略覆盖何处失效及在线求解的尾延迟。
- **机器人／具身智能：** PEAR、OaP、PROOF 与连续体接触模型分别将推理后训练、语言—控制编译、感知 OOD 回退和摩擦形变变成明确接口。可扩展具身系统正由“端到端会做”转向“每层何时可信、何时退化、如何被物理约束”。
- **SLAM／3D／长期自治：** 本期没有独立的 SLAM／持久建图主线；扰动 belief、策略依赖可达性与数字孪生 rollout 仍补强既有结论：长期状态应带来源、不确定性和对下游控制的实际影响，不能由静态地图分数替代。
- **GitHub Agent／Skills／基础设施／生产力：** Plannotator、Open Code Review、DevTools MCP、Arcane 和研究型 Skills 依次覆盖人工决策、规则化检查、环境观测、运行底座和证据生产。Agent 运行面扩展的同时，最小权限、原始来源复核、日志/凭据治理与许可证审计成为共同前置条件。

依据：[本期 arXiv](reports/2026-11-17/arxiv.md)／[本期 GitHub](reports/2026-11-17/github-trending.md)。

## 2026-11-16 新增判断

- **自动驾驶／自主系统：** 塌陷地形训练以共享几何、独立失效状态换取大规模恢复策略采样，MotionSkill 则把视频参考、形态映射与闭环接触校正拆分。移动自治的训练可扩展性不能替代地形失配、遮挡、误触发与不可逆动作的闭环安全证据。
- **机器人／具身智能：** 遥操意图解码、分钟级动作跟踪训练与 critic-gated memory 分别让人机交接、训练成本和历史选择显式化。持续自主的关键不仅是会做任务，更是知道何时接管、何时保存失败、何时拒绝继续；意图／critic 校准错误必须被当作物理风险。
- **SLAM／3D／长期自治：** Spatial Foundry 的共同坐标和 LiveGeo 的可验证演化历史共同强化既有判断：空间／外部状态应带来源、更新时间和变化证据。静态评分不能说明状态过期后的决策可靠性。
- **GitHub Agent／Skills／基础设施／生产力：** Stitch Skills、SkillEvaluator、ggml、安全审计 bundle 与 Web guidance 将能力分发、评价、执行、权限和规则串为一条链。社区偏好已从“装更多 Skills”转向可测收益与可控执行，但供应链、评测偏差、写权限、凭据和许可证仍是采用门槛。

依据：[本期 arXiv](reports/2026-11-16/arxiv.md)／[本期 GitHub](reports/2026-11-16/github-trending.md)。

## 2026-11-15 新增判断

- **自动驾驶／自主系统：** DashBench 将 driving VLM 的危险漏判和幻觉置于长尾视频中检验，Triplet Incremental Training 则把几何缺口以可移除的深度支路接入通用 VLM。二者共同说明，流畅解释或单一感知分数不足以证明驾驶智能；必须连同深度误差、反例校准、时延与闭环控制后果报告。
- **机器人／具身智能：** ACE-CaP-0、EgoX、InneR 与连续动作先验分别把经验复用、跨本体接口、无关扰动和长程搜索写为独立部件。规模化的核心正从“更多演示”转向可复查的程序、表示和不变性，但真机失败恢复、程序权限及接触突变不能由平均成功率替代。
- **SLAM／3D／长期自治：** AstroMemBench 显示同 session 分数不能区分长期 memory 和检索；重启、状态追踪、资源预留及错误历史应成为长期自治的默认评测轴，而不是附加案例。
- **GitHub Agent／Skills／基础设施／生产力：** Skills、AG-UI、Univer、推理引擎、token 压缩与审批编排同榜，链条已覆盖知识资产—交互—工件—成本—交付。采用仍须先审计数据时效、写权限、凭据、基准和 `NOASSERTION`／AGPL 许可边界。

依据：[本期 arXiv](reports/2026-11-15/arxiv.md)／[本期 GitHub](reports/2026-11-15/github-trending.md)。

## 2026-11-14 新增判断

- **自动驾驶／自主系统：** ProtoVis-Nav 将未来目标位置的视觉表征作为航点生成条件，UAV-Flow++ 则用连续动作、任务验收和真实/仿真数据来检验语言落地；二者都说明仅凭路线语义不足以保障近距离飞行。后续必须拆分报告想象误差、状态估计误差、时延与碰撞风险。
- **机器人／具身智能：** HEIR、XBot-Omni、FORGE 和 SALA 分别将人的意图、机器人表达、接触等效力和跨形态动作语义变为独立接口。具身模型的扩展不再只是增加多模态输入，而是要验证这些接口在人—机动力学、隐私边界和故障恢复上的闭环作用。
- **SLAM／3D／长期自治：** CT-SGAL-LIO 以固定小滞后内插减少 posterior 跳变，强调短时平滑和全局漂移是不同目标；长期自治输出应同时公开控制可用的尾延迟与持续全局一致性。
- **GitHub Agent／Skills／基础设施／生产力：** 日榜将 guidance、协作计划、浏览器调试、代码审阅、安全验证、监测和连通性串为工程链。社区偏好从“调用模型”继续转向有证据、有审批、可监测的执行面，但权限、凭据、留存和供应链审计仍是前置条件。

依据：[本期 arXiv](reports/2026-11-14/arxiv.md)／[本期 GitHub](reports/2026-11-14/github-trending.md)。

## 2026-11-13 新增判断

- **自动驾驶／自主系统：** SIGMO 与 RiSE-Drive 分别把让行关系和长时尾部风险放到候选选择接口；生成轨迹之外，能否解释并量化“为什么选它、最坏会怎样”正成为闭环评估的关键。
- **机器人／具身智能：** MetaWAM 与 GPF 都反对将表示当作无差别容量：前者要求机器人条件贴合视频模型先验，后者要求物理上下文按控制收益而不是预测误差考核。
- **SLAM／3D／长期自治：** GEMOR-GS 的外参—全局重建—重定位链和海事情景图的实体/地点/海域分层表明，长期记忆须同时处理几何精度、重入能力及随时间维持的身份一致性。
- **GitHub Agent／Skills／基础设施／生产力：** 本期将版本化 guidance/skills、终端与工具执行、行动记录、安全验证及本地推理同时推上榜单；社区偏好正在从单点 Agent 能力转向可治理的执行链。

依据：[本期 arXiv](reports/2026-11-13/arxiv.md)／[本期 GitHub](reports/2026-11-13/github-trending.md)。

## 2026-11-12 新增判断

- **自动驾驶／自主系统：** ForeseeDrive 将对未来交互、占据和 TTC 的预测前移到候选生成，HiPFuse 则把边缘 LiDAR 语义改善连到里程计和回环后果。新趋势不是只提高感知/轨迹的平均分，而是让未来条件与传感表示对闭环状态负责；候选覆盖、尾延迟、天气域偏移和真实碰撞风险仍须分项公开。
- **机器人／具身智能：** 事件索引 memory 揭示时间采样 VLA 会把等待错当进展；DexSeed 先生成可执行的示范，LaST0.5 在 world model 和动作间加入交互 latent，BEHAVIOR 解法再把阶段、训练预算和可恢复评测基础设施打通。共同结论是中间状态必须能被打断、核验和恢复，不能只用总成功率验证。
- **SLAM／3D／长期自治：** HiPFuse 的点—高度分区 BEV 将单帧语义提升连接到定位与闭环召回，补充既有判断：空间感知的压缩/实时性需要同时报告下游状态估计影响、动态对象偏差和跨硬件尾延迟；这不是持久地图更新本身的证据。
- **GitHub Agent／Skills／基础设施／生产力：** Guidance/Skills、设计系统、规划型审计、浏览器/家庭 MCP 和安全 CLI 同榜，形成规范—计划—执行—审计的完整工作流。社区偏好正由单点 Agent 转向可复用且受约束的交付链，但安装供应链、写权限、凭据、数据留存和许可证仍是不可跳过的上线门槛。

依据：[本期 arXiv](reports/2026-11-12/arxiv.md)／[本期 GitHub](reports/2026-11-12/github-trending.md)。

## 2026-11-11 新增判断

- **自动驾驶／自主系统：** SAM-VTP 将视频记忆、实测几何和连续可通行评分接入同一规划输入，zonotope tracking tube 则为名义轨迹补上可证明执行偏差界。近期移动自治正在从“预测一张地图/一条轨迹”转向维护时序状态和可认证误差，但深度漂移、扰动界和在线算力仍须与闭环碰撞/保守拒绝共同报告。
- **机器人／具身智能：** WICL 的 Task Memory、SWAM 的跨模态数据配方、LingBot-Touch 的跨传感器 token 与随机真机挑战，分别将经验、监督、触觉与评测不确定性抽成独立资产。其共同边界是模拟经验污染、异构硬件偏移、统计功效和接触失败；成功率不能替代这些运行条件。
- **SLAM／3D／长期自治：** Compass 1 把稀疏关键帧和显式历史地图用于近两分钟回溯，补充“空间状态应可回查”的判断：长期自治还必须暴露何时检索历史、历史是否过期以及单目尺度/遮挡造成的漂移。
- **GitHub Agent／Skills／基础设施／生产力：** 两类 Skills 与 design system、Web 框架、浏览器/家庭 MCP、长上下文压缩同榜，形成经验资产—应用工件—执行面—状态层的链条。社区热度不降低执行权限、凭据、记忆数据生命周期和 `NOASSERTION` 许可的审计要求。

依据：[本期 arXiv](reports/2026-11-11/arxiv.md)／[本期 GitHub](reports/2026-11-11/github-trending.md)。

## 2026-11-10 新增判断

- **自动驾驶／自主系统：** 闭环测试需要先保证目标交互已发生，再讨论 ego 失败；越野可通行性也应以车—控制器组合实际执行完整路径的概率，而非逐点姿态裕度衡量。评测和规划都在从静态场景/几何阈值转向执行分布，但仍要审计 orchestrator 干预、概率校准和真实地形失配。
- **机器人／具身智能：** AMP1、Grasp-TAGS、MDF++ 与 SURE 分别把通用 Agent 执行、接触前下游价值、视觉—触觉表示和示范多解性显式化。近期关键不只是扩充数据，而是说明为何某一抓取/动作表示能在执行中成立；真机安全、触觉漂移、记忆污染与尾延迟仍是共同边界。
- **SLAM／3D／长期自治：** 本期没有独立 SLAM 新结论；EGT 以地形、接触和闭环轨迹预测服务路径选择，补充了长期自治中“地图/地形必须对控制后果负责”的判断，但不构成持久定位或地图更新证据。
- **GitHub Agent／Skills／基础设施／生产力：** Skills、可编辑 design system、quickstarts、browser CLI、家庭 MCP 和持久 Agent brain 同时上榜，表明社区偏好可复用说明、可交付工件与能进入真实执行面的接口。命令审计、凭据/设备最小权限、记忆数据生命周期和许可证仍先于热度。

依据：[本期 arXiv](reports/2026-11-10/arxiv.md)／[本期 GitHub](reports/2026-11-10/github-trending.md)。

## 2026-10-27 新增判断

- **自动驾驶／自主系统：** DriveMind 在闭环驾驶中保留多个场景假设并随新观测重加权，在 Bench2Drive 歧义场景显著改善；DriveOSS 则把未知物体纳入真实多传感器 3D 分割基准。驾驶感知正在从“给一个类别/解释”转向保留不确定解释并显式识别分布外对象，仍需验证校准和安全动作收益。
- **机器人／具身智能：** DexPort 让采集接口直接记录可执行手部命令，Backtrack 用极小预测头触发冻结 VLA 回退重试，ViT-H 以跟踪结果反向偏好训练动作生成器，SceneBloom 用几何编译保证生成场景可模拟。数据、执行、恢复和仿真环境都开始提供可测接口；真机跨本体、不可逆动作与长期失败代价仍是关键边界。
- **SLAM／3D／长期自治：** DriveOSS 扩大真实 3D 感知对未知物体、天气与多传感器的评测覆盖，但没有提出持久地图或跨时段更新机制；不应把开放集分割结果等同于长期地图自治，后者仍需对象重定位、地图污染和状态时效证据。
- **GitHub Agent／Skills／基础设施／生产力：** AWS 工具包与 gh-aw 分别把 Agent 放入云资源操作和 GitHub Actions，Firecrawl 补网页数据层；openpencil 与 claude-seo 则把设计和 SEO 知识封装成可调用工作流。社区偏好正在从通用模型接口走向领域工具、现成产物与可审核运行面，但榜单星增不能证明安全或生产采用。

依据：[本期 arXiv](reports/2026-10-27/arxiv.md)／[本期 GitHub](reports/2026-10-27/github-trending.md)。

## 2026-10-25 新增判断

- **自动驾驶／自主系统：** To Route or to Adapt 显示，从既有专家中路由在三个留出地图上收益有限，而仅 20 个目标区域样本的奖励微调改善开环侧向偏差；nuPlan 闭环成绩却下降。修正“目标域小样本适配足以提升泛化”的简单判断：必须同时报告闭环风险、退化轨迹与旧 ODD 保留。
- **机器人／具身智能：** P² 从成功演示训练的 VLA 内部进度 probe 可在无需失败样本或外部 VLM 下检测偏离；人形控制把稀疏接触计划作为全身动作接口，AstroBench 则量化通用桌面策略迁移至自由漂浮捕获的落差。自治能力开始包括“执行时监测”和物理交互状态，但监测信号本身不构成安全保证。
- **SLAM／3D／长期自治：** 稀疏 topometric graph 在跨 session 室内导航中以约 0.02 MB 表示替代 2.81 MB 点云，同时测试噪声里程计和中度场景变化；Joint-CI 通过保留机器人—地图联合协方差避免多机重复融合过度自信。地图压缩与共享都应连同定位退化、协方差一致性、通信成本和实机证据一起评估。
- **GitHub Agent／Skills／基础设施／生产力：** coding-agent 安全审计 Skill、知识工作插件与 Cursor 插件持续回到榜单；CLI-Anything 和 ComfyUI 的周增量显示社区仍偏好可执行接口和可复用生成工作流。新增 microduck 实体机器人观察，但其 Trending 排名只获一处第三方榜单支持；star 增长和技能封装均不等同于维护质量或实际采用。

依据：[本期 arXiv](reports/2026-10-25/arxiv.md)／[本期 GitHub](reports/2026-10-25/github-trending.md)。

## 2026-10-24 新增判断

- **自动驾驶／自主系统：** 驾驶 VLA 的自然语言理由需通过文本与视觉反事实干预验证其是否影响轨迹；LiDAR 分割将扫描射线结构纳入投影表示，越野导航则把高程不确定性传入风险规划。可解释性、感知指标和风险地图都不能替代闭环轨迹与真实道路验证。
- **机器人／具身智能：** OpenTac 将可定制剪切触觉皮肤和高频局部采样做成完整工具链；FocusVLA 按未来意图路由多视角，DiffDreamer 将外部世界预测与本体可微动力学分开优化。策略表现开始由传感/观察接口和物理控制结构共同决定，迁移时需审计硬件和时延。
- **SLAM／3D／长期自治：** UniFlowWAM 把 3D scene flow 升为 world-action model 的一等模态；RaSFNet 保留射线距离与扫描拓扑，ProTrav 将概率高程延伸为概率可通行代价。空间状态的目标从“有地图”转向表达变化、观测密度和风险来源。
- **GitHub Agent／Skills／基础设施／生产力：** OpenShell 的 sandbox 策略、Paperclip 的目标/预算/审批治理和 ECC 的跨 harness 工作流共同指向 Agent 运行时管理；diagram-design、PPT Master 则把重点延伸到可编辑成品。榜单仍需排除异常增量并审查执行权限、事实质量和维护状态。

依据：[本期 arXiv](reports/2026-10-24/arxiv.md)／[本期 GitHub](reports/2026-10-24/github-trending.md)。

## 2026-10-23 新增判断

- **自动驾驶／自主系统：** DriveMLP 的 nuPlan 对照实验显示闭环训练策略可让轻量 MLP 在 Reactive 评测超过更复杂模仿学习规划器；FaultGene 则将场景生成纳入真实硬件 HIL 故障反馈，关注点由仿真覆盖推进到目标栈上的可复现后果。无人机 TDOA 结果还显示 LOS 基站几何和系统偏差可能比提高带宽或加复杂滤波更关键；上述方向仍需跨场景和实测验证。
- **机器人／具身智能：** AW-0 将可执行技能程序并入视频—动作联合预测，CW-WAM 把接触 wrench 变成预测与控制参考；ASTEROID 用 on-policy 历史蒸馏出信息搜寻行为。不同方法都把任务过程中的结构化计划或反馈状态接入策略，而不只优化静态视觉/语言输入。
- **SLAM／3D／长期自治：** GeoMem-VLA 以紧凑几何 token 和事件帧记忆替代每步完整 3D 重建，RangeNav 则用任务对齐的全景 LiDAR 表征支持 OOD 与真机导航；空间表示开始按动作需求保留，而不是只追求可视化重建。
- **GitHub Agent／Skills／基础设施／生产力：** 本期新样本把 Agent 带入 CAD、可编辑视频和 Android 真机流程，Freehire 代表岗位搜索这样的垂直工作流；上下文优化与角色模板继续获得 star 增量。社区偏好更像“可编辑工件/可操作环境”，但榜单数据并不能验证采用率，项目自报、权限、个人数据处理和许可证仍需独立核验。

依据：[本期 arXiv](reports/2026-10-23/arxiv.md)／[本期 GitHub](reports/2026-10-23/github-trending.md)。

## 2026-10-22 新增判断

- **自动驾驶／交通系统：** AERM 以可解析符号式从多源轨迹发现跟驰律，控制变量评测则显示经验记忆的表观收益可能由 warmup 抽样、提示 token 和基线移植共同制造；鲁棒 LiDAR 进一步把受扰精度、平均时延和显存放进同一配置目标。后续应报告跨种子、最坏时延、扰动真实度与安全代价。
- **机器人／具身智能：** AdaDex 将人类动作先验与目标扰动下的稀疏成功奖励混训；UniWALM 让文本记忆回流到统一动作/视频生成，并以轨迹恢复目标稳住 action stream。Industrial ReMEmbR 把车队记忆改成边缘编码、按需解码，PUN 则把执行噪声写入可复用的规划值场；共通考题是记忆错误、模型失配、延迟和真机回退。
- **SLAM／3D／长期自治：** CoGaussian 以稀疏、基础模型对齐的 Gaussian 交换开放词汇几何语义，Industrial ReMEmbR 以内容—位置—时间索引机器人车队的视频记忆；空间状态正从单机地图扩展为可通信、可回查的多主体记忆，但需同时公开带宽、坐标误差、隐私残留与更新时间。
- **GitHub Agent／Skills／基础设施／生产力：** 本期榜单将 LLM serving、Postgres 应用底座与跨 harness 插件目录、Agent 原生视频/创作工作台并列；社区偏好从模型包装层转向可进入业务流程的运行基础设施与可编辑产物。CRM 许可证、素材版权、Agent 外部工具权限仍是采用前置审计。

依据：[本期 arXiv](reports/2026-10-22/arxiv.md)／[本期 GitHub](reports/2026-10-22/github-trending.md)。

## 2026-10-21 新增判断

- **自动驾驶／移动规划：** Drive2Gauss 把生成驾驶视频转为可换视角的 4D Gaussian，CAOS-SLAM 则在未知动态物体下保持 30 FPS 定位；生成场景和动态过滤都应进一步报告滚动误差、触发延迟与闭环碰撞，而不只是重建或定位平均值。
- **机器人／具身智能：** Ropedia W0、PhysWord 与 HAF-VLA 分别把跨本体经验、物理动作词和人形全身阶段写进中间表示；扩展 VLA 的关键从更大主干转向可迁移的运动学、阶段依赖与真实接触回退。
- **SLAM／3D／长期自治：** CAOS-SLAM 的未知对象轨迹与 Drive2Gauss 的动态显式场景共同强化“空间状态必须可回查、可更新、带不确定性”的判断；生成几何不能替代传感器失效与地图污染审计。
- **GitHub Agent／Skills／基础设施／生产力：** 今日榜单把求职、审计、fleet、代码约束、知识图谱、上下文压缩与知识工作插件连成完整 Agent 运行面；社区偏好可安装、可观测、可交付的系统，但凭据、数据 ACL、压缩遗漏和许可证仍是采用前置条件。

依据：[本期 arXiv](reports/2026-10-21/arxiv.md)／[本期 GitHub](reports/2026-10-21/github-trending.md)。

## 2026-10-20 新增判断

- **自动驾驶／移动规划：** SparseMax-dSTL 将长时域安全规格的梯度分配变成可证明接口，TransNav 则用端到端点云控制减少演示依赖；两者都不能把仿真约束满足替代感知延迟、模型失配与真机回退审计。
- **机器人／具身智能：** Blind Assembly、PRIME 与 Robot Metareasoning 分别把接触证据、任务进度和计算预算显式化。近期“自适应”不再只指参数更新，而是要求系统能说明何时相信本体感觉、何时视为进展、何时暂停动作重新计算。
- **SLAM／3D／长期自治：** StopWatch 以目标 grounding 分离感知与策略瓶颈，F-LIVO 保留可校准的跨模态几何测量；长期空间状态除压缩外还应公开来源、协方差和失效条件。
- **GitHub Agent／Skills／基础设施／生产力：** 新项目将版本化 Agent 动作、双系统记忆、音频/OCR/时序输入与 Blender 工件编辑连接为一条状态—数据—可交付资产链。仓库热度不能取代权限、数据保留、模型权重许可和产物溯源审计。

依据：[本期 arXiv](reports/2026-10-20/arxiv.md)／[本期 GitHub](reports/2026-10-20/github-trending.md)。

## 2026-10-19 新增判断

- **自动驾驶：** FastVLA 将视觉 token 预算变成任务与时间条件，FALCON 则把占据网络的最坏时延前移到 FPGA—模型接口；实时系统的收益必须和关键窗口漏检、硬件迁移成本一起报告。
- **机器人／具身智能：** 统一 world action model、value-as-memory 与测试时环境 latent 分别把预测、进度和环境变化接入动作闭环；在线适配的核心风险从训练误差转向错误状态、试探动作和接触安全。
- **SLAM／3D／长期自治：** Velox 将空间记忆作为世界模型的计算接口，补充长期地图“按任务分配资源”的判断；空间压缩仍需保留更新时间、来源和失效证据。
- **GitHub Agent／Skills／基础设施／生产力：** 求职自动化、官方插件、IDE 插件规范、多 Agent harness、长期记忆、Agent fleet 与本地媒体工作台同榜，社区偏好从模型 wrapper 转向可安装、可交接、可交付的运行面；权限、凭据、许可证和数据驻留是采用前置条件。

依据：[本期 arXiv](reports/2026-10-19/arxiv.md)／[本期 GitHub](reports/2026-10-19/github-trending.md)。

## 2026-10-18 新增判断

- **自动驾驶：** Bench2Drive 指标对静止的偏置与控制器覆盖表明，闭环排行榜也需要审计评测协议；ExecutionBridge 进一步指出规划参考与执行轨迹不能直接互换。[本期论文](reports/2026-10-18/arxiv.md)
- **机器人／具身智能：** 个性化需把偏好满足与任务完成分开量化；测试时世界模型验证能提高操作表现，但带来明确的决策延迟，不能等同安全保证。
- **SLAM／3D／长期自治：** 目标局部注入与人提供的拓扑先验分别为地图适配和冷启动提供新接口；依赖分割质量、初始对齐及现场验证。
- **GitHub Agent／Skills／基础设施／生产力：** 领域 Skills、软件 CLI 与跨 Agent Markdown 记忆形成互补层；安装目录与共享记忆的权限治理仍是实际落地条件。[本期项目](reports/2026-10-18/github-trending.md)

## 2026-10-17 新增判断

- **自动驾驶／移动规划**：FutureLift 将多模态未来候选及其交互关系显式写成双向图，UAV 导航把语义风险转成带缓存的规划约束；预测精度与语言/类别规则应分别接受闭环风险、时延和失配审计。
- **机器人／具身智能**：VaM、Mem4Act、T2-z 与 CoDA 分别把任务进度、历史证据、环境变化和失败诊断做成可训练的状态接口。系统从离线策略转向持续适配时，误记、误归因和不安全探索是共同的停止条件，而非可忽略的工程细节。
- **SLAM／3D／长期自治**：本期无独立 SLAM 主线；T2-z 的一次交互环境识别与 UAV 的跨遮挡对象持久化补充既有结论：长期状态应暴露其来源、更新时间和不确定性，不能只提供一个压缩 latent。
- **GitHub Agent／Skills／基础设施／生产力**：官方插件目录、垂直科研 Skills 与开发方法框架显示能力资产化从单一 Skill 扩展至发现、版本和治理；caveman、context-mode、xerj 则把成本控制细分为表达、工具输出和数据检索，压缩的遗漏风险及数据 ACL 必须纳入同一运行时合同。

依据：[本期 arXiv](reports/2026-10-17/arxiv.md)／[本期 GitHub](reports/2026-10-17/github-trending.md)。

## 2026-10-16 新增判断

- **自动驾驶／移动规划**：SafeDriveVLA 把“是否服从自然语言导航”独立于动作生成，VITAL 则将视觉运动与厘米级轨迹残差分层；两者共同要求把指令冲突、视觉先验误差与最终执行安全拆开测量，而不是只报告单一驾驶分数。
- **机器人／具身智能**：HiRe-MoMa、KinoGen 与 AdaRSI 分别以残差微调、运动学约束的生成参考和失败归因，收紧真机/具身策略更新接口；TacClaw-Infinity 的规模化触觉数据表明，数据质量、材料迁移和接触风险应与数据量一起审计。
- **SLAM／3D／长期自治**：Tiered-Resolution Mapping 令规划走廊反向决定地图分辨率，补充既有“地图必须可回查”的判断：长期地图还要按任务相关性分配存储和计算，但必须检验走廊外突发风险与规划重算滞后。
- **GitHub Agent／Skills／基础设施／生产力**：rea、CLI-Anything、context-mode 与 iFixAi 同时升温，形成从动作接口、上下文状态到独立核验的 Agent 运行时链；VoiceStudio、xtool 与 Ghidra 说明社区仍偏好可在本地执行、可检查的底层能力，采用前的权限、许可证和审计覆盖比热度更关键。

依据：[本期 arXiv](reports/2026-10-16/arxiv.md)／[本期 GitHub](reports/2026-10-16/github-trending.md)。

## 2026-10-14 新增判断

- **自动驾驶／移动规划**：雪天 LiDAR 与热成像车辙研究都表明，天气标签不是可直接泛化的风险变量；应把点云密度、表面反射、历史通行、GNSS 对齐和轨迹时效拆开记录。SAS 则以短窗运动证据规避车底地图积分漂移，补强“退化时应保留可验证的局部接口”。
- **机器人／具身智能**：D2R、SmolWAM、EASG 与 latent-space kinodynamic planning 分别将持续适配、端侧预算、动作语义和长程搜索拆成独立接口。新的共同约束是：压缩或想象的收益必须配套世界模型误差、时延和真实接触失败的审计。
- **SLAM／3D／长期自治**：本期没有独立 SLAM 主线；地图退化与世界模型规划共同强化既有判断：状态估计／预测不应只给最终轨迹或成功率，还需公开中间证据何时失效、如何触发降级或改搜。
- **GitHub Agent／Skills／基础设施／生产力**：音频工作站、低成本实体手机控制、OpenUSD BRep、趋势雷达与隔离扫描把 Agent 栈连成“发现—创建—执行—审计”；本地运行的便利性必须同时评估设备授权、工程格式、构建隔离、数据留存与许可证。

依据：[本期 arXiv](reports/2026-10-14/arxiv.md)／[本期 GitHub](reports/2026-10-14/github-trending.md)。

## 2026-10-13 新增判断

- **自动驾驶／移动规划**：SimVTA 用与候选轨迹匹配的模拟未来补齐 RL 探索的视觉监督，LiDAR／雷达工作则以健康状态偏离触发定位权切换；世界模型和定位都应把“何时相信预测／传感器”变成可审计运行时接口，并报告误切换和长尾风险。
- **机器人／具身智能**：Splat2Act、NSL 与 Chronos 分别把场景个性化、参数适配和异步时序限制在较窄接口中；BT-Agent 再把高层推理与本地即时拦截分开。规模化部署的重点正在从统一主干转向可验证的采集、时间、技能与回退合同。
- **SLAM／3D／长期自治**：HorizonNav 将生成视频重新施加 SLAM、深度和三角化几何约束，并公开不可行轨迹；补强已有判断：生成空间表征必须同时给出重建误差、碰撞违反和规划可行性，而不能只报告视觉连贯性。
- **GitHub Agent／Skills／基础设施／生产力**：形式化数学、Word／CAD clean-room 重实现、文件检索与本地 ontology 工作台共同推动“可验证、可编辑、可治理”的工件层；手机操控与 MCP CAD 则把 Agent 推向真实设备和实体设计，权限隔离、动作确认及工程验算成为默认门槛。

依据：[本期 arXiv](reports/2026-10-13/arxiv.md)／[本期 GitHub](reports/2026-10-13/github-trending.md)。

## 2026-10-12 新增判断

- **自动驾驶／移动规划**：MAP2 用稀疏 GP 残差补足几何 MPC 在极限车辆动力学上的失配，MiniWAM 则以控制相关紧凑未来表征压缩世界动作模型预算；两者都把学习收敛到可度量接口，仍须在开放环境按延迟、OOD 与风险分项检验。
- **机器人／具身智能**：Dex-One2Many、DreamTrue 与 SGS 分别重组演示关系、反事实失败和训练采样，显示规模化不再只是累加数据，而是明确决定哪些状态、失败和难度进入学习闭环。
- **SLAM／3D／长期自治**：SpatialHarness 把在线同步场景和补充视角作为执行期空间证据；它补强既有长期空间记忆判断：空间模型应说明同步误差、观测来源与何时不可再信任，而不仅给静态重建分数。
- **GitHub Agent／Skills／基础设施／生产力**：Rust clean-room 的表格与演示软件扩展了可编辑办公工件层，Anatomy、DigUp、Leviathan、Talorys 则覆盖视觉 Skill、本地检索、记忆与控制面；可移植格式、索引数据边界、凭据和删除链路成为采用前置条件。

依据：[本期 arXiv](reports/2026-10-12/arxiv.md)／[本期 GitHub](reports/2026-10-12/github-trending.md)。

## 2026-10-11 新增判断

- **自动驾驶／移动规划**：SCOPE 将扩散轨迹的不确定性蒸馏为逐时刻协方差管，FAITH 则明确无可行动作时的最小伤害退化；安全接口应同时报告校准误差、感知时延与 OOD 风险，而不能以平均闭环回报代替。
- **机器人／具身智能**：VersaCamVLA、GNR 与 VioLA 分别把可变相机、人类动作和机器人全身控制转成可迁移中间表示；扩展规模越来越取决于这些表示能否承受标定、接触和本体偏移。
- **SLAM／3D／长期自治**：本期无新的独立 SLAM 主线；SCOPE 的不确定性 tube 与 RoboRSI 的技能责任链补充已有判断：长期自治除维护空间证据外，还须维护每次预测和每次能力变更的可回查边界。
- **GitHub Agent／Skills／基础设施／生产力**：形式化数学、可编辑办公软件、媒体 Skill、实体手机操作及本地数据／文件索引同时增长；社区偏好已覆盖“可验证、可交付、可连接真实环境”，也把版权、设备授权和本地数据治理变成前置条件。

依据：[本期 arXiv](reports/2026-10-11/arxiv.md)／[本期 GitHub](reports/2026-10-11/github-trending.md)。

## 2026-10-10 新增判断

- **自动驾驶／移动规划**：GLIO2 将原始 LiDAR 对应、IMU 与 GNSS 保留在同一可重线性化滑窗中，提示退化场景的重点不是更早压缩成位姿，而是让全局约束持续参与前端证据重估。
- **机器人／具身智能**：DreamTrue、LeWAM、SGS 与 SpatialHarness 分别调节反事实失败数据、规划变量、训练采样与测试时可见性；扩展路径正从单一大模型变成“数据—状态—观测—控制”四个可定位接口。
- **SLAM／3D／长期自治**：长期定位需保留可重算的中间测量，安全控制也要保留场景条件；CSF 的规则—参考轨迹—CBF 链条说明可解释约束应一直落到执行层。
- **GitHub Agent／Skills／基础设施／生产力**：Skills 已延伸至图表等可验收成品；跨会话记忆、插件与分析工具组成运行面，同时把数据保留、权限与授权审计推到采用前置条件。

依据：[本期 arXiv](reports/2026-10-10/arxiv.md)／[本期 GitHub](reports/2026-10-10/github-trending.md)。

## 2026-10-09 新增判断

- **自动驾驶／移动规划**：CMP-IRRT* 将高度可通行性从二元占用图中拆出，说明规划地图应表达“可跨越的条件”及感知不确定性；这可补充驾驶场景中路缘、坡道和弱结构区域的语义—物理接口，但四足结果不能直接外推至车辆。
- **机器人／具身智能**：Rephrase Before You Act、RoboJEPA 与 LLA-MPPI 分别将语言表述、world-model 代理误差和在线动力学假设变成可度量的接口。扩展与适应应同时报告输入扰动、代理—真机相关性和模型库覆盖，而非只给总成功率。
- **SLAM／3D／长期自治**：Tetris3D 以对象间物理关系约束单图重建，进一步强化已有判断：可复用三维资产必须兼顾视觉外观、接触可行性和任务相关的几何约束。
- **GitHub Agent／Skills／基础设施／生产力**：日榜将工程 Skills、图表成品、跨会话记忆、官方知识插件和传统调试器同时推高；社区偏好正把 Agent 生产力连接到可交付工件、状态连续性和可观察性。插件权限、记忆数据驻留与实际许可仍是采用前置条件。

依据：[本期 arXiv](reports/2026-10-09/arxiv.md)／[本期 GitHub](reports/2026-10-09/github-trending.md)。

## 2026-10-08 新增判断

- **自动驾驶**：RobotWorld 将驾驶纳入同一套带交互预算和可执行验收的物理 Agent 测试，补充“道路轨迹正确”之外的状态维护、恢复和终止核验层；它是仿真能力诊断，不能外推为道路安全认证。
- **机器人／具身智能**：RoboPrompt、EmbodiedRSI 和 Long-WAM 将人工稀疏纠正、信息价值试验、因果长历史及流式执行拆开设计。持续适应的关键不只是收集数据或加大窗口，还包括选择何时试、何时重算、何时相信历史。
- **SLAM／3D／长期自治**：Ledger 以重复观察而非一次检测提交对象移动，将位置、历史和语义细节保留为可回查证据；长期地图应同时衡量对象状态更新、跨场景损失和下游任务精度。
- **GitHub Agent／Skills／基础设施／生产力**：近期新仓库同时覆盖 HTML 成品 Skill、应用复刻 Skills、静态本地检索、异构端侧内存、形式化资产和可编辑办公软件；社区偏好从“能调用模型”继续转向可检查、可交付、可本地运行的完整链路。此次 GitHub 日榜不可达，上述热度只按创建至查询的 API 快照解释。

依据：[本期 arXiv](reports/2026-10-08/arxiv.md)／[本期 GitHub](reports/2026-10-08/github-trending.md)。

## 2026-09-26 新增判断

- **自动驾驶**：FSM-H 提醒安全基线本身也需要多动作能力；只用制动参照可能低估场景可避免性。应将参照模型覆盖、被测策略收益和硬安全保证分开，而不把更强参照等同于实车更安全。
- **机器人／具身智能**：RAPID 与广义 TAMP 将程序复用推进到任务规格、交互验证和冻结后泛化评估；需同时报告一次性合成成本与每实例执行成本。Rolling-WAM 则进一步说明跨周期复用中间计算必须验证突发扰动下的有效性。
- **SLAM／3D／长期自治**：UCON 用历史点云维持动态身份并传递协方差，M3GD 以目标视角几何查询约束生成；补充已有空间接口判断：历史和生成资产的可用性依赖身份连续、观测来源及不确定性校准，生成收益不能替代定位收益。
- **GitHub Agent／Skills／基础设施／生产力**：官方插件目录的不可变名称和迁移表将能力资产化推进到升级兼容性；Kubernetes 教程的 API 与正文许可差异说明，仓库级元数据不能替代内容级许可与时效核验。

依据：[本期 arXiv](reports/2026-09-26/arxiv.md)／[本期 GitHub](reports/2026-09-26/github-trending.md)。

## 2026-09-25 新增判断

- **自动驾驶**：LADA 把语言监督压缩到潜动作翻译层，矿车灰箱 MPC 将学习限定于侧滑补偿；结构化中间接口开始同时降低标注和建模成本，但闭环仿真与实车边界需分别报告。
- **机器人／具身智能**：LiMA 与 ARMS 将异步计算从时延优化推进到意图更新、记忆和双臂因果历史一致性；PointCast 则提醒跨物体统一架构仍可能需要分域权重，应拆开评价表示复用与模型泛化。
- **SLAM／3D／长期自治**：DAVIO 将前馈深度融入具有尺度、重力和初始化条件检查的 VIO；长期自治的记忆不只记录环境，也开始记录机器人自身动作主体与时间，地图证据和执行历史共同服务后续判断。
- **GitHub Agent／Skills／基础设施／生产力**：Lap 的原文件开放与本地组织数据库形成新的迁移性边界，修正“本地优先即无锁定”的简化判断；工具选择应连同标签、记忆和运行状态一起检查可导出性。

依据：[本期 arXiv](reports/2026-09-25/arxiv.md)／[本期 GitHub](reports/2026-09-25/github-trending.md)。

## 2026-09-24 新增判断

- **自动驾驶**：Run-then-Walk 将昨日的奖励安全冲突推进为可消融的阶段调度；MatchFusion 以几何筛选后语义细化约束融合成本。训练顺序和对应关系成为显式接口，但效率与感知增益仍须经闭环安全分项检验。
- **机器人／具身智能**：JAMB 联合修正动作与三维点轨迹；VLAQuantBench 则给出量化范围扩大反而恢复成功率的反例，说明部署收益受数值配方交互控制。SafeLoop 将预警推进到物理回退，但“关节回退”不等于“世界状态回滚”。
- **SLAM／3D／长期自治**：GINIO 要求学习观测的均值与协方差同时满足坐标等变性；ϕ-RIE 让资产提取和背景补全共享物体身份。可复用地图／场景的接口一致性开始覆盖不确定性与编辑后的物理状态，不能只检验视觉外观。
- **GitHub Agent／Skills／基础设施／生产力**：agent-native 的共享应用动作层与 Strands 的可控执行循环明确分层；Impeccable 将产品事实、设计系统和确定性检测分开，补充此前 Skills 资产化趋势：共享能力还需要可执行检查与稳定状态契约。

依据：[本期 arXiv](reports/2026-09-24/arxiv.md)／[本期 GitHub](reports/2026-09-24/github-trending.md)。

## 2026-09-23 新增判断

- **自动驾驶**：DreamStream 与 NavSafe-∞ 将评测有效性拆为两层：仿真必须保留策略依赖的观测，开环改善还必须经风险分类的闭环测试确认。FDπ 倍率不能当安全成功率，后训练的奖励提升也可能伴随安全余量损失。
- **机器人／具身智能**：ε4P 与 RouteRLT 分别沿噪声阶段分配数据来源、沿操作阶段分配专家控制权。高精度能力开始通过显式分工获得；本地 coding agent 的分钟级耗时进一步说明程序复用与实时控制必须分别评估。
- **SLAM／3D／长期自治**：Dr-LiSA 用可学习观测模型跨越雷达与激光地图，ArborSplat 为薄小语义结构分配地图容量；长期地图可复用性还取决于传感器观测一致性与任务重要结构是否被保留。
- **GitHub Agent／Skills／基础设施／生产力**：AX 与 Substrate 同榜，将既有环境供给趋势推进为声明式任务编排和有状态沙箱复用两个层次；Univer 与 video-use 则把办公、视频成果变成可继续编辑与检查的工作流。早期接口和商业功能范围仍需单独核实。

依据：[本期 arXiv](reports/2026-09-23/arxiv.md)／[本期 GitHub](reports/2026-09-23/github-trending.md)。

## 2026-09-20 新增判断

- **自动驾驶**：HC-MTS 将多帧历史一致性加入遮挡对手搜索，补充此前以动作约束和验证链为主的判断：最坏情况必须先满足历史证据，有限预算未找到反例也不能视为安全证明。
- **机器人／具身智能**：HIL-UMI 与 TraceFlow 分别提供不执行机器人动作的策略感知采集、冻结权重的正负经验引导。TraceFlow 的总指标不变和部分任务退化修正了“经验增加必然改善策略”的潜在判断；应按任务报告适应收益与负迁移。
- **SLAM／3D／长期自治**：HOPHY 的可局部更新地图层次、农业 SLAM 的概率属性和 CoRef-GS 的视角条件指代，显示地图除了可复用，还需保留任务代价、状态不确定性和语义使用视角。
- **GitHub Agent／Skills／基础设施／生产力**：Cua 与 Coder 将关注点推进到环境供给和身份治理；Skills 共享依赖的安装缺口说明能力资产化之后还需处理可移植性。Docling、Hister 与 Needle 分别覆盖可控数据入口、个人检索和端侧结构化输出。

依据：[本期 arXiv](reports/2026-09-20/arxiv.md)／[本期 GitHub](reports/2026-09-20/github-trending.md)。

## 2026-09-18 新增判断

- **自动驾驶**：OPTED、MILER 与 VAST 分别把闭环后训练、语义 sim-to-real 和车路云验证做成显式接口；驾驶系统的增益越来越依赖 teacher、表示和验证链的可审计性，而不只是更大预训练数据。
- **机器人／具身智能**：SafeHarness、StageGuard 和 Workspace Models 把安全优先级、阶段切换和长期记忆从提示或脚本中抽成可训练运行时状态；GeoAAC、SkipVLA 与 MoWAM 则按可靠性和任务阶段重新分配 VLA 计算。
- **SLAM／长期自治**：EliGSiR 把持续建图的优化预算分配给视角、分辨率和几何增长，说明长期地图的关键约束正从最终精度扩展到在线证据如何被保留和复用。
- **GitHub Agent／Skills／基础设施／生产力**：安全审计、混合代码审查、规格驱动、浏览器执行和自托管 Agent 控制面同时上榜；社区正在把 Agent 能力资产化，并把授权、验证、回滚和供应链审计推到首要位置。

## 2026-09-17 新增判断

- **自动驾驶**：FIVE-VLA 与 VLA-ULAP 将驾驶 VLA 的核心瓶颈从参数规模转为时间记忆、云边协同和动作刷新时延；后续应以突发风险接管和端侧资源曲线验证实时性。
- **机器人／具身智能**：PointZero、Track-Articulate-Act 与接触音频生成都在寻找不依赖完整机器人动作标注的中间表示；KINO 和 PASSAGE 则把人形系统的规划—控制边界显式化。
- **SLAM／长期自治**：本期没有新增独立 SLAM 论文，但 AdaGeoVLN 的流式几何记忆和 PointZero 的 3D 动力学先验共同说明，长期自治需要同时维护空间证据与可预测的交互后果。
- **GitHub Agent／Skills／基础设施／生产力**：浏览器 Agent runtime、使用历史抽取、Skills 资源索引和单服务器本地部署一起升温；元数据不足、权限边界和供应链审计成为快速增长仓库的首要门槛。

## 2026-09-16 新增判断

- **自动驾驶**：安全研究进一步分成事前动作过滤与复合感知失效评测；前者要求世界模型能服务执行，后者要求 benchmark 暴露多因素级联，而不是只报告单一扰动鲁棒性。
- **机器人／具身智能**：MessyMem、Touch2Trace、WLA3 与 X-WBC 分别把脏交互记忆、触觉过程、动作条件未来和跨本体动作接口纳入系统设计，VLA 的扩展瓶颈正在从单一策略转向记忆、身体与控制接口的协同。
- **SLAM／长期自治**：P-POSEMEM 将语义地图从追加式记录推进到可重写位姿记忆；长期自治需要同时保留当前空间事实、历史证据和更新不确定性。
- **GitHub Agent／Skills／基础设施／生产力**：本期热点覆盖存储感知推理、规则加 LLM 审查、Skills、Agent source control、研究工作台和本地多媒体成品；社区继续偏好可验证、可回滚、可本地运行的完整 Agent 栈。

## 2026-09-14 新增判断

- **自动驾驶**：舒适约束动作空间、可查询风险场和神经 CBF 分别把安全前移到动作选择、候选轨迹评价与可行安全集学习；下一步应验证这些显式接口能否在真实延迟、感知不确定性和分布外交互下保持收益。
- **机器人／具身智能**：VLA 的扩展轴进一步分成共享轨迹目标、视觉到动作的空间接口、触觉稀疏表示和按模态拆分的世界模型；数据、未来预测和控制不再必须共用一个未解释的 latent。
- **SLAM／长期自治**：本期没有新增独立 SLAM 主线，但 IMPLY 将 rollout 一致性锚定到校准证据和可反演物理，BenchForge 将 benchmark artifact 的依赖、验证和回滚显式化，长期自治的证据链正在从地图扩展到预测与评测。
- **GitHub Agent／Skills／基础设施／生产力**：本期榜单同时出现磁盘流式端侧推理、确定性规则加 LLM 审查、验证型 Skill registry、本地语音成品、非视觉空间感知和离线知识服务器；社区偏好继续从模型 wrapper 转向资源可控、权限可审计、可交付的完整运行时。

## 2026-09-13 新增判断

- **自动驾驶／机器人／SLAM**：arXiv 官方采集链路不可用，本期不新增研究判断；待恢复后补核 2026-09-10—12 批次。
- **GitHub Agent／Skills／基础设施／生产力**：成熟模型底座、Agent harness、长期记忆、业务蓝图和边缘/三维工具并列升温，社区偏好从模型调用转向可运行、可本地化、可交付的系统。

## 2026-08-30 新增判断

- **自动驾驶**：公开索引线索显示语义/空间接口正被要求直接服务轨迹与导航；下一步判断必须回到闭环指标和输入可得性。
- **机器人／具身智能**：工业裂纹修复、机床看护与农业采摘包装共同强化“感知—执行—复检/交付”的工艺闭环，而非单任务成功率。
- **SLAM／长期自治**：本期无可确认的新 SLAM 批次；定位与长期自治应继续把硬件分辨率、IMU 融合和退化场景纳入状态估计审计。
- **GitHub Agent／Skills／基础设施／生产力**：API 样本延续可执行 harness、多模态检索、生成媒体工作台和高权限 MCP 并行升温；权限、来源和沙箱成为采用前置条件。

## 2026-08-25 新增判断

- **自动驾驶**：最新可核验批次未形成新的道路驾驶主线，但太空资源机器人把长期自治的任务边界扩展到通信延迟、能源和多机作业全生命周期。
- **机器人／具身智能**：ViTacPhys 将物性估计直接接入抓取，技能程序和时间记忆则把 VLA 中间状态变得可组合、可回溯。
- **SLAM／长期自治**：事件-RGB 低照度导航与太空原位探测提示，长期地图必须同时记录传感器退化、任务阶段和资源约束。
- **GitHub Agent／Skills／基础设施／生产力**：本期社区偏好继续从模型能力转向 Skills、状态路由、桌面执行、工作流审计和私网连接；3D UI 资产显示可交付空间产品也在增长。

## 2026-08-24 新增判断

- **自动驾驶**：驾驶世界模型继续从视觉逼真度转向决策效用与场景条件评估，风险测试开始按信息量分配仿真预算。
- **机器人／具身智能**：flow 策略、点级关键点、接触拓扑和可变形地形把动作生成约束显式化；VLM 开始调度探索而非只提供描述。
- **SLAM／长期自治**：本期未新增独立 SLAM 论文；长期自治仍应追踪地图记忆与决策效用之间的接口。
- **GitHub Agent／Skills／基础设施／生产力**：近期 API 样本显示 Skills 已覆盖设计和媒体，Agent 基础设施则向路由、桌面控制、终端聚合与网络连接层扩展。


## 2026-08-22 新增判断

- **自动驾驶**：DART-S 将可达性审计前移到主动悬架起跳准备，多 Agent 编排则把常识推理引入驾驶决策；极限动作的物理预算与高层 Agent 协议需要共同验证。
- **机器人／具身智能**：DreamHand、DECOWAM 与 CoToGrasp 分别从人类视频、全身解耦和接触拓扑扩展操作接口，数据、预测和接触结构正在形成分层闭环。
- **SLAM／长期自治**：本期无新增 SLAM 主线；Evidence-Gated 规划提示长期自治应把证据门和前置条件纳入地图消费接口。
- **GitHub Agent／Skills／基础设施／生产力**：Skills、协作聊天、状态路由、computer-use 与 FPGA 推理共同升温，社区偏好可执行、可审计且可部署的完整 Agent 栈。

本页是跨期观察，不替代每日原始报告。自动更新会在出现新的、可重复验证的研究路线或社区偏好时补充本页。

## 2026-08-19 新增判断

- **自动驾驶**：逆强化学习与世界模型校准把“偏好”和“概率可信度”纳入驾驶闭环，未来应同时审计轨迹选择与风险采样。
- **机器人／具身智能**：BATON、τ₀-VLA 与 HAF 共同把长时执行拆成子任务过渡、测试时搜索和低维在线适配；软体机器人则说明接触几何仍需显式规划。
- **SLAM／长期自治**：本期无新的 SLAM 主线，但 CaliBench 的物理校准思路可迁移到长期地图与预测的不确定性评测。
- **GitHub Agent／Skills／基础设施／生产力**：OpenViking、ai-memory、Skills 集合与本地 harness 同时上榜，社区偏好可安装、可交接、可本地运行的上下文基础设施。

本页是跨期观察，不替代每日原始报告。自动更新会在出现新的、可重复验证的研究路线或社区偏好时补充本页。

## 2026-08-17 新增判断

- **自动驾驶**：BrainWAM 与 Temporal GRPO 分别把语义／动力学协调和阶段级 credit 写入动作接口，驾驶与 VLA 后训练都在从共享 token 转向可诊断的结构化闭环。
- **机器人／具身智能**：稀疏事件世界模型、三维力估计和人形 VLN 基准把长时任务、接触物理与本体差异纳入统一评测，数据监督正从像素扩展到事件与受力。
- **SLAM／长期自治**：ASPIRE-VINS 的运动自适应连续时间表示与 SAP-Nav 的主动视角核验共同表明，长期自治需要同时管理时间分辨率与观测选择，而不只是累积静态地图。
- **GitHub Agent／Skills／基础设施／生产力**：榜单热点从单模型扩展到端侧模型、模型路由、Agent 控制面和媒体成品；社区偏好可本地部署、可调度、可交付的完整工作流。

## 2026-08-16 新增判断

- **自动驾驶**：动作相关视觉瓶颈与跨任务纹理红队显示，驾驶 VLA 的效率和安全需要共同约束感知 token，而不是只扩大视觉上下文。
- **机器人／具身智能**：HumanScore、社会情境解耦和相对速度共享控制把“是否做成”扩展为接触稳定、社会适宜与动态安全的连续监控。
- **SLAM／长期自治**：本期无新 SLAM 主线；浏览器原生 4D 试验场提示可复现实验基础设施将成为长期自治评测的重要补充。
- **GitHub Agent／Skills／基础设施／生产力**：官方 harness、Spec、CLI 和低资源训练工具共同升温，社区偏好可执行、可审计、低成本的 Agent 工作流。


## 2026-08-15 新增判断

- **自动驾驶**：失败自进化与轨迹引导检索把稀有事故和运动语义分别变成可训练信号，驾驶 VLA 的数据闭环正从“再收集更多样本”转向“解释失败并按物理行为索引”。
- **机器人／具身智能**：世界模型开始承担动作前监控和几何一致性职责；任务进度 probe、接触前 abort 与 SE(3) 条件预测共同形成可观测、可中止的部署接口。
- **SLAM／长期自治**：本期无新的 SLAM 主线，但多无人机 HOCBF-QP 显示不确定性边界正在从感知估计延伸到群体执行安全，值得与长期地图风险联动跟踪。
- **GitHub Agent／Skills／基础设施／生产力**：榜单同时奖励设计／3D 成品和规格、RAG、图上下文等底层约束，社区偏好从模型能力转向可交付、可审计、可本地运行的完整工作流。

## 2026-08-12 新增判断

- **自动驾驶**：推理正被拆成场景规划关键因子、轨迹奖励搜索和路侧／车端双时域 latent；评价重点从“能否解释”转向能否降低碰撞、通信和端侧成本。
- **机器人／具身智能**：扩展瓶颈从参数量转向可复用接口与监督。统一策略 adapter 把 N×M 集成降为 O(N+M)，时间距离把廉价时间戳转成跨任务 value supervision。
- **SLAM／长期自治**：定位和规划开始显式建模分布偏移与物理结构；Wasserstein 协方差鲁棒化和能量—动量 latent 都把安全约束放进状态更新本身。
- **GitHub Agent／Skills／生产力**：开源栈进一步分成自改进 harness、并行 ADE、工作管理控制面、Skills 分发和图原生上下文；垂直视频系统显示领域工艺资产正成为竞争点。

## 2026-08-11 新增判断

- 驾驶 VLA 与腿式控制都开始显式学习“何时计算、何时切换”：规划 token 可按层早退，步态相位可按故障自适应，推理深度与控制时序正在成为闭环策略的一部分。
- 长期自治的空间记忆从对象标签扩展到跨楼层、跨会话的持久 3D 语义图；与此同时，表示交接和接触一致重定向把多模块系统的接口误差暴露为主要瓶颈。
- 触觉研究从连续力估计走向瞬态接触事件检测，可能成为机器人安全控制的高频旁路，但传感器耐久和材料泛化仍需真实部署证据。
- GitHub 社区继续奖励可运行的 Agent 基础设施：Skills、harness、代码图 RAG 与多 Agent 工作流并列升温，浏览器和媒体采集则把 Agent 推向真实数据边界。

## 2026-08-10 新增判断

- 世界动作模型的部署优化从固定裁剪推进到决策质量驱动的动态算力：未来预测可以只作为训练监督，中间 DiT 特征直接解码轨迹，并由质量评分选择早退深度；下一步关键是评分校准与长尾场景不过早退出。
- 跨本体 WAM 的主要障碍被进一步定位为“外观迁移不等于动力学迁移”：现有模型更依赖视觉相似性，数值动作难以驱动未见本体，像素空间锚定虽能改善零样本却未解决少样本灾难遗忘。
- Agent 执行层开始同时扩展真实手机等设备边界和跨桌面／CLI 的长时任务能力，持久可验证状态、独立审计、失败恢复与任务隔离正在成为 harness 的基础合同；具身侧的物理提示注入又表明，环境文字必须进入不可信输入与动作核验模型。

## 2026-08-03 新增判断

- 长期自治开始把电池、传感器、计算和内存老化纳入系统状态，用剩余硬件能力调节推理复杂度、规划时域与任务承诺；“自我健康模型”正从运维信息进入闭环决策。
- 世界模型的可靠性边界从平均预测误差扩展到潜空间尾部与全生命周期攻击面：异常潜状态、受污染的想象链和过度信任都可能制造规划风险或“预测性安全幻觉”。
- Agent 内存从单会话持久化走向团队级资产治理，对话记忆、Skill、Wiki 和代码图需要共享、装配、权限与来源管理；本地推理则继续沿低显存分层加载和原生跨 GPU 运行时两路发展。

## 2026-08-02 新增判断

- 具身数据引擎开始以空间标定和时间同步统一第一／第三视角、全身与手部运动、对象 6-DoF、音频和触觉；数据规模之外，跨模态闭环完整性成为新的基础设施指标。
- 世界模型的中间接口进一步显式化：离散“物理语言”把状态演化与视频渲染拆开，3D 动作位置编码则把末端几何注入第一视角生成，目标都指向可控、可审计的未来预测。
- 机器人地图同时向动态适应与轻量语义演进：锚点条件形变处理异质城市运动，对象级开放词汇索引则用一个数量级内存下降换取长期可查询性。
- GitHub Agent 栈继续拆分为协作工作台、确定性图编排和 Skill 录制层；超大 MoE 发布也迅速带动 NVMe 流式权重等存储感知推理工具。

## 2026-08-01 新增判断

- 具身策略的推理制度开始显式匹配物理阶段：接触前保留扩散多模态，接触后切换高频反应；“何时花计算”正成为与模型结构同等重要的设计变量。
- 触觉从辅助观测升级为世界模型监督接口，传感器侧的毫秒级三轴力感知与模型侧的力学未来预测正在合流，同时强调未来信息不能泄漏给部署动作分支。
- 多机器人协同从共享当前状态推进到通信受限的共同未来表征，去中心化 JEPA 已显示对未见群体规模和候选计划价值估计的迁移能力。
- GitHub Agent 工具链继续分层为桌面工作台、低资源 harness、研究 Skill 与官方嵌入 SDK；社区同时奖励可运行基础课程，反映“使用工具”和“形成能力”两端都存在强需求。

## 2026-07-31 新增判断

- 具身模型评测开始主动剥离底层控制误差，暴露“身体在哪里、是否到达、是否碰撞”的持续自我状态追踪才是长时行动瓶颈。
- 真机学习正在同时提高推理与数据效率：轻量 `V+L→A` 绕开逐周期 LLM，对称轨迹增强和自主练习则让每次物理交互产生更多可复用能力。
- Agent 工具链覆盖面继续扩展到真实浏览器验证、可安装研究流程和开放桌面执行环境，社区关注点从代码生成推进到完整工作的执行与核验。

## 2026-07-30 新增判断

- 驾驶自博弈开始从特权向量状态转向各智能体的第一视角图像，训练与部署观测一致性正成为与模拟吞吐同等重要的扩展维度。
- 具身学习同时重构数据、本体与时序：高保真 UMI 尝试取消真机后训练锚点，生成模型围绕目标运动协同设计机器人本体，快慢传感通道则让大策略适应真实控制延迟。
- GitHub 的 Agent 工程分化为轻量 harness 和混合审查控制面；社区一面追求本地低资源运行，一面用确定性规则约束 LLM 的生产决策。

## 2026-07-29 新增判断

- 自动驾驶优化目标开始从总效率扩展到分布公平：城市级车队协调需要显式审计不同行程长度与地区承担的延误，并在有限重规划预算内纠偏。
- 具身系统的“结构化接口”继续扩展：运动学中间表示连接人类视频与机器人策略，未来视觉监督连接触觉与 VLA，低成本机械臂农场则把真机评测转成可并行数据基础设施。
- 空间生产力工具在 GitHub 同步升温，3D 建筑编辑器与跨浏览器、桌面、移动端、Jupyter 的 GIS 工具表明空间数据正在走向 Web 化与协作化。

## 2026-07-28 新增判断

- 世界模型开始把机器人控制器、URDF 几何和触觉反馈纳入统一的动作条件接口，跨 embodiment 的可渲染中间层成为新方向。
- 4D 感知与柔顺控制都在显式编码结构先验：前者用 SE(3) 运动基底，后者用可旋转阻抗轴，物理结构重新成为泛化与复用支点。
- GitHub 社区对端侧 AI、Agent 记忆／环境、可运行教程和训练并行库的关注同步上升，表明热点已从模型展示扩展到可部署系统。

## 自动驾驶

## 2026-10-15 增量趋势

- 自动驾驶：安全链条正从“训练一个更稳的模型”转向独立感知、规则核验与恢复规划的运行时合同；雷达占据模型则显示，Doppler、天气退化与代理指标需要一起进入闭环风险审计。
- 机器人／具身智能：混合质量 rollout、任务无关 play 与触觉／力动作 latent 将失败和接触后果重新变为可学习证据；后续评价应同时给出碰撞严重度、恢复成本和力安全边界。
- SLAM／3D／长期自治：本期没有足以改变既有地图与长期自治判断的新材料，持续关注退化传感下的占据不确定性是否真正进入规划。
- GitHub Agent／Skills／基础设施／生产力：Skills 与本地原生工件继续结合，个人 Agent 的关键底座分化为端侧资料发现、自有账户状态和可编辑的设计／办公表面；权限、格式保真、删除语义与密钥治理比 star 数更值得先验收。

### 感知与场景表征

近期路线从单任务检测转向统一空间表征与不确定性建模。BEV 仍是多摄像头融合主轴，但开始引入生成式候选分布、几何约束和语义协同；深度、占用和道路结构也更多作为规划可直接消费的中间表示，而非孤立 benchmark 输出。

### 规划、世界模型与 VLA

驾驶模型正把视觉—语言推理与轨迹预测绑得更紧：用轨迹一致性奖励约束 reasoning、用世界模型预测 ego dynamics、用 VLA 将场景理解连到控制。分层世界模型开始把长时粗场景结构与短时视觉细节拆开，并用 diffusion forcing 预训练表征、teacher forcing 稳定 rollout。快速／慢速双路径开始按场景复杂度分配推理预算，结构化 reasoning-action 一致性则由规则验证并反馈给强化学习。相比早期“描述场景再规划”，新工作更强调中间推理能否被几何轨迹、形式约束或闭环结果检验。

自博弈训练也开始处理观测接口本身：不再先用无遮挡精确状态训练教师再蒸馏给相机学生，而是直接为每个交通参与者渲染自车视角、在部分观测下扩展到数百亿步。后续判断重点是这种模拟视角一致性能否转化为真实相机闭环与长尾安全收益。

### 协同驾驶与多智能体

协同对象正在从低层状态、特征或传感器共享，提升到意图协商和全局决策。最新工作进一步用紧凑连续 proto-plan 广播全局策略，让各车以本地观测完成战术执行，显示“共享低维协调意图”可能成为多车扩展的新接口。车队层面的评价也开始超越平均旅行时间，转向审计不同行程长度与不同地区的延误分布，并以有预算的拥堵响应重规划兼顾效率与公平。边缘节点承担仲裁与审计，但通信延迟、错误意图、恶意参与者、中心协调失效和形式安全保证仍是从仿真走向真实道路的关键缺口。

### 安全与长尾

施工区、夜间、对抗扰动和稀有交互场景持续升温。研究方法从单纯扩数据集转向领域因果链、热成像感知、自动场景生成和可解释失效测试；下一步应重点看真实闭环、安全校准与跨域泛化。

## 机器人／具身智能

### VLA 与机器人基础模型

Scaling 不再只指参数量。新的扩展轴包括更长视觉—动作上下文、更多闭环 rollout、更高行为多样性、连续学习和小参数适配。推理期 fast weights、双时间尺度适配与冻结主干的小型接口层，反映出部署成本与持续学习正在成为核心指标。与此同时，VLA 工程开始把缓存正确性、数值稳定、控制频率对齐和异步流水线作为一等问题，闭环频率与反应延迟正在成为与任务成功率同等重要的指标。门店人形案例进一步显示，从实验室走向真实环境的主要增益可能来自数据筛选、视觉提示、价值诊断和系统集成，而非再换一个更大架构。

新的实时流策略把本体感知设为高频快通道、视觉语言特征设为异步慢通道，并按硬件延迟调整去噪调度。这表明“大骨干是否保留”与“控制是否实时”不必二选一，但视觉突发事件对慢通道刷新率的依赖仍需警惕。

### 操作与人形控制

操作研究强调接触、触觉、长时多阶段任务及人类纠正信号；数据策略也从全程端到端采集转向把学习预算集中在接触关键段，并以主动探测降低位姿不确定性。AXIS 一类系统又把浏览器采集、自动质检、增强、数据版本和留出评测连成可持续增长的数据引擎；低成本机械臂农场进一步把统一预算的真机评测并行化，并将成功、次优与失败轨迹重新沉淀为训练数据。语言抓取开始用 seed point 等轻接口解耦 VLM 的语义判断与轻量几何执行，关节物体操作则用运动学中间表示连接人类视频和机器人策略；双臂操作尝试把扩散先验与碰撞、运动学、交接等可微能量约束组合。人形控制同时沿大规模行为基础模型与低成本遥操作平台演进。数据治理、评分一致性、采样实时性、仿真到真机和安全恢复仍需持续跟踪。

高保真 UMI 正尝试跨过“只能预训练”的边界：通过毫米级轨迹、原生双手相对位姿、微秒同步与超宽视野，仅用无机器人示范完成后训练。与此同时，机器人本体也从固定前提变成生成变量，统一动力学模型可围绕目标运动联合优化结构与控制。

### 导航与空间推理

导航系统开始减少把 3D 场景“翻译成文本”的损失，转而直接向 VLM 注入连续 3D scene tokens；同时，新基准开始主动移除路线级语言中隐含的方向、距离与布局先验，只给目标视图并要求从局部视觉线索规划。当前未见环境成功率仍很低，说明长时证据整合、跨视角目标匹配和闭环稳定性尚未解决。

### 具身安全评测

安全评测正从静态危险识别和最终任务完成，扩展到动作过程中的空间关系、前置条件与连锁风险。新的 benchmark 开始揭示“任务做成但过程违规”的落差；后续关键是覆盖动态人类、接触力和长时风险，并防止语言模板捷径。

### 世界模型

世界模型与扩散策略的评价正在从视频逼真度转向决策吞吐、动作搜索预算和策略排序能力。单步或少步生成、action-centered 解码和训练期视觉动力学监督，都是为实时闭环降低成本；像素空间动作轨迹又开始作为跨 embodiment 接口，让同一视频模型兼做正向动力学与逆向动作生成。新的工程路线一面用块—时刻级缓存调度跳过冗余计算，一面允许长序列局部重新加噪、利用后续上下文修订早期决定。长期误差累积、多模态未来覆盖、额外采样延迟与动力学可行性仍是主要风险。

最新 WAM 进一步把监督从完整 RGB 外观重建转向夹爪、物体与接触区的动态变化，并用 token 级相关性路由推理预算。控制相关表征正在取代“更逼真的未来视频”成为主要目标。

## SLAM、3D 与长期自治

前馈 3D 重建、语义/几何融合 SLAM、多会话对象级变化检测和流式地图成为共同趋势。地图不再被视为静态几何，而是带对象身份、时间变化、语义对应与运动不确定性的长期记忆；连续具身问答进一步表明，仅保存 2D 可通行性不足，视觉语义证据需要锚定到度量 3D 几何。大尺度 3DGS SLAM 以稀疏锚点、流稠密化和空间分区压住长序列的实时与显存成本；结构光路线则显示，若前端深度足够稠密且度量准确，深度主导、仅在退化处引入稀疏视觉和轻量 BA 的简单系统也能稳健实时。另一条互补路线把经典物理模型直接写入学习目标。动态物体、跨季节变化、户外传感边界、回环一致性、置信度校准及真实算力仍是关键判断维度。

## GitHub 开源趋势

### Agent Skills 与工作流资产化

社区正在把 prompt 升级为可版本化、可安装、可组合的 skills。设计、工程实践和内容蒸馏等技能库增长快，说明用户希望复用稳定流程，而不是每次从零描述任务。新一批媒体 Skill 进一步打包镜头配方、运动预览和可执行模板，开始直接交付领域成品；技术书转 Skill 和视频观看工作流又表明，长文档知识与复杂多媒体输入都在被封装为可复用能力。

### Agent 开发环境与上下文基础设施

并行 Agent 环境、MCP 桌面工具、代码知识图谱、本地优先检索和跨工具记忆层持续热门。瓶颈正在从“模型会不会写代码”转向 harness 设计、任务隔离、上下文选择、可观察性、成本和隐私边界；worker、上下文压缩、模型路由、原生多线程操作台与 TUI 目录正在形成独立工具层。

新的分化一端是以 Rust 实现低内存常驻 harness，另一端是将确定性规则流水线与 LLM Agent 结合的代码审查系统。资源效率与决策可审计性正在成为生产 Agent 的两项独立竞争指标。

### Agent 执行治理与供应链

随着 Agent 获得浏览器、终端和业务系统权限，治理正在从被动日志转向贯穿执行生命周期的控制面：动作前授权、执行中观测、执行后验证。同时，模型、harness、数据集、工具与最终产物需要稳定身份和 provenance，方便调试、复现、合规与责任追踪。后续应重点看策略表达能力、绕过风险、性能开销和跨平台互操作性。

### Agent 进入真实生产力场景

Office 文档自动化、产品分析、日志与 session replay、视频编辑等终端产品获得显著关注。社区更奖励能直接解决完整工作流的开源应用，而不只是模型 wrapper 或概念 demo。

### 机器人与空间智能开源

流式前馈 3D 重建进入 Trending，说明空间智能开始从论文热点外溢到通用开源社区。3D 建筑编辑器与跨 Web、桌面、移动端、Jupyter 的 GIS 工具进一步显示，空间智能正在形成面向创作、分析与分享的通用生产力层。后续值得观察其是否形成稳定 SDK、数据接口和机器人实时部署案例。

## 2026-11-28 增量趋势

- **自动驾驶／移动自治：** CrossPlace、OneOcean 与 Nav4Manip 分别把地点检索、数据驱动环境扰动和最终操作可达性变成独立接口。移动系统不应只用“到达目标”验收；候选误配、海况/交通扰动、定位尾延迟和终止条件必须进入闭环报告。
- **机器人／具身智能：** FineDex 的手指—接触意图、HOG-WAM 的未来梯度监督与 MotionRep 的语义表征—3D flow 都在替代不可审计的纯像素/端到端状态。下一步关键是说明这些中间量在遮挡、摩擦失配和真实动作回退中的因果收益。
- **SLAM／3D／长期自治：** 本期未新增独立持久地图方法；CrossPlace 和 MotionRep 仅提供检索/对象动态接口，不能等同于跨日地图维护。长期自治仍须单独验证状态时效、全局重定位和地图污染恢复。
- **GitHub Agent／Skills／基础设施／生产力：** 近期新仓库将性能等价验证、会话蒸馏为 Skill、可发布游戏和可视桌面 Agent 并列，说明社区同时要可复现流程与可感知产物。对会话数据脱敏、MCP 最小权限、发布审批和供应链锁定已是采用门槛。
## 2026-08-13 新增判断

- 驾驶／VLA 的动态计算开始同时作用于语义推理和底层缓存：可执行短 token 缩减推理链，动作置信度则决定视觉 KV 何时必须重算，实时性优化正转向风险感知的预算分配。
- 世界模型评价继续脱离像素逼真度：无动作视频要用闭环成功率证明迁移价值，latent 指标也要覆盖 encoder、predictor 与 planner，能否支持规划成为共同尺度。
- 长期自治逐渐形成证据—记忆—风险三层状态：导航显式累积正负证据，4D 场景图维护对象变化，CVaR 规划约束尾部失败。
- GitHub 社区同时追捧可编辑视觉／Office 成品、统一 Agent 工作区与端侧小模型，生产力的下一轮竞争集中在交付质量、上下文整合和本地控制权。

## 2026-08-14 新增判断

- 自动驾驶安全链条开始把稀疏人工停止反馈、确定性规划监督、风险切片覆盖和渐进攻击检测串起来；安全保证正从单一模型指标转向训练、执行与审计的分层证据。
- 机器人策略的条件化失败成为独立研究对象：初始姿态可诱导选手偏置，结构化单示范可在测试时修复 OOD，而接触求解器的收益也随任务结构变化，平均成功率不足以描述部署边界。
- GitHub 的 Agent 栈继续上下分层：可编辑视觉成品与角色契约位于应用层，模型路由、图原生上下文、跨工具记忆和端侧小模型形成基础层；可管理的上下文与资源成本正取代单纯工具数量成为竞争点。

## 2026-08-18 新增判断

- 自动驾驶规划开始形成“执行误差反馈—课程奖励—安全证书”闭环：控制器不再只是规划器的理想执行器，赛道边界、长程奖励和风险屏障都按运行时证据调整。
- 反应关键 VLA 与占据条件扩散规划把延迟、局部几何和动态风险纳入统一接口；部署评价正在从静态成功率转向反应时间、闭环稳定性和预算约束。
- GitHub Agent 基础设施继续向本地化分层：长期记忆、硬件适配、Apple Silicon batching 与事件运行时同时上榜，社区偏好可控资源成本和跨工具状态连续性。

## 2026-08-20 新增判断

- 驾驶安全正在形成“交通元素语义 + 极限稳定控制”的双层接口：前者把灯牌等规则线索插入端到端栈，后者用 ESC/滑移/反打屏障守住执行域；下一步应以闭环风险和跨天气验证两层协同。
- 机器人泛化的接口进一步收敛到 action flow、集合约束和接触丰富数据：像素运动连接跨本体视频，CompCPZ 保留语言多模态意图，PRISM 则补足工业力触觉证据。
- 具身 Agent 的安全与可靠性从“是否完成”扩展为“是否获授权、能否被打断、结果是否核验”，人形服务系统和 LIBERO-VIFO 共同把过程证据变成一等指标。
- GitHub 社区继续资产化 Agent 能力：上下文数据库、Skills、harness 和方法论占据高增量，同时本地推理与自托管终端产品说明隐私和资源可控仍是强偏好。


## 2026-08-21 增量趋势

- 自动驾驶：世界模型从视觉逼真转向决策对齐，3D Gaussian 与框的统一表示成为感知-规划接口。
- 机器人/具身智能：部分几何推断、视频经验迁移与示范驱动奖励共同降低灵巧操作数据门槛。
- SLAM/3D/长期自治：波动感知记忆强调长期地图的更新预算与错误遗忘。
- GitHub Agent/基础设施/生产力：computer-use、协作空间、插件市场、Skills 与签名授权组成可审计 Agent 运行栈。

## 2026-08-23 增量趋势

- 自动驾驶：决策对齐潜变量、统一 Gaussian/box 场景和条件化仿真评估，把世界模型、表示与回归测试连成决策闭环。
- 机器人/具身智能：持续技能子空间、神经降阶动力学、视频经验与转移奖励共同降低真实示范和实时控制成本。
- SLAM/3D/长期自治：波动感知时空记忆成为长期场景理解的更新与遗忘机制。
- GitHub Agent/基础设施/生产力：Skills、编码 Agent、工作流编排、项目管理与编译运行时形成从经验资产到生产交付的完整栈。

## 2026-08-26 增量趋势

- 自动驾驶：GeoWAM 与 MomADv2 分别把几何未来和指令一致性记忆接入驾驶闭环，世界模型的中间状态正从像素转向可规划结构。
- 机器人/具身智能：意图蒸馏、typed spatial grounding 与 ROS2SmolVLA 形成“语义目标—空间契约—端侧执行”的分层接口。
- SLAM/3D/长期自治：鱼眼跨域生成把环视数据稀缺转化为可控场景编辑问题，后续应以真实传感器噪声和闭环回归验证其价值。
- GitHub Agent/基础设施/生产力：新仓库热点集中在可安装 Skills、桌面 MCP、Agent harness、3D/媒体成品与 C++ 端侧推理，社区偏好可交付与本地可控。

## 2026-08-29 增量趋势

- 自动驾驶与导航：语义视觉条件和俯视空间接口继续探索，关键验证点从离线理解转向闭环延迟、特权信息与跨环境泛化。
- 机器人/具身智能：工业维护、农业采摘和机床看护体现“感知—执行—复检”完整工艺闭环，部署约束与安全互锁成为核心证据。
- SLAM/3D/长期自治：本期 arXiv 原始清单不可用，暂不新增长期自治判断；待接口恢复后补查。
- GitHub Agent/基础设施/生产力：可执行科研 harness、多模态 embedding、生成媒体工作台与 MCP 调试器获得高 star，社区偏好可交付、可组合和本地可控资产。

## 2026-10-26 增量趋势

- 自动驾驶与飞行控制：世界模型开始与可微物理、连续因果反事实结合，评价重点从预测逼真度转向能否解释并约束闭环失败。
- 机器人／具身智能：任务状态、骨架运动学和传感器—运动对齐成为 VLA 的中间接口；它们同时服务于监控、跨本体迁移和低成本模型筛选。
- SLAM／3D／长期自治：本期未形成新的地图结构判断；SkeLAM 的运动学分支提示长期世界模型仍需把可控动作与视觉变化分离。
- GitHub Agent／基础设施／生产力：榜单同时奖励 runtime 隔离、安全审计和可安装设计/教程 Skill，社区偏好从“会生成”转向“能执行、可审计、可复用”。

## 2026-11-23 增量趋势

- 自动驾驶／移动自治：语义 tool-call 与连续动作专家的慢—快分层，和“到达后可停住”的终端认证一起表明，移动自治的关键接口正从 waypoint 回归转向可验证的意图、执行与停止条件。
- 机器人／具身智能：潜动作的正逆动力学共训、意图过程数据和 Mind/Act 组合诊断共同补足了端到端策略看不见的过程态；未来指标需同时报告组合闭环、接触持续性与跨本体可执行性。
- SLAM／3D／长期自治：主动重建开始以可渲染性、剩余采集价值和自主终止管理飞行预算；三维采集系统的评估应同时覆盖重建质量、资源消耗和真实闭环恢复。
- GitHub Agent／Skills／基础设施／生产力：Skill 生态从发现清单进入评测与 CI 质量门，Office SDK 则把 Agent 能力落到可编辑对象；可安装能力的权限、兼容性和行为增益正在成为比 star 更关键的采用门槛。
