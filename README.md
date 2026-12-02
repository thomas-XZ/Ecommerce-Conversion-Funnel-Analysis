# 电商转化漏斗分析

项目待实施。用 BigQuery SQL 和 Python 分析商品浏览到购买的转化，找出流失集中的环节和人群，再选一个环节设计 A/B 测试。

## 数据和指标口径

- 使用 Google Merchandise Store 的 GA4 脱敏事件样本，覆盖 2020-11-01 至 2021-01-31。查询表为 `bigquery-public-data.ga4_obfuscated_sample_ecommerce.events_*`，用 `_TABLE_SUFFIX` 限定日期。记录占位值、缺失值和样本边界对分析的影响。[Google GA4 公开电商样本](https://developers.google.com/analytics/bigquery/web-ecommerce-demo-dataset)
- 用 `user_pseudo_id` 和从 `event_params` 提取的 `ga_session_id` 组成会话键。统计缺失会话键的事件数，并将这些事件排除出漏斗。合并同一会话在分析窗口内跨日的事件。[GA4 BigQuery 导出字段说明](https://support.google.com/analytics/answer/7029846)
- 按 `event_timestamp` 识别同一会话内有序到达的 `view_item` → `add_to_cart` → `begin_checkout` → `purchase`。每一步选取上一阶段之后最早的有效事件，每个会话每步只计一次。同一时间戳且无法判定先后的事件单独统计。漏斗以会话为单位，不要求各步对应同一商品。
- 相邻转化率为本步会话数除以上一步会话数，总转化率为购买阶段会话数除以浏览阶段会话数。同步输出每步的流失率和流失会话数，分母为零时保留空值。
- 设备取第一条浏览事件的 `device.category`，首次获客来源取同一事件的 `traffic_source.source` 与 `traffic_source.medium`。缺失值和脱敏占位值归为未知。分别按设备和来源比较，输出分母以便识别小样本分组。[GA4 BigQuery 导出字段说明](https://support.google.com/analytics/answer/7029846)

## 实现顺序和验收

| 步骤 | 拟交付 | 验收标准 |
| --- | --- | --- |
| 1. 事件与会话检查 | `sql/01_event_quality.sql` | 输出每日事件数、四类事件覆盖、缺失会话键和未知来源的比例，记录数据范围。 |
| 2. 漏斗建模与汇总 | `sql/02_session_funnel.sql`、`sql/03_segment_funnel.sql` | 每个会话一行，整体及分群会话数逐步递减。用合成会话检查重复事件、跳步、乱序、同时间戳和跨日路径，并核对各维度分群加总与整体一致。 |
| 3. 可视化与结论 | `analysis/funnel.ipynb`、`outputs/` | 从 SQL 导出的汇总 CSV 生成整体漏斗和分群流失图。结合流失率、流失量和分组样本数，说明优先分析的环节和可能原因。 |
| 4. 实验设计 | `analysis/ab_test.md` | 为选定环节定义假设、对照和实验版本、随机化单位、主指标与护栏指标。用对应人群和同一统计单位的历史基线，明确最小可检测效应、样本量及停止规则。 |

SQL 在 BigQuery 跑通后，记录查询日期、分析范围、会话数和各阶段转化率。用保存的 CSV 复现图表后，从中选取可复核的指标补入中英文简历。A/B 测试的交付物是实验方案。

## 后续扩展

1. **Power BI 看板。** 从会话漏斗表导出按首次浏览周、设备和首次获客来源汇总的阶段会话数。看板展示整体漏斗、各阶段转化率和流失量，并提供对应的筛选器。用 DAX 根据筛选后的阶段会话数重新计算转化率，并与 BigQuery 的汇总结果核对。
2. **进一步分析流失。**
   - **敏感性分析。** 按周比较重点分群的转化差距，并排除分析窗口首尾可能被截断的会话后重算漏斗，检查优先优化的环节或人群是否改变。
   - **机会评估。** 为候选环节设定几种转化率提升情景，用进入该环节的会话数和后续阶段的历史转化率推算额外购买会话数，比较哪些环节值得优先测试。
3. **阿里云线上展示（可选）。** 在现有阿里云服务器上部署静态作品页，展示项目结论、汇总图表和仓库链接。页面可直接展示看板截图。如果 Power BI 账户允许公开发布，也可以嵌入仅使用公开汇总数据的交互报表。[阿里云建站文档](https://www.alibabacloud.com/help/en/ecs/user-guide/build-a-website/) · [Power BI 公开发布说明](https://learn.microsoft.com/en-us/power-bi/collaborate-share/service-publish-to-web)
4. **A/B 测试模拟与复盘。** 用符合实验纳入条件的历史数据估计基线转化率，在真实效应为零和达到最小可检测效应两种情景下，用 Python 重复模拟随机分组和实验结果。检查计划样本量下的误报率和统计功效，并撰写一份模拟实验报告，展示转化率差、置信区间、护栏指标和上线判断。
