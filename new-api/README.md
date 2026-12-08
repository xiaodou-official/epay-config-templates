# New API · 易支付配置

AI API 充值系统，原生带易支付通道（建单走 `POST submit.php` 表单，`device=pc`）。

## 填什么

| 配置项 | 填什么 |
| --- | --- |
| 支付网关 | 卖家后台「易支付接口配置」给出的网关基址 |
| 商家 ID（pid） | 后台生成的商户编号 |
| 商户密钥 | 后台生成的共享密钥 |
| **ServerAddress** | **必须是 https 公网地址** |

## 为什么 ServerAddress 是生死线

New API 用 `ServerAddress` 拼接 `notify_url` 与 `return_url`：它填的是 `http://localhost` 或内网地址时，网关根本回不来——症状是**订单创建成功但永远没有回调、卡在未支付**，而签名本身没有任何问题。

## 验证状态与边界

- 已做源码级核对＋本地验证通过（2026-10-22）；
- 上线前用**一笔小额真实订单**跑通下单、通知、查单三项，再切生产流量；
- 本说明与任何上游系统不构成官方合作；资金由持牌支付公司结算进你自己的结算账户。

## 相关

- [Sub2API / New API 接入指南](https://xdfair.cn/guides/sub2api-newapi/)（两个系统的建单入口、查单形态与 ServerAddress 要求）
- [易支付协议兼容总览](https://xdfair.cn/compatibility/epay/) · [签名校验工具](https://xdfair.cn/tools/epay-sign/)
