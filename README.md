# 自动驾驶、机器人与开源趋势日报

## 最新一期｜2026-12-01

- [arXiv 独立报告](reports/2026-12-01/arxiv.md)
- [GitHub Trending 独立报告](reports/2026-12-01/github-trending.md)
- [分类趋势总结](CATEGORY_SUMMARY.md)

## 日期与证据口径

检索截至北京时间 2026-12-01 06:00。周末无新的 arXiv 常规提交批次；相关分类最新可用批次为 **2026-11-27 UTC v1**。本期精选该批次 7 篇此前未纳入本仓库的论文，均明确标为回溯稿而非 12 月 1 日新稿。题目、作者、时间、方法及数值均来自 arXiv 摘要；摘要未完整披露机构时不臆测，实验结论均为作者报告。

## 自动驾驶／移动自治

### 1. [Argus: From Rasterized-Camera Self-Play to Real-Camera Driving](https://arxiv.org/abs/2611.37876)

- **作者／机构／提交：** Yuan Yin、Elias Ramzi、Tuan-Hung Vu、Marc Lafon、Yihong Xu 等；机构未完整披露；v1，2026-11-27 18:28 UTC（回溯）。
- **问题与创新：** 从真实相机观测直接自博弈训练驾驶策略成本极高。Argus 先在廉价栅格化“相机”世界中完成 500 万小时 RL，再仅把预训练视觉编码器对齐到真实相机与其标签生成的 raster twin，力图将技能与外观适配解耦。
- **机制／实验与结果：** Argus-Raster 自博弈、后期以 logged scenes 的单车 PPO 补充；DINOv3 特征对齐后迁移为相机策略。摘要报告仅用 **2.2 小时**重建相机视图已超过一个用 1,800 小时数据训练的 AlpaSim PAI 相机规划器；25 小时对齐后，在 AlpaSim/HUGSIM 比所有比较相机策略高 **5.8 PAI**、**4.9 nuPlan** 点，Argus+ PAI 为 **87.3**。
- **关注价值／局限：** 为“海量低成本控制经验＋少量真实视觉适配”给出明确接口；但 raster 标签、重建相机和真实道路的偏差可能被对齐掩盖，须看传感失效、长尾交互、时延与实车碰撞/接管证据。

## 机器人／具身智能

### 2. [Grounded in Imagination: Belief-Guided Embodied Task Planning in Uncertain, Dynamic Environments](https://arxiv.org/abs/2611.37955)

- **作者／机构／提交：** Anqi Li、Yijia Weng、Yang You、Yining Hong、Leonidas Guibas 等；机构未完整披露；v1，2026-11-27 18:59 UTC（回溯）。
- **问题与创新：** 家居任务同时含未知物位置、含糊偏好与外部人的动态干预，固定状态槽难以覆盖。BeliefAct 将任务相关未知项写成自由文本问题及概率化答案，并为每个假设绑定能证伪它的 test action 与预测观察。
- **机制／实验与结果：** 新观察到来后按预测一致性重加权信念；DUET-Bench 基于 BEHAVIOR-1K 构建 8 类不确定任务。作者报告整体成功率 **86.7%**、平均轮数 **61.4**（基线 65.3--71.7）、交互距离 **169.7m**；60 轮紧预算下为 **75.0%**，基线为 65.0--67.5%，并在双 Agent Watch-and-Help 保持 100% 完成。
- **关注价值／局限：** 把“主动观察什么”与信念更新连成可审计规划变量；自由文本信念的校准、错误测试动作的物理安全、LLM 生成的遗漏假设及真机感知噪声仍需单列评估。

### 3. [CogACT2: Pretraining Simple Vision-Language-Action Models for Strong and Generalizable Robotic Manipulation](https://arxiv.org/abs/2611.37948)

- **作者／机构／提交：** Yaobo Liang、Lin Luo、Chengtang Yao、Zhenhua Liu、Xi Chen 等；机构未完整披露；v1，2026-11-27 18:59 UTC（回溯）。
- **问题与创新：** 通用操作 VLA 日益依赖复杂结构和大规模参数。CogACT2 检验更朴素的 VLM＋action transformer 能否借由统一监督获得泛化，并用 ImageAct 将静态图像依据场景几何转为机器人运动目标来扩展监督。
- **机制／实验与结果：** 模型总计 **2.4B** 参数；异构示范经稳健标定统一到 camera-space action。作者称其在多项仿真基准优于大量 SOTA，并在 3 种真机上完成双臂与灵巧手任务；摘要未列统一成功率表。
- **关注价值／局限：** 提醒规模并非唯一瓶颈，坐标统一和可扩展几何监督同样关键；ImageAct 的几何/标定误差、静态图像到接触动作的分布缺口、跨相机和未见本体的结果需全文与独立复现核实。

### 4. [COMPASS: Bridging Agentic Reasoning and Dexterous Policies via Compiled Task Fields](https://arxiv.org/abs/2611.37941)

- **作者／机构／提交：** Xiaoshen Han、Jiahang Cao、Xinghang Li、Tao Kong、Hang Lai、Weinan Zhang 等；机构未完整披露；v1，2026-11-27 18:58 UTC（回溯）。
- **问题与创新：** VLM Agent 的语义推理精细却不适合高频接触控制，冻结视觉运动策略则相反。COMPASS 把执行前的场景/指令推理编译成有状态 potential field，在动作空间中筛选或纠正策略提出的 action chunk。
- **机制／实验与结果：** field 保留促进任务进展的 chunk、纠偏偏离语义决策的 chunk，而目标邻域仍让底层策略主导；控制环不再查询 Agent。四项真机双臂任务平均成功率由 **6.7%→76.7%**。
- **关注价值／局限：** 是将慢速语义规划转为高速控制约束的清晰范式；potential 编译错误、状态漂移、接触力与动态障碍下的安全回退、额外前置推理时间仍不能由平均成功率覆盖。

### 5. [Parvulus: A 10M-Scale World Action Model for Robot Manipulation](https://arxiv.org/abs/2611.37870)

- **作者／机构／提交：** Abdullah Ali Sivas、Peter Cho-Ho Lam、Zirui Zhou、Yong Zhang；机构未完整披露；v1，2026-11-27 18:24 UTC（回溯）。
- **问题与创新：** 视觉操作常将多十亿参数用于模仿学习。Parvulus 在训练时添加预测空间几何与动力学的生成 decoder，使 policy latent 获得物理 grounding；decoder 推理时完全移除。
- **机制／实验与结果：** 从头在 LIBERO 训练，**9.9M** 参数策略报告 **90--92%** 成功率、超过 **100Hz** 且单步低于 **10ms**，并称可匹配大 100 倍以上模型。
- **关注价值／局限：** 若成立，可把世界模型从在线昂贵模块变成训练期表征约束；结果目前集中于 LIBERO，真实接触、视觉扰动、跨机器人与 aux-decoder 训练成本/消融须验证。

### 6. [ALV: Advancing Whole-Body Intelligence in Reverse, from Action to Language to Vision](https://arxiv.org/abs/2611.37854)

- **作者／机构／提交：** Cao Zhuo、Zhang Yingsheng、Qi Zekun、Chen Xuchuan、Li Zekai 等；机构未完整披露；v1，2026-11-27 18:11 UTC（回溯）。
- **问题与创新：** 人形全身示范稀缺，直接堆叠视觉语言可能把不稳的底层运动带入策略。ALV 反向采用 Action→Language→Vision：先从 tracker 验证的运动建立执行 grounded action space，再以 flow policy 接入指令/本体状态，最后用遥操作数据后训练视觉。
- **机制／实验与结果：** 语言条件动作会随新指令与 proprioception 持续重条件化；摘要称其在 tracker、扰动和长时域下具有较强执行鲁棒性并改善在线指令切换，且动作先验促进后续 VLA，未给可比较数值表。
- **关注价值／局限：** 将平衡/可执行运动作为高层智能的前提，而非附属数据；需看跌倒率、接触冲击、动作空间对人体形态的依赖、视觉加入后的退化和真实环境长序列恢复。

## 交叉方向：SLAM／4D 场景与可控世界模型

### 7. [Mundo: Towards Customizable World Models](https://arxiv.org/abs/2611.37932)

- **作者／机构／提交：** Yihang Luo、Zunnan Xu、Shangchen Zhou、Yushi Lan、Kang Liao 等；机构未完整披露；v1，2026-11-27 18:56 UTC（回溯）。
- **问题与创新：** 视频世界模型擅长外观但隐式状态难指定物体或物理属性。Mundo 用 VLM 从 context views 恢复可编辑、可执行的 scene program，分开几何布局/物理属性与外观；程序计算动作、力、接触后的 proxy state，再引导视频模型生成。
- **机制／实验与结果：** 自动视觉验证与数值拟合共同修正程序；作者报告在 3D proxy reconstruction 与相机可控视频生成上超过既有方法，摘要未提供指标数值。
- **关注价值／局限：** 把“可控世界模型”落到可检查的程序状态，可服务操作、模拟与反事实；对象解析/物性拟合错误会级联污染视频，真实接触动力学、长时一致性、程序安全边界和规划收益仍待实证。

## 趋势总结

- **控制经验与视觉外观正在解耦。** Argus 把驾驶技能放进低成本自博弈，再以少量真实视觉对齐；CogACT2 与 Parvulus 则通过坐标/物理监督提升策略表征。下一步应报告真实传感失配、p95 延迟和闭环安全，而不止仿真分数。
- **慢推理须编译为可验证的快接口。** BeliefAct 的 test action、COMPASS 的 task field、ALV 的执行 grounded action space 都把高层语义变成行动前或行动中的结构化约束；其错误、版本、撤销和急停语义应与成功率并列。
- **世界模型向显式、可编辑状态回归。** Mundo 的可执行 scene program 与训练期物理 decoder 指向同一需求：预测若要支持自治，必须暴露可被校验、更新并限制权限的状态接口。

## 时间与证据口径

检索于北京时间 2026-12-01 06:00。官方 GitHub Trending 页面本轮请求超时，因此本期**不声称**“stars today/this week”。候选由 GitHub Search（2026-11-25--30 创建）发现，并以 Repository API 复核当前 stars、forks、语言、许可证、创建和更新时间；下表“增量依据”仅是创建至查询时的累计增长下界。与 11-30 报告同名项目的 `+` 值是两次 API 快照差，不等同官方日榜。走红原因是编辑推断；排除了明显复制/疑似灌星、营销或安全用途不适合本期范围的仓库。

| 项目 | 当前 stars | 增量依据 | 语言／类别 |
| --- | ---: | --- | --- |
| [llm.asm](https://github.com/alesha-pro/llm.asm) | 4,162 | 较 11-30 快照 +503 | Assembly／极简本地 AI |
| [opengame](https://github.com/nexu-io/opengame) | 4,091 | 较 11-30 快照 +594 | TypeScript／Agent 游戏制作 |
| [Captae](https://github.com/sol1560/Captae) | 1,515 | 11-26 创建至查询累计 | Rust／本地媒体＋MCP |
| [inkworks-skill](https://github.com/Moh4696/inkworks-skill) | 690 | 11-25 创建至查询累计 | JavaScript／设计 Skill |
| [unprompted](https://github.com/mocasus/unprompted) | 464 | 11-29 创建至查询累计 | JavaScript／网页设计质量 Skill |
| [agent-desktop-fleet](https://github.com/CodeGeek04/agent-desktop-fleet) | 227 | 11-27 创建至查询累计 | Go／Agent 沙箱基础设施 |
| [ratchet](https://github.com/itsthecsguy/ratchet) | 213 | 11-28 创建至查询累计 | Rust／Skill 规则检查 |
| [open-robotics-plugin](https://github.com/eust-w/open-robotics-plugin) | 179 | 较 11-30 快照 +25 | Python／机器人 Skill 包 |

## 精选项目

### 1. [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm)

- **确认信息：** API：4,162 stars、636 forks，主语言 Assembly、MIT；11-25 创建、11-30 更新。自述提供 12KB Qwen3-0.6B inference、22KB 可启动 OS 与 32KB 纯 x86-64 NASM Mini-GPT trainer，无 C/libc 依赖；较昨日 API 快照 **+503**。
- **用途／适合人群：** 研究受限运行时、模型推理最小依赖或汇编级教学实现的开发者。
- **走红原因（推断）与提醒：** “模型能跑到多小”兼具技术演示和学习传播性；尺寸/性能主张须独立复现，示例不能直接替代生产服务，还应核查模型权重许可、数值精度与硬件适配。

### 2. [nexu-io/opengame](https://github.com/nexu-io/opengame)

- **确认信息：** 4,091 stars、627 forks，TypeScript、Apache-2.0；11-25 创建、11-30 更新。自述为面向 coding agent 的游戏制作平台，含 100+ 可 remix 游戏，目标覆盖 Unity/Unreal 与多个发布渠道；较昨日快照 **+594**。
- **用途／适合人群：** 要快速原型、改编并发布轻量/3D 游戏的创作者和小团队。
- **走红原因（推断）与提醒：** 将 Agent、模板与分发出口打包，缩短可试玩作品路径；“100K/viral”等为项目自述，须审查模板和素材许可、账号凭据、渠道规则及不受信任代码执行面。

### 3. [sol1560/Captae](https://github.com/sol1560/Captae)

- **确认信息：** 1,515 stars、200 forks，Rust、AGPL-3.0；11-26 创建、11-30 更新。自述为跨 macOS/Windows/Linux 的本地媒体下载与资料库，配浏览器扩展和给 AI assistant 的 MCP server。
- **用途／适合人群：** 希望在本地归档媒体、又要将检索/下载能力受控接入 Agent 的个人或工具开发者。
- **走红原因（推断）与提醒：** 本地优先媒体工作流与 MCP 接口组合直接贴近 Agent 生产力；下载来源的条款/版权、扩展权限、MCP 暴露范围、文件落盘位置与 AGPL 合规必须先明确。

### 4. [Moh4696/inkworks-skill](https://github.com/Moh4696/inkworks-skill)

- **确认信息：** 690 stars、81 forks，JavaScript、MIT；11-25 创建、11-30 更新。自述为让 Agent 绘制“工程图纸风”交互式 3D how-it-works 页面的一项 Skill。
- **用途／适合人群：** 需要把产品机制、流程或空间结构做成可交互解释网页的设计/前端团队。
- **走红原因（推断）与提醒：** 可直接产出视觉可验收工件，且风格定位明确；应评估生成 SVG/WebGL 的性能、无障碍、移动端降级、字体/图标来源和设计系统一致性。

### 5. [mocasus/unprompted](https://github.com/mocasus/unprompted)

- **确认信息：** 464 stars、3 forks，JavaScript、MIT；11-29 创建、11-30 更新。自述为供 AI coding agent 使用的网页“anti-slop”设计规则、reference tokens 与自动 UI linter。
- **用途／适合人群：** 想在 Agent 生成页面时固定视觉基线、减少千篇一律 UI 的前端团队。
- **走红原因（推断）与提醒：** 将审美要求转成 tokens/检查器，适合纳入 CI 或 Agent harness；“好设计”仍有主观与场景性，需检查 lint 规则可配置性、误报，以及品牌/无障碍约束是否能优先。

### 6. [CodeGeek04/agent-desktop-fleet](https://github.com/CodeGeek04/agent-desktop-fleet)

- **确认信息：** 227 stars、22 forks，Go、Apache-2.0；11-27 创建、11-30 更新。自述用 microVM、MCP tools 和 live console 在自有计算机上运行多台轻量、沙箱化 Linux desktop 供 Agent 使用。
- **用途／适合人群：** 需要并行浏览器/桌面任务、并重视隔离与可视化运维的 Agent 平台工程师。
- **走红原因（推断）与提醒：** 把多 Agent 的 GUI 执行面与隔离打包为本地基础设施；microVM 配置不自动保证安全，仍应审计网络 egress、挂载、剪贴板、凭据、资源上限和销毁/取证策略。

### 7. [itsthecsguy/ratchet](https://github.com/itsthecsguy/ratchet)

- **确认信息：** 213 stars、7 forks，Rust、MIT；11-28 创建、11-30 更新。项目将 `CLAUDE.md`、`AGENTS.md`、`SKILL.md` 中的 guardrail 转为跨 coding-agent harness 的确定性规则检查。
- **用途／适合人群：** 希望将 Agent 指令中的可机器判定约束前移到提交/CI 阶段的工程团队。
- **走红原因（推断）与提醒：** 对“仅靠 prompt 约束不稳定”的痛点给出 lint 式接口；规则覆盖不是安全证明，需评估解析边界、规则逃逸、版本化例外与对实际工具调用的强制程度。

### 8. [eust-w/open-robotics-plugin](https://github.com/eust-w/open-robotics-plugin)

- **确认信息：** 179 stars、0 forks，Python、Apache-2.0；11-25 创建、11-30 更新。自述提供 MuJoCo、感知、规划、sim2real 与 bring-up 的机器人 Agent Skills，并说明改编自 `google-deepmind/robotics-antigravity-plugin`；较昨日快照 **+25**。
- **用途／适合人群：** 想在 Codex/Claude Code 等环境串联机器人仿真、感知与部署步骤的研究/工程用户。
- **走红原因（推断）与提醒：** 将跨学科机器人常用流程包装为可调用资产，降低入口成本；来源、维护、许可证兼容和任何 ROS/设备命令的最小权限、急停与干跑机制必须逐项验证。

## 技术趋势与社区偏好

- **Skill 正从提示模板演化为可检查的交付层。** inkworks-skill、unprompted、ratchet 与 robotics plugin 分别覆盖视觉产物、设计规则、确定性 guardrail 和物理工作流；社区偏好可嵌入日常开发的能力包，而不只是 prompt 集合。
- **Agent 执行面同时下沉到本地资源与上升到可发布工件。** agent-desktop-fleet 提供隔离桌面，Captae 暴露本地媒体 MCP，opengame 直达可玩作品；每一层都需显式的文件、网络、账号与版权边界。
- **最小可运行实现仍有强号召力。** llm.asm 的持续增长说明开发者仍重视可理解的底层路径；但教育/演示价值不能外推为生产稳定性或安全性。

## 证据链接

- [GitHub Search API](https://docs.github.com/rest/search/search#search-repositories) 与 [Repository API](https://docs.github.com/rest/repos/repos#get-a-repository)：用于发现并复核 metadata；本期未宣称官方 Trending 日增。
## 内容标准与归档

每期 arXiv 按问题、创新、机制、实验、价值和局限选篇；GitHub 区分可核验元数据与编辑推断。历史文件位于 [`reports/`](reports/)，跨期判断见 [分类趋势总结](CATEGORY_SUMMARY.md)。
