# 自动驾驶、机器人与开源趋势日报

## 最新一期｜2026-12-10

- [arXiv 独立报告](reports/2026-12-10/arxiv.md)
- [GitHub Trending 独立报告](reports/2026-12-10/github-trending.md)
- [分类趋势总结](CATEGORY_SUMMARY.md)

以下直接展示本期报告正文；独立链接保留作归档入口。

# arXiv 自动驾驶、机器人与具身智能晨报｜2026-12-10

## 日期与证据口径

检索截至北京时间 2026-12-10。最新可核验完整批次为 **2026-12-07--08 UTC**，并非当天投稿；逐篇以 arXiv Atom API v1 日期、作者、分类和摘要核验，机构未披露不推断，实验数字仅取摘要。

## 自动驾驶／移动自治

### [Glance to Update, One Pass to Decide: Real-Time Vision-Language-Action Models for Autonomous Driving](https://arxiv.org/abs/2612.12009)

- **作者／时间：** Arash Akbari、Nirav Savaliya、Vikrant Nagpure、Haruya Ishikawa、Yuki Kizumi、Yanzhi Wang、Nakul Agarwal；机构未披露；cs.RO/cs.AI/cs.CV/cs.LG，v1 2026-12-07。
- **问题／创新／机制：** `GlanceDrive` 以 delta token 压缩相机变化，在 Look、Glance、Hold 间选择；`One-Pass Decide` 单次前向评候选决策语。实时 AlpaSim 在推理延迟时按旧计划推进车辆。
- **实验／价值／局限：** 平均计算加速：Alpamayo 1.5 为 9.3--10.1×、FlashDrive 2.0--2.2×、Qwen-Drive-1.0 为 6.1--8.6×；4.5× 更低步延迟下保持相近离线闭环质量，实时下慢基线退化。须验证观察模式误选、极端事件与真车 p95 延迟。

## 机器人／具身智能

### [Rehearse, Then Act: Safe, Constrained Long-Horizon Manipulation with a Digital Twin](https://arxiv.org/abs/2612.12095)

- **作者／时间：** Jaeyoun Choi、H. M. Sabbir Ahmad、Mingxin Yu、Ruixiao Yang、Anjali Parashar、Chuchu Fan；机构未披露；cs.RO，v1 2026-12-07。
- **问题／创新／机制：** 数字孪生逐步 rehearsal VLM 程序，检查物体落点、后续可抓放与期限；拒绝时在并行副本以代价引导搜索替代序列。
- **实验／价值／局限：** 空间任务 13.3%→93.3%，时间任务按时成功 44.4%→94.4%；五个真机布局修复后均成功；SafeLIBERO 联合成功安全率 98.3%。孪生误差、遮挡、搜索预算及真机规模待扩展。

### [Safety-Aware Diffusion Policies via Denoising-Time CBF Filtering for Robotic Manipulation](https://arxiv.org/abs/2612.12245)

- **作者／时间：** Huayang Cui、Jianing Zhao、Ruijia Liu、Qifeng Yuan、Mingyang Feng、Xiang Yin；机构未披露；cs.RO，v1 2026-12-08。
- **问题／创新／机制：** 将 action chunk 在 diffusion 去噪中间步投影至离散 CBF 约束后回灌，短前缀执行并重规划，能绕开障碍而非只在输出端停车。
- **实验／价值／局限：** 300 次/方法试验中联合成功安全率 42.7%，较最佳受约束 diffusion 高 25.4 个百分点、较路径保持滤波高 32.4 个百分点；有 UR3 绕障展示。需检验 CBF 失配、感知延迟、接触任务。

### [Kinex: One Self-Improving Agent for Every Robot](https://arxiv.org/abs/2612.12448)

- **作者／时间：** Chenxiao Gao、Rushi Qiang、Haitong Ma、Yizhou Zhao、Huijie Tang、Yuyang Zhang、Lening Li、Na Li、Bo Dai；机构未披露；cs.RO/cs.AI/cs.LG，v1 2026-12-08。
- **问题／创新／机制：** ROS 2 `Device`、asyncio/统一世界时钟 `Execution`、渐进披露 `Skill` 三层；蒸馏无 LLM `Code-as-Policy` 和可复用 `Code-as-Skill`。
- **实验／价值／局限：** RoboDojo 零样本 77.4%、API 成本最多低 4.8×，Skill 后 79.8%；RoboCasa 41%→82%；真机墙钟低 32%、API 成本低 49%。应审计代码写入、ROS 权限和跨机器人安全。

## 交叉方向（SLAM／多智能体导航）

### [One-VIO: Intrinsics and Extrinsics Calibration-Free Learned Visual-Inertial Odometry for Any Lens](https://arxiv.org/abs/2612.12068)

- **作者／时间：** Luca Di Giammarino、Emanuele Giacomini 等；机构未披露；cs.CV/cs.RO，v1 2026-12-07。
- **问题／创新／机制：** 从未知内外参启动，统一模型覆盖 180° 以上镜头；万余镜头先验处理焦距/畸变，陀螺仪约束焦距，惯性后端估外参与时偏。
- **实验／价值／局限：** 七数据集上有标定时多数精度与最佳相当；无标定时保留序列超过最佳对手两倍。摘要未给 ATE/RPE、算力及动态场景证据。

### [FireNav: A Physics-Grounded Benchmark for Cooperative Multi-Agent Navigation in Dynamic Indoor Fire Environments](https://arxiv.org/abs/2612.12106)

- **作者／时间：** Shengding Liu、Bangguo Yu、Jie Ma、Ming Cao、Yi Zhu、Qiben Yan；机构未披露；cs.RO，v1 2026-12-07。
- **问题／创新／机制：** FireWorld 从静态 3D 场景构造可配置火情，耦合多模态传感；FireNav 提供危险估计、协同风险规划和 36 场景 1,623 episode。
- **实验／价值／局限：** 火情使普通导航 SR/SPL 降 39.1%/31.2%；方法使 SR/SPL 增 49.5%/31.6%，AHE/SHER 降 13.2%/11.2%，两台四足机器人演示。危险物理、通信失效与真实消防约束仍须验证。

## 趋势总结

- 实时等待、程序可行性、安全约束、标定和危险暴露正成为可测、可拒绝接口。
- rehearsal、CBF 和自改进 Skill 把生成—验证—沉淀连成闭环，物理模型、权限、版本与回滚须可审计。

# GitHub 开源趋势晨报｜2026-12-10

## 时间与证据口径

截至北京时间 2026-12-10。下列入榜、stars、日增取 **2026-12-09 UTC** 的[第三方 Trending 归档](https://github.com/jastfan/github-trending/blob/main/archives/2026-12/2026-12-09.md)，不是实时 API 计数；走红原因均为推断。

| 项目 | 快照 stars | 第三方日增 | 语言／类别 |
| --- | ---: | ---: | --- |
| [chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) | 62,565 | +577 | TypeScript／浏览器调试 MCP |
| [magnitude](https://github.com/magnitudedev/magnitude) | 13,964 | +1,585 | Rust／本地推理 |
| [hindsight](https://github.com/hindsightai/hindsight) | 66,931 | +1,563 | Python／Agent 记忆 |
| [ruflo](https://github.com/ruvnet/ruflo) | 83,619 | +470 | TypeScript／多 Agent harness |
| [context-mode](https://github.com/mksglu/context-mode) | 35,209 | +117 | JavaScript／上下文基础设施 |
| [unsloth](https://github.com/unslothai/unsloth) | 82,674 | +344 | Python／本地训练/运行 |

## 精选项目

### [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp)

- **确认信息：** 62,565 stars、+577，TypeScript，面向 coding agent 的 Chrome DevTools。
- **用途／推断／适合人群：** 面向前端/全栈的运行时、网络、页面调试；**推断**热度来自补齐执行闭环。生产 profile、调试端口、Cookie 和响应体必须隔离。

### [magnitudedev/magnitude](https://github.com/magnitudedev/magnitude)

- **确认信息：** 13,964 stars、+1,585，Rust，模型分布到 GPU、RAM、SSD 的消费设备本地推理。
- **用途／推断／适合人群：** 适合显存受限本地部署；**推断**增长反映分层推理需求。应测试换页 p95、SSD 缓存、权重许可与能耗。

### [hindsightai/hindsight](https://github.com/hindsightai/hindsight)

- **确认信息：** 66,931 stars、+1,563，Python；项目定位为可学习的 Agent Memory。
- **用途／推断／适合人群：** 长期任务与个性化 Agent；**推断**吸引力在于记忆随反馈演化。写入来源、删除传播、ACL、污染隔离与离线评测是前置条件。

### [ruvnet/ruflo](https://github.com/ruvnet/ruflo)

- **确认信息：** 83,619 stars、+470，TypeScript；多主体协同、工作流、记忆及 coding-agent 集成 harness。
- **用途／推断／适合人群：** 多 Agent 编排实验；**推断**统一 harness 降低串接门槛。应设置预算、取消语义、工具 allowlist、审计日志。

### [mksglu/context-mode](https://github.com/mksglu/context-mode)

- **确认信息：** 35,209 stars、+117，JavaScript；sandbox/SQLite FTS5 将工具输出移出 Agent 上下文。
- **用途／推断／适合人群：** 适合有工具噪声/窗口限制的编码工作流；**推断**上下文成为昂贵共享资源。须验收检索遗漏、索引泄露、沙箱根和删除一致性。

### [unslothai/unsloth](https://github.com/unslothai/unsloth)

- **确认信息：** 82,674 stars、+344，Python；支持 GGUF、MLX 等格式的本地训练/运行 UI。
- **用途／推断／适合人群：** 面向本地训练、量化、推理研究者与独立开发者；**推断**模型选择及端侧运行仍受关注。核验权重许可、下载来源、驱动、遥测和复现实验配置。

## 技术趋势与社区偏好

- 热点贯穿 Agent 的执行证据（DevTools）—状态（memory/context）—编排（harness）。
- 本地推理正从“能跑”走向 GPU/RAM/SSD 分层；尾延迟、缓存留存和许可与性能同等重要。
- 热度不证明安全或生产采用；浏览器、文件、记忆和多 Agent 写入能力均先过最小权限与可撤销审计。

## 分类趋势、历史归档与内容标准

- [跨期分类总结](CATEGORY_SUMMARY.md)；[历史报告目录](reports/)。
- arXiv 仅写可核验版本、日期、机制与作者报告数字；GitHub 明确分离 Trending 快照和编辑推断。来源不可达时记录异常与待补检范围，绝不以旧稿冒充当天新稿。
