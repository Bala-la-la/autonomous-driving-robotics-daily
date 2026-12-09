# arXiv 自动驾驶、机器人与具身智能晨报｜2026-12-10

## 日期与证据口径

检索截至北京时间 2026-12-10。本期以最新可获得的 **2026-12-07--08 UTC** arXiv v1 批次为准（北京时间晨报窗口尚未形成 12-10 UTC 新批次）；这不是当天投稿。逐篇由 arXiv Atom API 的 v1 日期、作者、分类和摘要核验，实验数字仅引用摘要明示结果；机构未在元数据中披露时不猜测。

## 自动驾驶／移动自治

### [Glance to Update, One Pass to Decide: Real-Time Vision-Language-Action Models for Autonomous Driving](https://arxiv.org/abs/2612.12009)

- **作者／时间：** Arash Akbari、Nirav Savaliya、Vikrant Nagpure、Haruya Ishikawa、Yuki Kizumi、Yanzhi Wang、Nakul Agarwal；机构未披露；cs.RO/cs.AI/cs.CV/cs.LG，v1：2026-12-07。
- **问题、创新与机制：** 驾驶 VLA 的多相机历史编码与逐 token 推理难满足实时性。`GlanceDrive` 以小编码器将相对上次完整观察的变化压为 delta token；`Gaze Policy` 在完整 Look、压缩 Glance、沿用计划 Hold 间选择；`One-Pass Decide` 单次前向评分候选决策语，再从缓存表示规划。实时 AlpaSim 在模型等待时按旧计划推进车辆，显式测出推理延迟后果。
- **实验、价值与局限：** 在 PhysicalAI-AV/nuReasoning，平均每步计算对 Alpamayo 1.5 加速 9.3--10.1×、FlashDrive 2.0--2.2×、Qwen-Drive-1.0 6.1--8.6×；离线闭环以 4.5× 更低仿真步延迟保持相当质量，实时评测下慢基线恶化。价值在于把“等模型”纳入闭环指标；仍须审查 Look/Glance 误选、极端事件、候选短语覆盖和真实车端 p95 时延。

## 机器人／具身智能

### [Rehearse, Then Act: Safe, Constrained Long-Horizon Manipulation with a Digital Twin](https://arxiv.org/abs/2612.12095)

- **作者／时间：** Jaeyoun Choi、H. M. Sabbir Ahmad、Mingxin Yu、Ruixiao Yang、Anjali Parashar、Chuchu Fan；机构未披露；cs.RO，v1：2026-12-07。
- **问题、创新与机制：** VLM 生成长程程序时，当前可行摆放会破坏后续空间或期限。方法先在数字孪生中逐步 rehearsal，预测物体落点、检查后续抓取/放置及累计时限；若拒绝原计划，则在并行孪生副本以代价引导搜索替代序列。
- **实验、价值与局限：** 仿真空间任务成功率 13.3%→93.3%，时间任务按时成功 44.4%→94.4%；相机建模孪生的真机五个布局均拒绝原 VLM 计划、修复后均成功；SafeLIBERO 达 98.3% 任务与安全联合成功。它把预执行拒绝变为安全接口；数字孪生误差、感知遮挡、搜索预算及五例真机规模仍需扩展。

### [Safety-Aware Diffusion Policies via Denoising-Time CBF Filtering for Robotic Manipulation](https://arxiv.org/abs/2612.12245)

- **作者／时间：** Huayang Cui、Jianing Zhao、Ruijia Liu、Qifeng Yuan、Mingyang Feng、Xiang Yin；机构未披露；cs.RO，v1：2026-12-08。
- **问题、创新与机制：** 约束状态规划会受逆动力学/跟踪误差影响，末端安全滤波只能停下而难以绕障。该方法在预训练 diffusion policy 的若干去噪步内投影 action chunk 到离散时间 CBF 约束，再回灌后续去噪；每次仅执行短前缀并据新观测重规划。
- **实验、价值与局限：** robomimic Can/Square/Lift 的 300 次/方法试验中，联合成功安全率 42.7%，比最佳受约束 diffusion 基线高 25.4 个百分点、比路径保持滤波高 32.4 个百分点；真实 UR3 展示绕障。价值是安全约束改变候选而非仅拒绝候选；需检验 CBF 模型失配、障碍感知延迟和接触任务。

### [Kinex: One Self-Improving Agent for Every Robot](https://arxiv.org/abs/2612.12448)

- **作者／时间：** Chenxiao Gao、Rushi Qiang、Haitong Ma、Yizhou Zhao、Huijie Tang、Yuyang Zhang、Lening Li、Na Li、Bo Dai；机构未披露；cs.RO/cs.AI/cs.LG，v1：2026-12-08。
- **问题、创新与机制：** 具身 harness 常绑定任务、仿真与硬件时钟不齐、工具无法积累经验。Kinex 分为 ROS 2 `Device`、以 asyncio 常驻运行时及统一世界时钟编排的 `Execution`、渐进披露流程的 `Skill` 三层；`Code-as-Policy` 蒸馏零 LLM 任务程序，`Code-as-Skill` 蒸馏可跨任务/模型调用的库。
- **实验、价值与局限：** RoboDojo 零样本原语达 77.4%，较基线 API 成本低至 4.8×；Skill 后 79.8%。RoboCasa 从 41%→82%，真机平均墙钟时间低 32%、API 成本低 49%。这使经验能携带运行时与时钟契约复用；需独立复现、审计代码写入/ROS 权限及跨机器人安全边界。

## 交叉方向（SLAM／多智能体导航）

### [One-VIO: Intrinsics and Extrinsics Calibration-Free Learned Visual-Inertial Odometry for Any Lens](https://arxiv.org/abs/2612.12068)

- **作者／时间：** Luca Di Giammarino、Emanuele Giacomini 等；机构未披露；cs.CV/cs.RO，v1：2026-12-07。
- **问题、创新与机制：** 常规 VIO 假定相机内参与相机—IMU 外参已知。One-VIO 从两者均未知启动，以覆盖 180° 以上的统一未矫正相机模型跟踪；万余真实镜头校准学习的先验消解焦距—畸变歧义，陀螺仪先约束焦距，惯性后端再从 identity 估计旋转、杠杆臂和时偏。
- **实验、价值与局限：** 七个数据集上，有官方标定时多数精度与最佳系统相当；无标定时保留序列数超过最佳对手两倍，且仍属最准确一组。对长期部署很关键；但摘要未列 ATE/RPE、在线算力和动态场景结果，镜头先验的域外失配需验证。

### [FireNav: A Physics-Grounded Benchmark for Cooperative Multi-Agent Navigation in Dynamic Indoor Fire Environments](https://arxiv.org/abs/2612.12106)

- **作者／时间：** Shengding Liu、Bangguo Yu、Jie Ma、Ming Cao、Yi Zhu、Qiben Yan；机构未披露；cs.RO，v1：2026-12-07。
- **问题、创新与机制：** 静态单体导航基准不能覆盖火灾搜救的动态风险。FireWorld 从静态 3D 场景生成可配置火情，使用轻量物理启发危险传播并耦合多模态传感；FireNav 配套危险估计、感知与风险协同规划，以及 36 场景 1,623 个 ObjectNav/PersonNav episode。
- **实验、价值与局限：** 动态火情令普通导航 SR/SPL 下降 39.1%/31.2%；FireNav 平均提高 49.5%/31.6%，AHE/SHER 降 13.2%/11.2%，并在两台四足机器人上演示。其贡献是把暴露量纳入协同自治评价；火焰/烟雾模型、通信失效和真实消防法规仍非充分替代。

## 趋势总结

- 近期核心不是只加大策略，而是将**实时等待、程序可行性、安全约束、标定和危险暴露**外置成可测、可拒绝的中间接口。
- 数字孪生 rehearsal、去噪期 CBF 与自改进 Skill 展示“生成—验证—沉淀”闭环；价值成立的前提是权限、版本、物理模型和可回滚记录可审计。
- 长期自治的评测正在从平均成功率扩展到实时退化、无标定保持率、风险暴露和尾延迟；这些应与真实 ODD/真机样本一并报告。

## 来源与异常

- [arXiv Atom API](https://export.arxiv.org/api/query)；[Embodied AI Radar 2026-12-09 feed](https://hu-zlatan.github.io/embodied-ai-radar/feed/2026-12-09.html)。
- 12-10 UTC 尚无完整可索引批次；本期明确回溯 12-07--08 UTC，未将其表述为当日新稿。
