# Sub2API · 易支付配置

AI 拼车/充值系统，原生易支付（主动查单）。

## 填什么

| 配置项 | 填什么 |
| --- | --- |
| 支付网关 | 卖家后台「易支付接口配置」给出的网关基址 |
| 商家 ID（pid） | 后台生成的商户编号 |
| 商户密钥 | 后台生成的共享密钥 |

## 主动查单形态（对账时用）

Sub2API 的查单走 `POST api.php`，**参数可以同时放查询串与表单体（同键同值镜像）**——两种位置都收，不用为参数放哪边排错：

```
POST {gateway}/api.php?act=order&pid=…&out_trade_no=…&sign_type=MD5&sign=…
Content-Type: application/x-www-form-urlencoded

act=order&pid=…&out_trade_no=…&sign_type=MD5&sign=…
```

## 验证状态与边界

- 已做源码级核对＋本地验证通过（2026-10-22）；
- 上线前用**一笔小额真实订单**跑通下单、通知、查单三项，再切生产流量；
- 本说明与任何上游系统不构成官方合作；资金由持牌支付公司结算进你自己的结算账户。

## 相关

- [Sub2API / New API 接入指南](https://xdfair.cn/guides/sub2api-newapi/)
- [易支付协议兼容总览](https://xdfair.cn/compatibility/epay/) · [签名校验工具](https://xdfair.cn/tools/epay-sign/)
