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
