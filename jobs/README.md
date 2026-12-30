# 数据作业

从 [7 条样例输入](../samples/events.csv) 开始验证同一笔交易完整的计算过程。独立开发时向测试主题回放样例。与订单系统联调时，切换为采集本地事件表的变更，避免两条链路重复发布。

| 目录 | 计划任务 | 结果 |
| --- | --- | --- |
| [generator](generator/) | 生成和回放模拟订单、访问与异常事件 | 固定批次的可复现输入 |
| [collector](collector/) | Flink CDC 采集、Kafka 投递和原始事件归档 | 可追溯的交易与行为记录 |
| [realtime](realtime/) | Flink 按事件时间去重、开窗和聚合 | ClickHouse 分钟快照及访客、销量统计 |
| [offline](offline/) | Spark SQL 分层建模、日结和补算 | 日报和对账差异明细 |

[预期结果](../samples/expected.csv)中的金额单位是分。重复投递 P01 后，10001 店铺仍有一笔支付，退款后净成交为 70000 分。10002 店铺没有成交。
