**简体中文** · [English](README.en.md)

# CopyShadow 跟单影 · 跨交易所合约跟单

带单员在币安交易，你用 OKX 账户跟单。CopyShadow 读取带单员的成交或仓位变化，按你设置的倍率换算数量，在你自己的交易所账户执行开仓、加仓、减仓和平仓。

**[7 天试用指南](https://copyshadow.top/zh/docs/quick-start)　·　[桌面版使用说明](docs/desktop.md)　·　[版本与价格](https://copyshadow.top/zh#pricing)　·　[联系官方客服](https://t.me/CopyShadowOfficial)**

本仓库提供产品说明和界面截图。桌面版是商业软件，源码和安装包不在仓库文件中。下载 GitHub 的 ZIP 只能获得文档和图片。

## 先试算一笔

带单员账户权益为 10,000 USDT，你的账户权益为 300 USDT。如果对方开仓 1,000 USDT，单人定比模式下设置 2 倍，对应的开仓名义金额是多少？

```text
300 ÷ 10,000 × 1,000 × 2 = 60 USDT
```

60 USDT 是估算的仓位价值。实际成交数量还取决于合约面值、数量精度和最小下单量。示例中的倍率仅用于演算。

| 想核对什么 | 无需登录或绑定 API |
| --- | --- |
| 换成自己的权益和倍率，一笔会跟多少？ | [跟单倍率计算器](https://copyshadow.top/zh/copy-trading-calculator) |
| 两边成交价不同，多付或少收了多少？ | [跟单滑点计算器](https://copyshadow.top/zh/slippage-calculator) |
| 信号来自币安，下单用 OKX，分别填什么？ | [跨交易所设置与排查](https://copyshadow.top/zh/blog/okx-follow-binance-trader) |
| 在哪里找币安公开项目 ID？ | [查看带地址栏截图的教程](https://copyshadow.top/zh/blog/binance-lead-id-guide) |

## 试用还是桌面版？

| | 网页试用 | Windows 桌面版 |
| --- | --- | --- |
| 运行地点 | 云端，浏览器管理 | 自己的 Windows 电脑，浏览器管理 |
| 信号来源 | 币安、OKX 的公开带单员 | 币安、OKX、Gate，详见[六种数据源](docs/desktop.md) |
| 下单账户 | 币安、OKX 或 Gate | 币安、OKX、Gate、Bitget、HTX、WEEX |
| 账户和带单员 | 1 个交易 API、1 位带单员 | 支持多账户、多带单员，倍率可分别设置 |
| 收费 | 免费 7 天 | 标准版、专业版均一次性买断，无盈利分成。专业版含定制开发支持 |

[查看官网当前价格和服务范围](https://copyshadow.top/zh#pricing) · [注册试用](https://copyshadow.top/zh/register)

> **免费试用也可以连接实盘。** 实盘会提交真实订单。试用到期后停止开新仓，已有仓位需要自己管理。合约交易可能造成损失，历史表现不保证未来收益。

## 一笔跟单，怎么对账？

![CopyShadow 桌面版管理面板，展示账户、带单员及仓位信息](docs/panel.png)

1. **查信号**　带单员账本里有没有这次开仓或平仓？如果没有，先核对数据源、项目 ID 和启动时间。
2. **查执行**　历史操作中查看方向、数量和延迟。没有下单时，查跳过原因和交易所返回信息。
3. **查成交**　用交易所实际成交记录核对本地账本。分批成交时，比较同一次操作的加权平均价格。

[有信号却没成交](https://copyshadow.top/zh/blog/signal-no-fill-reasons) · [账本核对指南](https://copyshadow.top/zh/blog/ledger-reconciliation-guide) · [跟单模式的区别](https://copyshadow.top/zh/blog/follow-modes-explained)

## 安全与支持

- 桌面版可以先用「只听」检查信号。切到「启动」前，核对账户、交易环境、带单员和倍率。停止跟单不会自动平掉已有仓位。
- 交易 API 不要开放提现权限。桌面面板默认面向可信内网，勿直接暴露到公网。
- 公开提问时只需描述软件版本、交易所、信号来源、操作时间和脱敏后的报错。请勿上传密钥、Cookie、验证码、授权码、完整日志或账户截图。

[官网](https://copyshadow.top/zh) · [安全说明](https://copyshadow.top/zh/security) · [常见问题](https://copyshadow.top/zh/faq) · 当前官方 Telegram [@CopyShadowOfficial](https://t.me/CopyShadowOfficial)
