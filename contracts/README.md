# 接口与事件契约

- [http](http/) 放置 HTTP 接口描述、请求示例和通用错误定义。首版使用 `/api/v1` 前缀。
- [events](events/) 放置版本化交易与行为事件定义。主题分别为 `leko.trade.v1` 和 `leko.behavior.v1`。

字段变更时同步核对消费者、模拟输入和回放测试。事件的 schemaVersion 描述载荷版本，version 描述订单版本。当前草案见[接口与幂等约定](../docs/LekoMall-设计说明.md#p08)和[事件设计](../docs/LekoMall-设计说明.md#p09)。
