[Back to overview](../README.en.md) · [简体中文](desktop.md)

# CopyShadow for Windows

This guide covers the locally installed desktop edition. The [web trial](https://copyshadow.top/docs/quick-start) has a different set of supported exchanges and account limits.

## Signal source and trading account

To follow a Binance lead trader on OKX, **select Binance as the signal source and OKX as the trading account**. The portfolio ID identifies the signal. The trading API determines which account receives orders.

| Exchange | Desktop data source | What it tracks |
| --- | --- | --- |
| Binance | Public fills | Trades published by a lead portfolio |
| Binance | Lead positions via Cookie | Lead positions your signed-in account is authorized to view |
| Binance | My positions via Cookie | Positions in your own Binance copy portfolio |
| OKX | Public fills | A lead trader’s public trade history |
| OKX | Positions | Snapshots of a lead trader’s positions |
| Gate | Positions | Public futures portfolio position snapshots |

Desktop trading accounts can be on Binance, OKX, Gate, Bitget, HTX or WEEX. Contract availability and order quantities depend on the destination exchange and account permissions.

<details>
<summary>View the source selector from an earlier version, before Gate was added</summary>

![Earlier add-trader dialog showing the signal source and multiplier fields](sources.png)

</details>

**Fills or snapshots?** A fill records a trade. A snapshot describes positions at a particular time. CopyShadow compares successive snapshots to detect changes. The first snapshot establishes a baseline. An existing position is not a new entry signal.

**Why do timestamps differ?** A source publishes an update, CopyShadow detects it, an order is submitted and the exchange fills it. Each step has its own timestamp. Match the same trade across the signal, activity history and exchange fills. Latency on one trade does not predict the next.

## First session

1. **Prepare the computer.** Use 64-bit Windows 10 or 11. The reference setup is a dual-core CPU, 4 GB of RAM and at least 1 GB of available disk space. Ledgers and logs grow over time. Keep the computer awake and connected while copying.
2. **Open the local dashboard.** Start the installed application and open the address shown at startup. A phone on the same trusted network can display the dashboard while the computer runs the software. The local dashboard has no password by default.
3. **Add the trading account.** Verify the account and whether you selected a live or demo environment. Enter the matching API credentials. OKX also requires a passphrase. Leave withdrawals disabled. Never send credentials to support.
4. **Add the lead trader.** Check the source, portfolio ID and nickname. Set the multiplier for each account and lead trader independently. Check the destination account after copying settings.
5. **Verify reception.** Select listen-only mode and look for subsequent updates in the lead trader’s ledger. This checks signal reception only. It cannot verify trading permissions, executable quantities or fill prices.

## Four operating states

| State | Behavior |
| --- | --- |
| Running | Follows entries, increases, reductions and closes according to your settings. Live accounts can place real orders. |
| Close only | Follows reductions and closes without opening or increasing positions. |
| Listen only | Receives and records signals without placing copy orders. |
| Stopped | Stops following the lead trader. Existing positions remain open. |

Check whether a control applies to one lead trader or the entire group. **Stop all and close all positions are different actions.** Updates, shutdowns and network outages may interrupt local copying. Check outstanding orders and open positions on the exchange.

## From signal to fill

- **Sizing.** CopyShadow calculates order quantities from the chosen settings and handles contract units and supported symbols with numeric prefixes. Exchanges may reject orders because of quantity limits, available balance or account settings.
- **Duplicate detection.** Signal checks and sequential execution within each account reduce the risk of duplicate submissions. After a network issue, check exchange orders and fills before taking manual action.
- **Overlapping positions.** When two lead traders trade the same instrument, check each trader’s ledger before comparing the combined exchange position. Partial closes depend on each trader’s share.
- **Manual controls.** The dashboard supports closing individual positions, proportional adjustments, closing all positions and changing leverage. Editing a local ledger entry does not execute a trade on the exchange.
- **Analytics.** Compare returns, drawdown, win rate and contribution across time windows. Portfolio optimization and risk parity use historical data to evaluate multipliers. They cannot establish future returns.
- **Other options.** Eligible accounts can configure a Binance lead account API. The desktop client supports HTTP and SOCKS proxies. Exchange eligibility rules apply.

## Editions and support

Standard and Pro both include one local deployment and ongoing maintenance. Pro also covers up to 10 custom feature requests within the existing architecture, scheduled by complexity. Additional work is assessed separately. The one-time software fee excludes exchange fees, hardware and network costs. Check the current website price and confirm the scope with official support before purchase.

## Troubleshooting and backups

| Symptom | Where to look |
| --- | --- |
| Signal received but no order | Check the operating state, skip reason and exchange response. See [missing fills](https://copyshadow.top/blog/signal-no-fill-reasons). |
| Quantity or average price differs | Compare [ledger records](https://copyshadow.top/blog/ledger-reconciliation-guide) with exchange fills. |
| Two fills have different prices | Use the [slippage calculator](https://copyshadow.top/slippage-calculator) with average prices for the same trade and side. |
| The order is larger or smaller than expected | Check the [sizing mode](https://copyshadow.top/blog/follow-modes-explained). The [calculator](https://copyshadow.top/copy-trading-calculator) assumes one lead trader and proportional sizing. |

Desktop settings, account and lead-trader ledgers, logs and statistics live in the local data directory. Keep a complete backup before migration and restrict access to it. Never commit data directories, raw logs or screenshots containing credentials to a public repository.

[Editions and service terms](https://copyshadow.top/#pricing) · [Official support](https://t.me/CopyShadowOfficial)
