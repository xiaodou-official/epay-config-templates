# epay-config-templates · 易支付配置模板与排错

主流「易支付协议家族」系统的**逐字段配置模板＋常见失败排错**：独角数卡、New API、Sub2API、done-hub、GPT-WEB-JAVA、orion-key。每个系统一个目录：要填哪三个值、填到哪个字段、哪里最容易错。

> **口径**：各系统的验证状态＝**已做源码级核对＋本地验证通过**（2026-10-22，见[兼容总览](https://xdfair.cn/compatibility/epay/)）；**真实小额单跑通之前不写「已兼容」**——你上线前也请用一笔小额真实订单把下单、通知、查单三项跑通。本仓与任何上游系统不构成官方合作或官方认证；资金由持牌支付公司结算进商户自己的账户。

## 三个值（所有系统通用）

| 配置项 | 填什么 |
| --- | --- |
| 网关地址 | 卖家后台「易支付接口配置」页给出的地址 |
| 商家 ID（pid） | 后台生成的商户编号 |
| 商户密钥 | 后台生成的共享密钥；只填进你的系统配置 |

## 逐系统目录

| 目录 | 系统 | 最容易错的一处 |
| --- | --- | --- |
| [`dujiaoka/`](./dujiaoka/) | 独角数卡（独角兽发卡） | 网关要填**完整地址含 `/submit.php`** |
| [`new-api/`](./new-api/) | New API | `ServerAddress` 必须是 https 公网地址（它用它拼回调地址） |
| [`sub2api/`](./sub2api/) | Sub2API | 主动查单走 `POST api.php`，参数可同时放查询串与表单体 |
| [`done-hub/`](./done-hub/) | done-hub | `pay_domain` 填网关基址；`notify_domain` 必须 https；**不主动查单** |
| [`gpt-web-java/`](./gpt-web-java/) | GPT-WEB-JAVA | `submitUrl`/`apiUrl` 都要填**完整端点 URL** |
| [`orion-key/`](./orion-key/) | orion-key | 回执用大写 `SUCCESS`（平台侧已按大小写不敏感处理） |

## 排错三步（签名算不通时）

1. **先对签名串**：把参数、密钥放进[易支付签名校验工具](https://xdfair.cn/tools/epay-sign/)在浏览器里本地算一遍（零联网、不保存密钥）；对得上签名串再谈其他。
2. **查三处死法**：键名排序不是 ASCII 升序 / `sign_type` 或空值混进了签名串 / 签名串和密钥之间多了分隔符。完整规则见[协议文档](https://xdfair.cn/docs/epay-compat/)或任一语言 SDK 的 README（[`epay-sdk-nodejs`](https://github.com/xiaodou-official/epay-sdk-nodejs) / [`-python`](https://github.com/xiaodou-official/epay-sdk-python) / [`-java`](https://github.com/xiaodou-official/epay-sdk-java) / [`-php`](https://github.com/xiaodou-official/epay-sdk-php)）。
3. **查参数约束**：金额两位小数（`1.10` ✓ / `1.000` ✗）、notify/return 必须 https、`type` 只能 `alipay` / `wxpay`。

## English

Field-by-field configuration templates and troubleshooting for mainstream systems in the MD5-signed "Epay" protocol family: Dujiaoka, New API, Sub2API, done-hub, GPT-WEB-JAVA, orion-key. Each directory covers the three values (gateway / pid / secret), where they go, and the most common failure per system. Verification status: source-level audit + local verification passed (2026-10-22); real-transaction wording is only upgraded after a verified small live order. See <https://xdfair.cn/compatibility/epay/> for the overview.

## License

MIT © 2026 宇智人工智能（深圳）有限公司
