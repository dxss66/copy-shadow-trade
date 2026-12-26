[简体中文](README.md) · **English**

# CopyShadow · Cross-exchange futures copy trading

Follow a Binance lead trader from your own OKX account. CopyShadow reads fills or position changes, applies the multiplier you set and sends orders to your exchange account to open, increase, reduce or close a position.

**[7-day trial guide](https://copyshadow.top/docs/quick-start) · [Desktop guide](docs/desktop.en.md) · [Editions and pricing](https://copyshadow.top/#pricing) · [Official support](https://t.me/CopyShadowOfficial)**

This repository contains product documentation and screenshots. CopyShadow is commercial Windows software. The GitHub ZIP contains the documentation and images only. Neither the desktop source code nor the installer is included.

## Check a trade before connecting an account

Suppose a lead trader with 10,000 USDT in equity opens a position worth 1,000 USDT. Your account has 300 USDT in equity. With a single lead trader, proportional sizing and a 2× multiplier, the estimated order size is

```text
300 ÷ 10,000 × 1,000 × 2 = 60 USDT
```

The 60 USDT figure measures estimated position value. Contract size, quantity precision and order minimums affect the executable quantity. The multiplier is for illustration only.

| Question | No sign-in or API key needed |
| --- | --- |
| How much would I copy with my own balance and multiplier? | [Position size calculator](https://copyshadow.top/copy-trading-calculator) |
| How much did a different fill price cost me? | [Slippage calculator](https://copyshadow.top/slippage-calculator) |
| Which account do I connect to copy a Binance trader on OKX? | [Setup and troubleshooting](https://copyshadow.top/blog/okx-follow-binance-trader) |
| Where is the public Binance portfolio ID? | [Find the ID with a screenshot](https://copyshadow.top/blog/binance-lead-id-guide) |

## Web trial or Windows desktop?

| | Web trial | Windows desktop |
| --- | --- | --- |
| Runs on | Cloud, managed in a browser | Your Windows computer, managed in a browser |
| Lead traders | Public Binance and OKX portfolios | Binance, OKX and Gate across [six data sources](docs/desktop.en.md) |
| Trading accounts | Binance, OKX or Gate | Binance, OKX, Gate, Bitget, HTX and WEEX |
| Capacity | One trading API and one lead trader | Multiple accounts and lead traders with independent multipliers |
| Pricing | Free for 7 days | One-time purchase, no profit sharing. Pro includes custom development support |

[See current prices and service terms](https://copyshadow.top/#pricing) · [Start a trial](https://copyshadow.top/register)

> **A free trial can place real orders when connected to a live account.** When the trial expires, new entries stop. You remain responsible for open positions. Futures trading can result in losses. Past performance does not guarantee future returns.

## Trace a copied trade

![CopyShadow desktop dashboard showing accounts, lead traders and positions](docs/panel.png)

1. **Signal** — Look for the entry or exit in the lead trader’s ledger. If it is missing, check the source, portfolio ID and task start time.
2. **Execution** — Check side, quantity and latency in the activity history. If no order was placed, look for a skip reason or an exchange response.
3. **Fill** — Reconcile your local ledger with exchange fills. For partial fills, compare volume-weighted average prices for the same trade.

[Signal without a fill](https://copyshadow.top/blog/signal-no-fill-reasons) · [Reconcile your ledger](https://copyshadow.top/blog/ledger-reconciliation-guide) · [Compare sizing modes](https://copyshadow.top/blog/follow-modes-explained)

## Safety and support

- On desktop, use listen-only mode to check signals. Before enabling execution, verify the account, trading environment, lead trader and multiplier. Stopping a task leaves existing positions open.
- Leave withdrawals disabled on trading API keys. Keep the desktop dashboard on a trusted network and off the public internet.
- For public questions, include the software version, exchange, signal source, time and a redacted error message. Keep keys, cookies, verification codes, license codes, raw logs and account screenshots private.

[Website](https://copyshadow.top/) · [Security](https://copyshadow.top/security) · [FAQ](https://copyshadow.top/faq) · Current Telegram support [@CopyShadowOfficial](https://t.me/CopyShadowOfficial)
