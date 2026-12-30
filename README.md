# leko-mall
LekoMall · 乐可商城 好物，好运，好生活。

多商家入驻的电商平台。商家管理自己的商品和订单，买家在统一商城里跨店浏览、按店付款，平台审核入驻和商品、处理争议并核对账单。

**当前进度**　v1.1 架构设计已完成，业务代码待开发。首版使用 Java 21、Spring Boot 模块化单体和 MySQL，数据链路按阶段接入。

## 先看一笔订单如何流转

![平台运营、商家与买家的业务分工](docs/figures/05-marketplace.png)

商家提交申请，平台通过后开通店铺。店主补齐基础配置、录入商品并送审。审核通过后由商家上架。买家下单付款，商家发货，买家收货或申请售后。系统根据实付、成功退款和费率快照核算商家应得。

## 设计文档

| 需要了解什么 | 从这里开始 |
| --- | --- |
| 完整设计稿 | [在线阅读](docs/LekoMall-设计说明.md)　[PDF 阅读版](docs/LekoMall-架构与开发设计.pdf)　[Word 编辑版](docs/LekoMall-架构与开发设计.docx) |
| 商家怎样开店和上架 | [商家入驻](docs/LekoMall-设计说明.md#p17)　[商品审核与禁售](docs/LekoMall-设计说明.md#p18) |
| 订单、履约与结算 | [按店下单](docs/LekoMall-设计说明.md#p19)　[发货与售后](docs/LekoMall-设计说明.md#p20)　[佣金与调账](docs/LekoMall-设计说明.md#p21) |
| 谁能修改哪些数据 | [模块依赖图](docs/figures/07-boundaries.png)　[数据归属与事务边界](docs/核心数据与事务边界.md) |
| 如何对接与恢复 | [HTTP 接口](contracts/http/README.md)　[事件契约](contracts/events/README.md)　[实时与离线对账](docs/figures/04-analytics.png) |
| 下一步开发什么 | [开发进度](docs/进度.md)　[业务验收](docs/LekoMall-设计说明.md#p24)　[样例说明](samples/README.md) |

![LekoMall 技术架构](docs/figures/01-architecture.png)

## 项目目录

| 目录 | 用途 |
| --- | --- |
| [server](server/) | Java 后端，按启动装配、基础平台、商品、交易和经营分析划分 |
| [web](web/) | 买家商城、商家工作台、平台运营和经营大屏 |
| [contracts](contracts/) | HTTP 接口与版本化事件定义 |
| [jobs](jobs/) | 模拟数据生成、采集、实时计算与离线数仓 |
| [deploy](deploy/) | 基础、实时和离线开发环境 |
| [docs](docs/) | 架构文档、设计图和开发进度 |
| [samples](samples/) | 可复算的模拟事件与预期结果 |

## 在新电脑上继续

在个人开发目录下执行以下命令。

```shell
git clone https://github.com/wangdongfan2026/leko-mall.git
cd leko-mall
```

克隆仓库后，在 Codex 中打开项目根目录，先读设计稿第 16 页了解业务，再按第 2 页和开发进度开始。准备好开始时，可以将下面这段话发给 Codex。

> 请先阅读 docs/LekoMall-设计说明.md 和 docs/进度.md。检查本机环境，在当前 leko-mall 目录完成 M0，再做 M1。保留已有 JDK 和其他项目的配置。只用模拟数据，暂不连接真实支付、短信或云服务。每阶段给我启动和停止方法、实际测试结果、失败原因及代码阅读顺序。完成双租户隔离测试后，先带我走一遍请求链路。

用 [模拟事件](samples/events.csv) 和 [预期结果](samples/expected.csv) 验证交易和统计口径。商家 A 收款 1,000 元，重复收到同一支付事件，再退差价 300 元，净成交额应为 700 元。商家 B 的交易额应保持为零。


[结算样例](samples/settlement.csv)在同一笔交易上继续演示。示例佣金率为 5%，700 元净成交额对应 35 元佣金、665 元商家应得。如果结清后再退 100 元，下一期商家账单增加一条负 95 元调整。
