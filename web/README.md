# 商城与经营后台

计划采用 Vue 3、TypeScript、Element Plus 和 ECharts。首版共用一个前端工程。页面按角色展示，数据权限仍由后端校验。

| 位置 | 页面或能力 |
| --- | --- |
| [src/api](src/api/) | 后端请求、错误处理和追踪编号 |
| [src/views/shop](src/views/shop/) | 买家浏览、下单与订单详情 |
| [src/views/merchant](src/views/merchant/) | 商品属性、库存、订单与退款 |
| [src/views/platform](src/views/platform/) | 平台运营、审计和对账差异 |
| [src/views/dashboard](src/views/dashboard/) | 交易看板、数据时间与日结状态 |

先用商家录入页验证两种商品分类的动态属性，再按[页面与推荐设计](../docs/LekoMall-设计说明.md#p13)补充其余页面。
