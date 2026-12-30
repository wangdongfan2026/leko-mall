# leko-mall
LekoMall · 乐可商城 好物，好运，好生活。

多租户电商 SaaS 学习项目。从两家店的商品、订单与库存开始，逐步完成实时看板、离线对账和商品推荐。

## 设计文档

- [在线阅读架构与开发设计](docs/LekoMall-设计说明.md)
- [PDF 阅读版](docs/LekoMall-架构与开发设计.pdf) 和 [Word 可编辑版](docs/LekoMall-架构与开发设计.docx)
- [数据关系图](docs/figures/02-relations.png)、[订单状态图](docs/figures/03-state.png)、[实时与离线对账图](docs/figures/04-analytics.png)
- [开发进度](docs/进度.md) 和 [模拟数据说明](samples/README.md)

![LekoMall 目标架构](docs/figures/01-architecture.png)

## 在新电脑上继续

克隆仓库后，在 Codex 中打开项目根目录，先读设计稿第 2 页和开发进度。当前尚未搭建运行环境或实现业务功能。准备好开始时，可以将下面这段话发给 Codex。

> 请先阅读 docs/LekoMall-设计说明.md 和 docs/进度.md。检查本机环境，在当前 leko-mall 目录完成 M0，再做 M1。保留已有 JDK 和其他项目的配置。只用模拟数据，暂不连接真实支付、短信或云服务。每阶段给我启动和停止方法、实际测试结果、失败原因及代码阅读顺序。完成双租户隔离测试后，先带我走一遍请求链路。

用 [模拟事件](samples/events.csv) 和 [预期结果](samples/expected.csv) 验证交易和统计口径。商家 A 收款 1,000 元，重复收到同一支付事件，再退差价 300 元，净成交额应为 700 元。商家 B 的交易额应保持为零。
