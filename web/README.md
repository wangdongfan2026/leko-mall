# 商城与经营后台

计划采用 Vue 3、TypeScript、Element Plus 和 ECharts。首版共用一个前端工程。页面按角色展示，数据权限仍由后端校验。

| 位置 | 页面或能力 |
| --- | --- |
| [src/api](src/api/) | 后端请求、错误处理和追踪编号 |
| [src/views/shop](src/views/shop/) | 统一商城、按店购物车、模拟支付、收货、售后与评价 |
| [src/views/merchant](src/views/merchant/) | 入驻申请、店铺设置、商品发布、发货、售后与核账 |
| [src/views/platform](src/views/platform/) | 入驻和商品审核、违规治理、争议、结算与审计 |
| [src/views/dashboard](src/views/dashboard/) | 交易看板、数据时间与日结状态 |

首个页面流程是商家提交申请、平台审核、店主开店。再用商品录入页验证两种商品分类的动态属性。后续按[页面与推荐设计](../docs/LekoMall-设计说明.md#p13)补充其余页面。


经营大屏是授权用户的数据视图，沿用商家或平台身份。买家跨店查看公开商品，商家切店后清空旧数据。权限和可见字段详见[三端接口约定](../contracts/http/README.md)。
