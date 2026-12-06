# arXiv 自动驾驶、机器人与具身智能晨报｜2026-12-07

## 日期与证据口径

检索截至北京时间 2026-12-07 06:00。本期优先覆盖 **2026-12-04 UTC** 的新提交；若不足，应在 12-01 至 12-03 UTC 回溯并显式标注日期。实际执行中，`export.arxiv.org` API 在 20 秒请求窗口内超时，`arxiv.org` 搜索端点此前亦持续不可用，因而无法取得可逐篇核验的题目、作者、v1 日期、摘要和作者报告指标。

为避免把 [2026-12-03 UTC 已报道批次](../2026-12-05/arxiv.md)冒充新稿，或根据非原始搜索片段臆造作者、机构、机制和实验数字，本期**不刊列未经核验的 5–8 篇论文**。这是一项证据完整性限制，不代表这些方向没有新工作。

## 自动驾驶／移动自治

本轮无可核验新条目。恢复后优先筛查 `cs.RO`、`cs.AI`、`cs.CV`、`eess.SY` 中 autonomous driving、planning、perception、multi-agent driving 和 navigation，并以 arXiv 页面显示的 v1 日期为准。

## 机器人／具身智能

本轮无可核验新条目。恢复后优先筛查 robot learning、VLA、manipulation、humanoid、embodied AI 与 imitation/RL；每篇须补齐作者／机构、问题、方法结构、评测设置、作者报告数字及真机或仿真边界。

## 交叉方向（SLAM／3D／世界模型）

本轮无可核验新条目。后续补检将单列 SLAM、3D reconstruction、world model、长期记忆与多传感器定位，不能把检索故障解释为研究空白。

## 趋势总结与待办

- 没有新增原始论文证据，故不修改跨期技术判断。
- 下一次原始源恢复时，先补核 **2026-12-04 UTC**；若当日材料不足，再按日期倒序补 12-03 至 12-01，并显式标注回溯日期。
- 写入门槛：原始 arXiv 链接、v1 日期、作者／机构、摘要中能支持的机制与数字；摘要未披露的信息一律标为未披露。

## 检索入口与异常

- [arXiv API](https://export.arxiv.org/api/query?search_query=cat%3Acs.RO%20OR%20cat%3Acs.CV&start=0&max_results=100&sortBy=submittedDate&sortOrder=descending)：本轮请求在 20 秒后超时。
- [arXiv 高级检索](https://arxiv.org/search/advanced)：作为恢复后的逐篇复核入口。
