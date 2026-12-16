# 自动驾驶、机器人与开源趋势日报

## 最新一期｜2026-12-17

- [arXiv 独立报告](reports/2026-12-17/arxiv.md)
- [GitHub Trending 独立报告](reports/2026-12-17/github-trending.md)
- [分类趋势总结](CATEGORY_SUMMARY.md)

以下直接展示本期两份报告正文；独立链接保留作归档入口。

# arXiv 自动驾驶、机器人与具身智能晨报｜2026-12-17

## 日期与证据口径

检索截至北京时间 2026-12-17。arXiv `cs.RO` 最新完整可索引批次为 **2026-12-15 UTC**；以下均为该日 v1，**不是 12-17 当天投稿**。标题、作者、日期、摘要及量化结果均逐篇以 [arXiv Atom API](https://export.arxiv.org/api/query?search_query=cat%3Acs.RO%26sortBy=submittedDate%26sortOrder=descending%26max_results=100)核验。

## 自动驾驶／移动自治

### [Policy-Conditioned Future-Failure Monitoring for Learned Driving Policies in Vulnerable Road User Interactions](https://arxiv.org/abs/2612.24487)

- **作者／时间：** Willams de Lima Costa、João Marcelo Xavier Natário Teixeira、Veronica Teichrieb；v1：2026-12-15。
- **问题、创新与机制：** 从策略 rollout 的 30-step 碰撞／失败标签训练策略条件化监视器，替代将 VRU 风险视为场景固有属性的 TTC／距离规则。
- **实验、价值与局限／跟进：** ScenarioNet 中 failure/crash PR-AUC 较 Distance/TTC +0.2545/+0.2407；20% 告警预算 recall +0.2547/+0.2809。两 BC 策略标签变化 46.5%/30.5%，且独立刹车损失路线完成；须补干预律、误报代价和真实闭环。

### [Modeling Interaction-Aware Driving Behavior using Graph-Based Representations and Multi-Agent Reinforcement Learning](https://arxiv.org/abs/2612.25046)

- **作者／时间：** Fabian Konstantinidis、Moritz Sackmann、Ulrich Hofmann、Christoph Stiller；v1：2026-12-15。
- **问题、创新与机制：** 以道路和可变邻车集合的图输入共享 PPO 策略，学习沿路、避碰、舒适加速，并在 INTERACTION 环岛与行为克隆对照。
- **实验、价值与局限／跟进：** 作者展示密集交通通行；摘要未报碰撞、效率及跨路口泛化。图保留拓扑／交互价值高，仍应测试混合交通、同质化和尾部风险。

## 机器人／具身智能

### [PokeBot: Physics-Ready Digital Twins from a Phone and a Poke](https://arxiv.org/abs/2612.25144)

- **作者／时间：** Yuze Cai、Zehao Wen、Justin Ely、Tuhin Basu、Yash Jangir、Homanga Bharadhwaj 等；v1：2026-12-15。
- **问题、创新与机制：** 用约 20 美元力探头的人类推击和手机 LiDAR RGB-D，为视觉重建补充摩擦、质量等系统辨识证据，产出 real2sim2real 资产。
- **实验、价值与局限／跟进：** 35 个物体／关节件、404 次留出推击的预测误差较 VLM 物性猜测降 58–72%，三种本体 129 次真机 rollout。仍须检验人工采样偏差、物性时变、软体多接触和标定。

### [RoboRSIBench: Benchmarking Recursive Self-Improvement in Embodied Agents](https://arxiv.org/abs/2612.25122)

- **作者／时间：** Weiye Hu、Baijun Chen、Zhangzheng Tu、Chen Jing、Zeming Yang、Zihuan Peng 等；v1：2026-12-15。
- **问题、创新与机制：** 30 个动态任务组成三层技能 DAG；6,000 控制步 Playground 练习后冻结版本快照，再单次 Exam，区分迁移增长与轨迹记忆。
- **实验、价值与局限／跟进：** 比较 EmbodiedEvo、RPent 的 zero-shot、直接练习、DAG transfer。把自改进转为可审计证据链；仍为仿真，需验证真机伤害、回滚和自改代码权限。

### [Grounding Dexterous World Action Models in Physical Representations](https://arxiv.org/abs/2612.24998)

- **作者／时间：** Chaojian Shi、Xulan Qiu、Hangxu Liu、Kaipeng Fang、Xuekun Jiang、Jinghao Yan 等；v1：2026-12-15。
- **问题、创新与机制：** Sage-DexMan 同时预测视频、手物 3D point flow、手拓扑和动作，以投影、局部运动、正运动学限制像素—接触—关节责任链。
- **实验、价值与局限／跟进：** 22 个仿真、6 个真实灵巧任务中，较强 VLA/WAM 成功率 +5.6/+16.7 点。仍应测点流／相机误差、遮挡、触觉缺失和恢复。

### [HWM-0 Technical Report: Scaling Robot Learning through Unified World Modeling](https://arxiv.org/abs/2612.24933)

- **作者／时间：** Xinjiang Wang、Xia Chen、Zhihao Sun、Taojun Ding、Wenhao Hu、Tingyang Xiao 等；v1：2026-12-15。
- **问题、创新与机制：** 将任务语义、视觉动力学和共享 task-space 动作统一建模，利用逾 10 万小时人类、机器人、仿真经验。
- **实验、价值与局限／跟进：** 作者称单 checkpoint 覆盖五个基准并展示真实泛化；摘要无具体分数。需核查数据许可／配比、动作接口、成本与公平基线。

## 交叉方向（SLAM／3D／长期自治）

### [CROSS 2: Multi-Session Mapping with Change-Robust Relocalization](https://arxiv.org/abs/2612.23926)

- **作者／时间：** Jiaming Wang、Jizhuo Chen、Zhiwei Xue、Volodymyr Shcherbyna、Linh Kästner、Harold Soh；v1：2026-12-15。
- **问题、创新与机制：** 保留多个 `SE(3)` 假设，VGGT-X 提议跨 session 配准；仅在尺度恢复、统计和时序运动验证后写入拓扑地图。
- **实验、价值与局限／跟进：** ROVER 跨 14 个月夜间重定位 95–96%（特征 76%、CROSS 53%、其他至多 33%）；四足 1.5 km、207 次为 96–99.5%。需继续测动态变化、失效传感、尾延迟、隔离／撤销。

## 趋势总结

- 驾驶风险、RSI 经验、物性与地图均应转为带策略／版本／力／时序验证的可审计状态。
- 机器人模型正以接触点流、运动学和共享动作接口约束动作责任；真机伤害、p95 时延和回退须共同验收。

# GitHub 开源趋势晨报｜2026-12-17

## 时间与证据口径

官方 Trending 本轮请求超时，未伪称实时日榜。入榜／日增采用 [第三方 2026-12-16 UTC 归档](https://github.com/jastfan/github-trending/blob/main/archives/2026-12/2026-12-16.md)；当前信息采用 [GitHub REST API](https://api.github.com/)逐仓库快照，不能以累计 stars 倒推日增。

| 项目 | 当前 stars | 归档日增 | 类别 |
| --- | ---: | ---: | --- |
| [openai/plugins](https://github.com/openai/plugins) | 10,000 | +621 | JavaScript／插件目录 |
| [mattpocock/skills](https://github.com/mattpocock/skills) | 349,498 | +1,313 | Shell／工程 Skills |
| [Zaneris/passenger](https://github.com/Zaneris/passenger) | 1,855 | +521 | C#／Agent-native IDE |
| [vllm-project/vllm-ascend](https://github.com/vllm-project/vllm-ascend) | 3,344 | +6 | Python／推理插件 |
| [commaai/openpilot](https://github.com/commaai/openpilot) | 64,831 | +314 | Python／驾驶辅助 |
| [aquasecurity/trivy](https://github.com/aquasecurity/trivy) | 40,451 | +77 | Go／供应链安全 |
| [promptfoo/promptfoo](https://github.com/promptfoo/promptfoo) | 28,514 | +52 | TypeScript／评测安全 |
| [wshobson/agents](https://github.com/wshobson/agents) | 43,833 | +203 | Python／能力包 |

## 精选项目

### [openai/plugins](https://github.com/openai/plugins)

- **确认信息：** 10,000 stars、JavaScript、`NOASSERTION`；归档 +621，官方描述为 OpenAI Plugins。
- **用途／推断／适合人群：** 插件集成开发者。连接器仍是 agent 分发入口；须审核维护状态、数据／网络／密钥权限和许可证。

### [mattpocock/skills](https://github.com/mattpocock/skills)

- **确认信息：** 349,498 stars、Shell、MIT；归档 +1,313，来自 `.agents` 的工程 Skills。
- **用途／推断／适合人群：** coding-agent 工程团队。可复制步骤受欢迎；须检查脚本副作用、文件根、外部调用和版本复现。

### [Zaneris/passenger](https://github.com/Zaneris/passenger)

- **确认信息：** 1,855 stars、C#、MIT；归档 +521；跨平台 .NET IDE 含 Roslyn、调试／性能工具和 MCP server。
- **用途／推断／适合人群：** .NET agent 工具团队。真实工程观测有价值，也扩大进程／工作区权限；应隔离根目录、审计调用。

### [vllm-project/vllm-ascend](https://github.com/vllm-project/vllm-ascend)

- **确认信息：** 3,344 stars、Python、Apache-2.0；归档 +6；Ascend 的 vLLM 硬件插件。
- **用途／推断／适合人群：** Ascend 推理团队。应测吞吐、内存、算子覆盖、驱动矩阵、降级及模型许可。

### [commaai/openpilot](https://github.com/commaai/openpilot)

- **确认信息：** 64,831 stars、Python、MIT；归档 +314；自述支持 300+ 车型的驾驶辅助 robotics OS。
- **用途／推断／适合人群：** 车端研究者。完整栈有传播力，但不等于安全／合规背书；按车型、硬件、法规、人工监督评估。

### [aquasecurity/trivy](https://github.com/aquasecurity/trivy)

- **确认信息：** 40,451 stars、Go、Apache-2.0；归档 +77；扫描漏洞、错误配置、秘密与 SBOM。
- **用途／推断／适合人群：** CI/CD 安全团队。固定数据库时点、保护扫描日志、处理例外，修复审批与 agent 写入权限分开。

### [promptfoo/promptfoo](https://github.com/promptfoo/promptfoo)

- **确认信息：** 28,514 stars、TypeScript、MIT；归档 +52；提供 prompt、agent、RAG 评测及安全扫描、CLI/CI。
- **用途／推断／适合人群：** LLM 产品团队。测试集须版本化、脱敏、标来源；攻击测试需授权和凭据隔离。

### [wshobson/agents](https://github.com/wshobson/agents)

- **确认信息：** 43,833 stars、Python、MIT；归档 +203；用 Markdown 和生成／校验／evals 适配多 harness。
- **用途／推断／适合人群：** 多入口 agent 平台。格式可移植不等于权限／行为等价；逐 harness 测试权限、注入、版本与供应链。

## 技术趋势与社区偏好

- 流程能力包、IDE 观测、评测、安全与连接器组成工程化 agent 执行面；硬件适配、供应链扫描和车端栈仍是运行底座。
- 每个能力包、MCP、插件和测试工具都可能扩大文件、网络、进程、密钥边界；采用需要可复现构建、许可证、最小权限、人工审批和回滚。

## 历史归档与内容标准

- [全部报告归档](reports/)
- [跨期分类总结](CATEGORY_SUMMARY.md)
- 每期均分离论文实际日期、Trending 增量、API 累计 stars，以及确认信息和编辑判断。
