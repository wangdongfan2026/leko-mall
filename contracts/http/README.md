# 三端 HTTP 契约草案

对应[设计说明第 8 页](../../docs/LekoMall-设计说明.md#p08)与[第 23 页](../../docs/LekoMall-设计说明.md#p23)。以下是设计约定，尚无可调用的服务。所有路径相对 `/api/v1`。

## 谁能读什么

| 使用方 | 可信身份与授权 | 可访问范围 |
| --- | --- | --- |
| 游客与买家 | 公开商品可匿名读取。下单时由会话确定买家 | 公开商品可跨店。购物车、收货地址、订单和评价按本人过滤 |
| 入驻申请人 | 平台账号，尚无店铺身份 | 仅本人申请与退回意见。审批通过后刷新会话并选择新店 |
| 商家员工 | 从会话解析当前店铺，再校验有效成员关系和岗位权限 | 仅本店商品、履约、售后或结算，按岗位授权。店主才能管理成员 |
| 平台人员 | 按审核、治理、客服、财务分别授权 | 入驻和商品审核、违规限制、争议裁决、模拟结算各自独立。跨店明细要有操作原因和审计 |
| 内部任务 | 显式任务身份、来源记录、目标租户 | 关单、退款执行、出账。客户端不能伪装成内部任务 |

- 平台账号与租户不绑定死。切店后重新加载权限，清空旧店查询缓存。请求中的店铺号不能授予访问权。
- 列表、批量查询、导出和单条详情使用同一授权范围。买家搜索仅返回商品公开字段，禁止透出成本、店主联系方式和原始库存流水。
- 所有金额使用整数分。时间使用 UTC，统计日按北京时间。业务编号作为字符串传输。所有响应带 `traceId`，错误另带稳定的 `code` 与可读原因。
- 业务写请求使用 `Idempotency-Key`。唯一范围是身份、操作、作用域和请求键。作用域可为申请账号、买家、店铺或平台资源。校验身份和权限后查重，同键同内容返回首次结果，同键不同内容返回 409。资源版本与数据库唯一键仍需检查。

## M1 入驻与成员

| 方法与路径 | 关键输入 | 结果与限制 |
| --- | --- | --- |
| POST /auth/login、GET /me | 本地登录凭据，后续从会话识别 | 账号、可选店铺、当前身份与权限。初始身份无店铺也能申请 |
| POST /merchant-applications | subjectRef、shopName、categoryIds、materialRefs、可选前一驳回版本 | 申请号和待审版本。重提保留原意见，不覆盖旧申请快照 |
| GET /merchant-applications/{id} | 申请号 | 本人或平台授权审核员查看，附件引用临时授权 |
| POST /platform/applications/{id}/decisions | expectedVersion、decision、reason | 驳回写明原因。通过时一次性开通主体、租户、筹备店和店主，禁止自审 |
| PUT /shops/{id}/operation | expectedVersion、营业或暂停、发退货配置 | 店主操作。平台冻结时不能恢复营业 |
| PUT /platform/shops/{id}/restriction | expectedVersion、冻结或解除、原因 | 平台控制。冻结阻止新交易，记录关闭待支付订单的任务 |
| POST /me/active-shop | shopId | 先验证成员关系，再颁发新的店铺上下文。旧上下文失效 |

## M2 商品发布

| 方法与路径 | 关键输入 | 结果与限制 |
| --- | --- | --- |
| GET /categories/{id}/attributes | 类目、当前店铺 | 当前标准属性、允许的扩展字段及定义版本 |
| POST /products、POST /products/{id}/revisions | 类目、属性版本、销售规格、图片引用 | 保存草稿。修改在售商品时不改变线上版本 |
| POST /products/{id}/reviews | revisionId、expectedVersion | 送审指定版本，同一商品最多一份待审稿 |
| POST /platform/reviews/{id}/decisions | revisionId、expectedVersion、decision、reason | 决定只对该次审核生效。通过不自动上架 |
| PUT /products/{id}/listing | revisionId、saleStatus、expectedVersion | 商家上架或下架。校验店铺、类目和禁售状态，原子切换发布指针 |
| PUT /platform/products/{id}/restriction | restricted、reason、expectedVersion | 禁售同时下架，解禁后需商家重新发布 |
| POST /stock/adjustments | skuId、deltaQty、reason、requestNo | 按店和请求号去重，调整后现存量不能小于预占量 |
| GET /products | 可选店铺、类目、关键词、游标 | 默认跨店搜索公开在售商品。缺货显示售罄，店铺暂停和平台禁售均不可见 |

## M3 与 M4a 购物车、订单和支付

| 方法与路径 | 输入与处理 |
| --- | --- |
| PUT /cart/lines/{skuId}、GET /cart | SKU 内部号全局唯一。服务端反查店铺，数量为绝对值。按店返回小计和失效原因 |
| POST /checkout/quotes | 仅一个店铺的选中行、数量及地址引用。返回报价号、有效期、行版本和价格版本。报价不锁库存 |
| POST /orders | 报价号、选中行、数量、价格版本与地址引用。重查商品和库存，重算总额。成功返回订单号、应付分和到期时间 |
| GET /orders/{no}、POST /orders/{no}/cancel | 买家只查本人。未支付时可取消，锁单后释放预占。支付成功后走售后 |
| POST /orders/{no}/mock-pay | 仅本地学习环境。模拟流水号与支付金额必须匹配店铺、订单和币种。重复回调只返回原结果 |
| GET /metrics/overview | 起止时间左闭右开，返回统计版本、数据截止时间和延迟状态。无权查询平台汇总的角色不能省略店铺过滤 |

若业务范围为跨店购物车，结算按钮仍按店铺分别展示。混合店铺请求返回 `MIXED_SHOPS`，不创建任何订单。某一店提交失败不能撤销另一店已成功的提交。

## M4b 履约和售后

| 方法与路径 | 关键校验与结果 |
| --- | --- |
| POST /orders/{no}/shipments | 本店履约员提交承运商、模拟运单号和版本。校验已付款、未发货、没有阻断发货的售后或治理工单 |
| POST /orders/{no}/receipt | 仅买家本人可对已发货订单签收。首次签收固定时间，重复提交不能延长等待期 |
| POST /orders/{no}/after-sales | 类型、行号、数量、金额和原因。一次只允许一份进行中申请，保留可退额度 |
| POST /after-sales/{id}/decisions | 商家批准买家申请或驳回并解释。商家提议的退差价由买家确认，争议转平台处理 |
| POST /after-sales/{id}/returns | 退货已批准后买家填寄回单号。未发货全退和仅退差价跳过此步 |
| POST /after-sales/{id}/inspections | 本店验收，记录合格、残次和拒收数量。仅合格数量恢复可售库存，重复验收不重复入库 |
| POST /platform/after-sales/{id}/decisions | 平台客服以工单、版本、处理结论和原因裁决。逾期退款须关联例外工单 |
| POST /payments/{no}/refunds | 内部操作契约，单体内直接调用，不开放公网路由。用核准售后单反查金额和原支付号，复用退款号 |
| POST /orders/{no}/reviews | 仅本人已收货订单行可评价。按买家、订单行唯一，展示时移除个人信息 |

## M4c 模拟结算

| 方法与路径 | 关键校验与结果 |
| --- | --- |
| POST /platform/statements | 平台财务指定店铺、币种、账期和截止点，锁定可结明细并返回对账结果 |
| GET /statements/{no} | 本店财务或授权平台财务查看明细、版本、调整与来源流水 |
| POST /platform/statements/{no}/mock-settle | 校验锁定版、订单资金版本和未结售后。成功只产生一条模拟结清记录，不调用银行 |

## 客户端遇到异常怎样处理

| 状态 | 示例错误码 | 后续动作 |
| --- | --- | --- |
| 400 | INVALID_QUANTITY、MIXED_SHOPS | 修正数量，按店分组 |
| 401 / 403 | LOGIN_REQUIRED、ACTION_FORBIDDEN | 登录或重新选择已授权身份 |
| 404 | RESOURCE_NOT_FOUND | 资源不存在或跨店不可见，不返回他店详情 |
| 409 | STALE_VERSION、PRICE_CHANGED、OUT_OF_STOCK、IDEMPOTENCY_CONFLICT | 重新读取资源，改价需再次确认。内容变化改用新请求键 |
| 409 | SALE_BLOCKED、SHIPMENT_BLOCKED、STATEMENT_STALE | 停止当前动作，按最新治理、售后或账单状态处理 |
| 超时 | 结果未知 | 查询原交易或带同一请求键重试，禁止直接新建第二次支付、退款和结算 |
