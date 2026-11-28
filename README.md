# 自动驾驶、机器人与开源趋势日报



## 最新一期｜2026-11-29

- [arXiv 独立报告](reports/2026-11-29/arxiv.md)
- [GitHub Trending 独立报告](reports/2026-11-29/github-trending.md)
- [分类趋势总结](CATEGORY_SUMMARY.md)


## 日期与证据口径

检索截至北京时间 2026-11-29 06:00。arXiv `cs.RO` 最新相关常规提交仍为 **2026-11-25 UTC v1**；本期为该批次的第二轮补选，以下 7 篇均未出现在 11 月 25--28 日报告，故不是当日新稿。题目、作者、时间、机制及数值来自 arXiv 摘要；作者机构在摘要未完整披露时不臆测，性能均为作者报告。

## 自动驾驶／移动自治

### 1. [Was the Model Given the Right Action? Auditing and Repairing Action Interfaces in Navigation World Models](https://arxiv.org/abs/2611.34739)

- **作者／机构／提交：** Ajmain Istiak Apon、Md Mehedi Hasan、Sejuti Rahman；机构未完整披露；v1，2026-11-25 17:18 UTC。
- **问题与创新：** 导航世界模型的未来预测常因 rollout 的动作编码与训练期不一致而被误判。ActRosetta 审计并在信息充分时修复编码、归一化和接口不匹配，而非重训模型。
- **机制／实验：** 三项相互作用的输入差异被联合修正后，RECON 上 DreamSim 平均视觉误差降 **42%**，且会改变 checkpoint 排名；只修归一化反而变差。
- **关注价值／局限：** 它为自动驾驶/导航的 world-model 评测先补上“输入可比性”门槛；尚未证明预测改善能转化为闭环安全或控制收益，且诊断覆盖有限。

### 2. [Anytime-Valid Sequential Verification for Sensing-Efficient Robot Navigation under Perception Uncertainty](https://arxiv.org/abs/2611.34764)

- **作者／机构／提交：** Saad Korchi、Abderrahim Waga；机构未完整披露；v1，2026-11-25 17:32 UTC。
- **问题与创新：** 固定扫描次数浪费传感预算。方法以高斯似然比序贯检验，在机器人 footprint 新覆盖格子证据充分时才停止扫描。
- **机制／实验：** 18 张地图的 324 场景中，与四次扫描基线均无观测碰撞，平均扫描 **123.15 vs 224.13**（少 **45.05%**）；未知地图的空间预算变体再降 **11.58%**，但持久偏差压力测试 54 场全部失败。
- **关注价值／局限：** 适合把感知开销和可通行置信度接入移动机器人规划；结论依赖观测模型与静态栅格，需实车验证偏置、动态体和延迟。

## 机器人／具身智能

### 3. [SOLVE: Sparse, Ordered Keyposes Make LLM Agents Versatile and Efficient Robot Manipulator](https://arxiv.org/abs/2611.34750)

- **作者／机构／提交：** Xiang Li、Hongyu Zhou、Ya-Li Li 等；机构未完整披露；v1，2026-11-25 17:25 UTC。
- **问题与创新：** LLM agent 做逐步稠密控制昂贵。SOLVE 每次生成有序 6-DoF 稀疏关键位姿，运动规划器插值，按执行反馈反思并蒸馏规则。
- **实验与结果：** RoboDojo **74.5%**、RoboLab **84.5%**，单 episode 平均 **$1.7**、称为既有稠密 agent 的 **12×** 更省；真机 16 个零样本任务 85 次中成功 75 次（**88%**）。
- **关注价值／局限：** 将长程移动和精细接触以同一可审计接口交给 LLM；关键位姿插值仍可能忽略碰撞/力约束，需报告失败恢复与尾延迟。

### 4. [ELMO: Emergent Representations In Imitation Learning Via Dynamic Hierarchical Action Chunking](https://arxiv.org/abs/2611.34741)

- **作者／机构／提交：** Jasper Gerigk、Yang Xu、Nicholas Rhinehart、Igor Gilitschenski；机构未完整披露；v1，2026-11-25 17:19 UTC。
- **问题与创新：** MSE 将所有动作等权，传统 latent action 又缺环境语义。ELMO 联合训练 VLA planner、观测条件 decoder 与动态 chunking，让动作码表达“取、抓、抬”等情境化意图。
- **实验与结果：** LIBERO-Plus 比可比方法高 **9.6** 个百分点；CALVIN 平均任务长度改善 **0.75**；Blocks 仿真/真实泛化成功 **38.6%**，全部基线低于 **5%**。
- **关注价值／局限：** 为阶段可解释、可重规划控制提供比固定 chunk 更细的接口；尚未说明复杂接触、跨本体和在线 chunk 边界失配下的安全性。

### 5. [RePace: Reasoning about Demonstration Speedup for Faster Vision-Language-Action Policies](https://arxiv.org/abs/2611.34864)

- **作者／机构／提交：** Insup Lee、Hojin Jeon、Sunguk Shin 等；机构未完整披露；v1，2026-11-25 18:30 UTC。
- **问题与创新：** 人类演示速度会固化进 VLA；固定片段加速会损失对准阶段。RePace 离线比较候选重定时后的观测—动作对，让预训练语言模型结合视觉和指令选择逐窗口速度曲线。
- **实验与结果：** 在 LIBERO 与 RoboCasa-Kitchen 的任务效率优于加速基线；Franka 三任务成功率持平或更高，且成功试次更快。
- **关注价值／局限：** 以数据重定时降低部署时额外选速模块需求；摘要未给统一绝对时延/成功率，急停、接触冲击与不同控制频率仍待报告。

### 6. [Toward Agentic Robotics: A Large-Scale Study of Harness Design for Robot-Use Agents](https://arxiv.org/abs/2611.34778)

- **作者／机构／提交：** Yuxiang Lai、Jike Zhong、Yu-Jhe Li 等；机构未完整披露；v1，2026-11-25 17:39 UTC。
- **问题与创新：** VLM 推理与 VLA/WAM 精控组合时，harness 设计常凭少量试验。研究以 8 个基准、6 个 VLM、15 个策略 checkpoint、逾 **47 万** rollout 做受控设计研究。
- **实验与结果：** 七项研究指出工具、policy code 和 test-time VLM 参与时机应随模型能力变动；X-Harness 不更新权重，报告最高带来 **+42.8** 点成功率。
- **关注价值／局限：** 为 agentic robot 的系统集成提供可复现实验尺度；仿真 rollout、API 成本和组合搜索不等同于真实硬件鲁棒性与权限安全。

## 交叉方向：3D 感知／仿真基础设施

### 7. [BOP-Refer: Benchmark for Monocular 3D and 2D Object Grounding](https://arxiv.org/abs/2611.34862)

- **作者／机构／提交：** Tomas Hodan、Vineet Bhat、Martin Sundermeyer 等；机构未完整披露；v1，2026-11-25 18:29 UTC。
- **问题与创新：** 语言指代对象的 3D 定位缺少统一基准。BOP-Refer 汇集 9 个 BOP 数据集，以 VLM 生成、人工核验描述，并由 3D 模型/6DoF 标注导出 2D/3D 真值框。
- **实验与结果：** 评测 17 个前沿 VLM，最佳 Gemini 4 Carbon 2D `AP_IoU2D` **72.6%**，3D `AP_IoU3D` 仅 **12.4%**；主要误差为深度与尺度。
- **关注价值／局限：** 明确揭示“看懂指令”不等于可用于抓取/驾驶的公制空间 grounding；覆盖仍以 BOP 物体为主，应扩展遮挡、动态物体和闭环抓取。

## 趋势总结

- **评测先审计接口。** ActRosetta 与 BOP-Refer 都说明 action/尺度接口错位足以颠覆模型排名或使语言 grounding 无法执行。
- **控制正转向可变粒度。** SOLVE、ELMO、RePace 分别从关键位姿、语义 chunk、演示时间轴压缩动作，效率提升须与接触安全、恢复和 p95 时延绑定。
- **Agentic robotics 进入系统工程阶段。** 大规模 harness 对比有价值，但工具权限、真实部署成本与硬件失败模式仍不能由仿真成功率替代。



## 时间与证据口径

检索于北京时间 2026-11-29 06:00。官方 Trending 页面未作为本期数值来源；项目由 GitHub Search（2026-11-22--28 创建）发现，并以 Repository API 复核当前 stars、forks、语言、许可证、创建/更新时间和描述。下表“增量依据”仅是**创建至查询的累计增长下界**，不是 24 小时星增；走红原因均为编辑推断。

| 项目 | 当前 stars | 增量依据 | 语言／类别 |
| --- | ---: | --- | --- |
| [100x-engineer-skill](https://github.com/DeadInternetStudios/100x-engineer-skill) | 1,723 | 11-23 创建至查询累计 | JavaScript／工程 Skill |
| [safe-anything](https://github.com/erkamyaman/safe-anything) | 852 | 11-22 创建至查询累计 | Rust／安全扫描 |
| [Captae](https://github.com/sol1560/Captae) | 590 | 11-26 创建至查询累计 | Rust／本地媒体/MCP |
| [inkworks-skill](https://github.com/Moh4696/inkworks-skill) | 570 | 11-25 创建至查询累计 | JavaScript／创作 Skill |
| [clipy](https://github.com/clipy-recorder/clipy) | 570 | 11-22 创建至查询累计 | Rust／AI 屏幕记录 |
| [v2](https://github.com/agentnativeinc/v2) | 337 | 11-23 创建至查询累计 | Go／视频版本控制 |

## 精选项目

### 1. [DeadInternetStudios/100x-engineer-skill](https://github.com/DeadInternetStudios/100x-engineer-skill)

- **确认信息：** API：1,723 stars、243 forks，JavaScript、MIT，11-23 创建、11-28 更新；自述将 prompt 变成带形式化验证的生产级代码。
- **用途／适合人群：** 把编码 Agent 的设计、实现、验证流程包装为 Skill；适合已有测试/规格、希望把审查前移的团队。
- **走红原因（推断）与提醒：** “可验证产出”回应了对 vibe coding 不可控的焦虑；形式化声明不等于完整安全证明，应审计所覆盖性质、工具链、依赖与生成代码。

### 2. [erkamyaman/safe-anything](https://github.com/erkamyaman/safe-anything)

- **确认信息：** 852 stars、100 forks，Rust、MIT，11-22 创建；自述扫描 XSS、SQL 注入、泄漏 secrets、依赖 CVE 与 AI-agent 配置。
- **用途／适合人群：** 在 CI 或本地为 Web、依赖和 Agent 配置做快速安全筛查；适合需要先做基线清单的小型工程团队。
- **走红原因（推断）与提醒：** Agent 外部工具权限扩大，使“一次扫描多层风险”更易传播；不能替代 SAST、渗透测试或人工威胁建模，勿上传生产 secrets。

### 3. [sol1560/Captae](https://github.com/sol1560/Captae)

- **确认信息：** 590 stars、71 forks，Rust、AGPL-3.0，11-26 创建；本地跨平台媒体下载/库管理，含浏览器扩展与供 AI assistant 使用的 MCP server。
- **用途／适合人群：** 管理个人媒体库并向本地 agent 暴露受控检索/下载接口。
- **走红原因（推断）与提醒：** 本地优先媒体工作流和 MCP 接口同时满足创作者与 Agent 使用；须核对内容授权、服务条款、AGPL 义务及 MCP 的文件/网络权限。

### 4. [Moh4696/inkworks-skill](https://github.com/Moh4696/inkworks-skill)

- **确认信息：** 570 stars、55 forks，JavaScript、MIT，11-25 创建；用于生成工程图纸风格、可交互的 3D “how it works” 页面。
- **用途／适合人群：** 将产品/工程原理转为网页互动讲解；适合教育、开发者文档和产品原型。
- **走红原因（推断）与提醒：** 能立刻产出可分享的视觉工件；应检验移动端性能、可访问性、3D 资源版权及生成代码的依赖安全。

### 5. [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)

- **确认信息：** 570 stars、2,670 forks，Rust、Apache-2.0，11-22 创建；自述为可让 AI agent 消费录屏和语音说明的屏幕录制器。
- **用途／适合人群：** 将 bug 复现、演示或流程说明转为可由人和 agent 检索的多模态记录。
- **走红原因（推断）与提醒：** 屏幕上下文是 Agent 理解真实操作的缺口；录屏可能含凭据、客户信息和通知，需默认脱敏、访问控制与保留期限。

### 6. [agentnativeinc/v2](https://github.com/agentnativeinc/v2)

- **确认信息：** 337 stars、27 forks，Go、MIT，11-23 创建；自述为由 coding agent 制作的视频项目提供版本控制。
- **用途／适合人群：** 给 prompt、素材、timeline 与产出视频建立可回查版本关系；适合多轮 AI 视频制作。
- **走红原因（推断）与提醒：** Agent 创作从单文件转向需要回滚/比较的项目资产；仍需验证大文件存储成本、素材版权、可重复 render 和团队权限模型。

## 技术趋势与社区偏好

- **从生成到可验证交付。** 100x-engineer-skill 与 safe-anything 将约束/扫描前移，但声称的验证范围必须独立审计。
- **Agent 正消费真实工作证据。** clipy、Captae 和 v2 分别把屏幕、媒体和视频版本开放给 agent，隐私、授权与可撤销访问成为默认设计项。
- **Skill 偏好可见工件。** inkworks-skill 显示能直接生成互动展示的窄技能仍具传播力，热度不能替代维护质量或生产可用性。

## 证据链接

- [GitHub Search API](https://docs.github.com/rest/search/search#search-repositories) 与 [Repository API](https://docs.github.com/rest/repos/repos#get-a-repository)：用于发现并复核 metadata；本期未宣称官方 Trending 日增。
## 内容标准与归档

每期 arXiv 按问题、创新、机制、实验、价值和局限选篇；GitHub 区分可核验元数据与编辑推断。历史文件位于 [`reports/`](reports/)，跨期判断见 [分类趋势总结](CATEGORY_SUMMARY.md)。
