# arXiv 自动驾驶、机器人与具身智能晨报｜2026-12-08

## 日期与证据口径

检索截至北京时间 2026-12-08 06:00。周末后本应优先核验 **2026-12-04 UTC** 的新提交，并在不足时回溯 12-03 至 12-01。实际运行中，`export.arxiv.org` 在 8 秒连接窗口内超时；搜索索引亦未返回可逐篇核验、且未在 12-05 报告中出现的 v1 元数据。

因此本期不以搜索片段拼接论文，也不把 [12-03 UTC 已报道的七篇](../2026-12-05/arxiv.md)伪装成新稿。未能列出 5–8 篇不是研究为空，而是原始证据不可达；恢复后先补 12-04 UTC 并逐项核对 v1 日期、作者／机构、摘要方法与作者报告实验数值。

## 自动驾驶／移动自治

没有新增、可核验且未报道的论文。后续筛查将覆盖 autonomous/self-driving、planning、perception、multi-agent driving 与 navigation；只有原始摘要能支持时，才写入问题、结构、闭环指标与局限。

## 机器人／具身智能

没有新增、可核验且未报道的论文。恢复后优先 robot learning、VLA、manipulation、humanoid 与 embodied AI；真机／仿真边界、失败成本、时延和作者报告的数字将分开记录。

## 交叉方向（SLAM／3D／世界模型）

没有新增、可核验且未报道的论文。补检将单列 SLAM、3D reconstruction、world model、多传感器定位和长期记忆，不能把接口故障解释为技术空白。

## 趋势总结与待办

- 没有新的原始论文证据，因此不修改已有跨期判断。
- 下一轮先补核 **2026-12-04 UTC**，再按日期倒序补 12-03 至 12-01；旧稿会显式标为回溯，绝不重标为当日新稿。
- 写入门槛：可访问的 arXiv 原始链接、v1 日期、作者／机构、摘要支持的机制及实验数字；缺项一律标注“未披露”。

## 检索入口与异常

- [arXiv API](https://export.arxiv.org/api/query?search_query=cat%3Acs.RO%20OR%20cat%3Acs.CV&start=0&max_results=100&sortBy=submittedDate&sortOrder=descending)：本轮连接超时。
- [arXiv 高级检索](https://arxiv.org/search/advanced)：恢复后的逐篇复核入口。
