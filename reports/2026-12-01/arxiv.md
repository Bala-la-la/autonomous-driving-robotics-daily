# arXiv 自动驾驶、机器人与具身智能晨报｜2026-12-01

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
