# arXiv 自动驾驶、机器人与具身智能晨报｜2026-11-30

## 日期与证据口径

检索截至北京时间 2026-11-30 06:00。周末没有新的 arXiv 常规提交批次；`cs.RO` 等相关分类最新可用批次仍为 **2026-11-25 UTC v1**。本期从该批次回溯补选 7 篇，均未出现在 11 月 25--29 日报告，以下均明确不是当日新稿。题目、作者、时间、机制与数值来自 arXiv 摘要；摘要未完整披露机构时不臆测，性能为作者报告。

## 自动驾驶／移动自治

### 1. [A Failure-Driven Data Flywheel for Post-Training Vision-Language-Action Models](https://arxiv.org/abs/2611.34698)

- **作者／机构／提交：** Yuhao Luo、Zihao Sheng、Zilin Huang 等；机构未完整披露；v1，2026-11-25 16:54 UTC。
- **问题与创新：** 新平台的驾驶 VLA 常缺少针对失败条件的数据。方法在重建的真实场景中插入目标实体，按行为要求绘制 failure map，再把合成数据预算迭代投向仍失败的条件，而非均匀扩充数据。
- **机制／实验与结果：** 遮挡行人场景中，五轮后 AutoVLA 的关键期无碰撞率从 **0.261→0.579**、ReCogDrive 从 **0.390→0.765**；真车上后者安全通过为 **4/5**，基线 **1/5**。停牌让行的线前停车率也由 0.100→0.897（AutoVLA）。
- **关注价值／局限：** 使“哪里补数据”可由闭环失败证据决定；仍主要依赖重建/插入场景，真实稀有事件覆盖、生成偏差、顺序训练遗忘与未发生碰撞的样本量须独立审计。

### 2. [Enhancing Maritime Domain Awareness using Latent Space Representations](https://arxiv.org/abs/2611.34899)

- **作者／机构／提交：** Rikard Vinge、Miguel A. Belenguer-Plomer、Isabelle Wittmann 等；机构未完整披露；v1，2026-11-25 18:51 UTC。
- **问题与创新：** 大规模 Sentinel-1 原始影像会形成处理“数据重力”。工作直接在 TerraMind 的压缩 latent 上做船只检测、定位和类型探测，并发布约 2,000 张与 AIS 对齐、人工核验的样本。
- **机制／实验与结果：** 线性／非线性 probe 在 latent 上检测船只的 ROC-AUC 为 **0.95**；长度超 100m 船只的定位中位误差约 **300m**，主类 AIS type-code 准确率 **62%**，且作者指出其与船长强相关。
- **关注价值／局限：** 是将基础模型表征直接接入广域移动目标态势感知的实用路线；300m 误差和长度混杂不足以支撑近距避碰，仍需报告时间错配、小船、恶劣海况和端到端告警时延。

## 机器人／具身智能

### 3. [RoboEvo²: Recursive Robot Self-Improvement via Harness-Policy Co-Evolution](https://arxiv.org/abs/2611.34675)

- **作者／机构／提交：** Chenzhi Liu、Jiehong Lin、Wei Huang 等；机构未完整披露；v1，2026-11-25 16:39 UTC。
- **问题与创新：** 推理 agent 可探索但成本高，VLA 执行快却受限于演示。RoboEvo² 让失败驱动 coding agent 搜索 code/ICL/policy 路线并沉淀 Skill、路由与经验，再用已验证轨迹和反事实偏好蒸馏反哺策略。
- **机制／实验与结果：** P2H（policy-to-harness）与 H2P（harness-to-policy）递归闭环；LIBERO-PRO standalone 成功率 **11.0%→84.1%**、hybrid **30.4%→90.5%**，并报告 Unitree G1-D hybrid **95.0%**。
- **关注价值／局限：** 将 agent 试探的收益变成可复用执行资产；大幅提升仍需看真实接触失败、代码/工具沙箱、搜索预算、未见任务和“错误经验被固化”的回滚机制。

### 4. [Autonomous Ergodic Robotic Palpation for Elastic Mapping of Curved Soft Tissues](https://arxiv.org/abs/2611.34670)

- **作者／机构／提交：** Luca Beber、Cem Bilaloglu、Edoardo Lamon 等；机构未完整披露；v1，2026-11-25 16:36 UTC。
- **问题与创新：** 传统触诊常假设平面或已有 mesh。该方法仅从曲面点云出发，以 Laplace--Beltrami 几何同时约束材料估计和探索，在连续接触中构建弹性地图。
- **机制／实验与结果：** UKF 估计局部粘弹参数，曲面 Gaussian Process 融合不确定性，diffusion-based ergodic planner 选择下一段信息量高的轨迹，混合力—阻抗控制保持接触；仿真及不同曲率/材料的硅胶 phantom 真机实验均展示一致定位。
- **关注价值／局限：** 将曲率、接触力与主动信息采样纳入同一医疗机器人闭环；摘要未给统一定位误差/安全力阈值，组织非均质、滑移、患者运动与临床验证仍为空白。

### 5. [How Well Do Vision-Language Scene Graphs Serve as Memory for Embodied Question Answering?](https://arxiv.org/abs/2611.34745)

- **作者／机构／提交：** Divyansh Pandey、Shubh Garg、Vedant Khandelwal、Niyati Rawal、Amit Sheth；机构未完整披露；v1，2026-11-25 17:23 UTC。
- **问题与创新：** EQA 的最终正确率混合了记忆、读图和题目先验。论文提出 answerability：固定规则 reader 仅凭图中保留证据能答对的问题比例，以分离“图真的记住了什么”。
- **机制／实验与结果：** 基线只恢复 **24.1%** 可见物体类别；四类定向修复让 answerability **27.2%→37.4%**、重训 QA **71.4%→75.9%**，但更好的 object F1 可反而降低 answerability；一项真实视频测试中图记忆还使准确率下降。
- **关注价值／局限：** 对长期语义地图提出保留证据而非只报 QA 分数的诊断；实验以模拟多房间和固定 reader 为主，图更新延迟、动态遮挡、跨 session 误记和真实导航收益待验证。

## 交叉方向：视觉几何／决策基础设施

### 6. [Tracking Any Point with Agentic Visual Reasoning](https://arxiv.org/abs/2611.34943)

- **作者／机构／提交：** Xuweiyi Chen、Jin Yao、Linzhan Mou 等；机构未完整披露；v1，2026-11-25 18:59 UTC。
- **问题与创新：** 长视频中同一物理点会因遮挡、外观变化而断链，通用 VLM 通常缺少像素级对应能力。AgenTAP 直接预测坐标/可见性，并自主选择要复查的帧以验证身份、修正估计。
- **机制／实验与结果：** 方法从自身初始预测出发主动取证；作者报告 GPT-6 Astra 无 correspondence 专项微调即超过专业跟踪器，并由重识别与重连轨迹构建 EgoTAP-4D；将其加入 D4RT 训练可提升平均 3D tracking。
- **关注价值／局限：** 为动态建图、操作物体追踪和机器人记忆补上“可复查轨迹”接口；摘要未给完整统一数值，主动检视的延迟/成本、错误自证循环和车载实时性需实测。

### 7. [Do We Still Need Reinforcement Learning When We Can Read the World Model?](https://arxiv.org/abs/2611.34656)

- **作者／机构／提交：** Mingchao Zhang、Miduo Cui、Kangze He 等；机构未完整披露；v1，2026-11-25 16:29 UTC。
- **问题与创新：** RL 通常需要大量交互。论文考察 coding agent 直接阅读可读的环境／世界模型源码，将其转成可执行决策规则，再利用线上反馈或离线数据迭代，而不做任务专用 RL 训练。
- **机制／实验与结果：** agent 观察环境实现、合成规则、以反馈修改；作者报告其在多类决策基准达到或超过常规 RL 且用更少交互，并给出规则演化和无源码访问的对照。
- **关注价值／局限：** 为具身仿真、可审计规划和 world-model 工具链提供“读模型再控制”的备选范式；结论依赖可访问且忠实的源码，真实世界隐变量、模型失配、不可安全试错和代码权限不能由基准成绩消除。

## 趋势总结

- **失败正成为数据和系统更新的路由信号。** 驾驶 data flywheel 与 RoboEvo² 都把失败定位、验证和回写置于训练外层；关键不是多采样，而是避免合成偏差或错误轨迹被递归放大。
- **长期自治需要量化“记忆是否可行动”。** EQA scene graph、AgenTAP 和海事情报都把压缩表征接到下游判断，但须同时公开证据覆盖、时效、空间误差与可撤销策略。
- **几何与物理接口回到控制中心。** 曲面触诊和可读世界模型显示，表示若不能把曲率、接触或规则后果交给决策层，就难以只靠离线指标证明其自治价值。
