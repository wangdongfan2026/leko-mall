# Java 后端

首版按模块组织为一个 Spring Boot 应用，Java 根包为 `com.leko.mall`。各模块使用 Maven 的 main 和 test 目录约定。构建文件、依赖、配置和迁移脚本将在 M0 及后续阶段补充。

| 目录 | 职责 | 第一次验证 |
| --- | --- | --- |
| [bootstrap](bootstrap/) | 启动、装配、配置和数据库迁移 | 空库初始化后重启，迁移记录保持稳定 |
| [platform](platform/) | 身份、入驻、店铺、权限和审计 | 管理员不能读取其他店铺的资源 |
| [catalog](catalog/) | 分类、动态属性、商品审核、发布和批量询价 | 两家店可用相同规格编码 |
| [trade](trade/) | 购物车、订单、库存、模拟支付、履约、售后和结算 | 验证库存预占、支付重复投递和部分退款 |
| [insight](insight/) | 经营指标与报表查询 | 对照 [预期结果](../samples/expected.csv) 检查每家店的读数 |

订单应用服务编排下单。库存预占、订单和本地事件放在同一事务中提交。作业从事件流读取交易事实，经营查询不回写交易状态。

参见[设计稿第 4 至 9 页](../docs/LekoMall-设计说明.md#p04)。

## 业务边界

保持现有 server 目录，后续按用例增加子包。商家入驻由 platform 负责，商品发布由 catalog 负责，trade 通过模块接口检查营业、类目和销售资格。履约、售后和模拟结算只维护自己的状态及明细。

[模块依赖图](../docs/figures/07-boundaries.png)　[核心数据与事务边界](../docs/核心数据与事务边界.md)　[交易状态与履约](../docs/figures/06-lifecycle.png)
