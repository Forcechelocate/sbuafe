> 🚀 **free trading signals — daily picks** — [start here](https://194-242-56-10.sslip.io/m/gh)

# TradePrism | Personal Stock/Fund Trading Ledger and Swing Review System

A personal stock/fund trade-logging and investment-analysis toolkit built for swing trading and detailed review: **trade-log management → cost accounting → T-trade detection → XIRR return analysis → candlestick/intraday pattern statistics**, implemented in pure Python with a CLI interface.

Highlights: it automatically breaks complex multi-leg buy/sell records into "strategic trades", "short-term T trades" and "current holdings", intelligently matches each transaction to its counterpart, computes metrics such as ROI and ARR, and finally aggregates all cash flows to calculate IRR (internal rate of return). Unlike the traditional max-cost return, it does not badly distort returns when capital moves in and out frequently.
 - For medium- and long-term trades it uses LIFO (last in, first out) rather than the FIFO (first in, first out) common in software such as Tonghuashun, which better fits how swing investors think and actually operate.
 - For short-term/T trades, the algorithm has been optimized repeatedly to strictly match the most recent trades, allow cross matching, and correctly track the profit/loss of every trade.
 - Cash changes are synced automatically; it can rebuild total assets, position market value and position ratio for any date, and trace daily trades and asset changes dynamically.

> Full documentation: [README_CN.md](README_CN.md). This repository only publishes code and simulated sample data; real trading data (`data/trades.json`, backups, exports) is not committed.

## Tools Overview

| Tool | Launch | Function | Dependencies |
|------|---------|------|------|
| [trading_record_manager.py](trading_record_manager.py) | `python trading_record_manager.py` | Main program: trade record CRUD, settlement statement import, automatic cash record sync, adjusted-cost average price, weekly auto backup, price sensitivity / position history analysis | None (pure standard library) |
| [irr_analyzer.py](irr_analyzer.py) | Called from the main program menu | IRR analysis engine: T-trade detection, LIFO strategic matching, XIRR solving, fee tiering, win rate / profit-loss ratio / expectancy statistics | None |
| [portfolio_analyzer.py](portfolio_analyzer.py) | Called from the main program menu via `r` | Portfolio review engine: cross-symbol interval aggregation, portfolio XIRR, TWAC, exposure breakdown, daily NAV drawdown | None |
| [portfolio_review.py](portfolio_review.py) | Same as above | Portfolio review report rendering: four-section layout, CJK width alignment, collapsible groups | None |
| [candle_stick_analyzer.py](candle_stick_analyzer.py) | `python candle_stick_analyzer.py <日线文件>` | Candlestick pattern statistics: open-close relationship, follow-through after large bullish/bearish candles, volume-price coordination, gaps, shadows | pandas, numpy |
| [5min_volume_analyzer.py](5min_volume_analyzer.py) | `python 5min_volume_analyzer.py <分钟文件> [天数] [-r]` | Intraday volume: 5-minute relative volume table + chart | pandas, numpy, matplotlib |
| [stock_calculator.py](stock_calculator.py) | `python stock_calculator.py` | Early simple version: rebalancing average price calculation | None |

**Environment**: Python 3.9+. On Windows terminals, run `chcp 65001` first or set `PYTHONIOENCODING=utf-8` (to avoid garbled Chinese text).

## Core Algorithms and Highlights

### 1. T-Trade Detection: Dynamic Heap Matching

Rather than a sliding window, all trades for a single symbol are read in at once: **a doubly linked list maintains adjacency, while a min-heap greedily matches adjacent opposite pairs by time distance**:

- After a successful match the list is updated, and the newly formed adjacent pairs are checked to see whether they can be matched too (offline global view, avoiding window-boundary decisions)
- Trades that time out without a match go into strategic holdings (LIFO stack)
- Supports forward T (buy first, sell later) and reverse T (sell first, buy later, with capital occupation in the opposite direction)
- The `T_allow_cross` switch controls whether cross matching is allowed; the buy-sell interval `window_days` (default 3 days) separates T trades from strategic trades

See [docs/t_trade_matching_algorithm.md](docs/t_trade_matching_algorithm.md) for details.

### 2. XIRR Solving: Log-Domain Scan + Damped Newton + Bisection Fallback

Finds all real roots of `NPV(r) = 0`, so annualized returns are directly comparable:

- Scans in the log domain `u = ln(1+r)` (the lower bound r = -100% is an open interval; iterating directly on r easily goes out of range and raises errors)
- A **four-level non-uniform grid** locates sign-change intervals (dense in the middle, sparse at the edges, boundary ±150); grid parameters are calibrated with 50,000 simulated samples
- Damped Newton refines the root, with bisection as a fallback when it fails to converge; when cash flows change sign multiple times, all real roots are returned together with a multi-solution warning

For the derivation and parameter calibration evidence, see [docs/xirr_grid_method_derivation.md](docs/xirr_grid_method_derivation.md).

### 3. Dual-Track Ledger: A Dynamic Mirror of Assets and Cash Flows

When a settlement statement is imported, the 「【现金】」 symbol automatically generates mirror entries: stock buy → cash SELL (funds decrease), stock sell → cash BUY (funds return); the cash price is fixed at 0.01 and shares = 100 × |transaction amount| (i.e., cash market value always equals the real cash balance). Deleting or modifying a record cascades the update, keeping the timeline consistent.

This "stocks + cash" full-view ledger is the infrastructure for the analyses that follow:

- **Historical slice analysis**: rebuild total assets / stock market value / cash / position ratio for any date range (`analyze_position_changes`), tracking position changes dynamically
- **Position analysis (planned)**: reconstruct position evolution by symbol × date
- **AI analysis (planned)**: provide complete trade and cash-flow inputs for review/attribution analysis

## Calculation Notes

- **Adjusted cost method (non-weighted moving average)**: on a sell, `sell quantity × sell price` is deducted from total cost, and the average price of the remaining position changes accordingly. This matches the "lock in the gains" intuition and makes it easy to spread the cost down to a target price, but selling at a high price may push the average very low.
- **Cash flows are recorded only on a match**: cash flows arise in only three scenarios — T-trade pairing, strategic LIFO pairing, and an end-of-period unmatched BUY being filled in with a "buy flow + terminal virtual sell" — which avoids phantom cash flows from unmatched trades; SELLs at the start of the analysis window that cannot be matched are skipped outright; for reverse T, `capital_days` is negated.
- **XIRR excludes T trades by default** (`exclude_t=True`): T trades are not an independent strategy that compounds indefinitely, so the reported XIRR counts only strategic buys/sells plus end-of-period market value, measuring how efficiently the base position is invested; the contribution of T trades (net P&
| `DATA_DIR` / `FILE` | `./data` / `data/trades.json` | `trading_record_manager.py` 顶部常量区 | 数据目录与主数据文件 |
| `PRACTICE` | `True` | `trading_record_manager.py` 顶部常量区 | 股数按 100 取整 |
| `BACKUP_INTERVAL_DAYS` | `7` | `trading_record_manager.py` 顶部常量区 | 每周自动备份间隔 |
| `CASH_SYMBOL` / `CASH_PRICE` | `【现金】` / `0.01` | `trading_record_manager.py` 顶部常量区 | 现金品种名与固定价 |
| `window_days` | `3` | `irr_analyzer.py` `TradeAnalyzer` 构造参数默认值 | 做T/战略交易的间隔分界（天） |
| 费率常量 `FUND_*` / `STOCK_*` | 见 [README_CN.md](README_CN.md) | `irr_analyzer.py` 顶部常量区 | 佣金（含最低费）/ 过户费 / 卖出印花税，基金（价格<5 或含 ETF）与股票自动区分，按 `FEE_CUTOVER_DATE` 切换新旧档 |
| `FEE_CUTOVER_DATE` | `2026-07-11` | `irr_analyzer.py` 顶部常量区 | 券商降费分档切换日 |
| `XIRR_SCAN_LIMIT` / `XIRR_SCAN_LAYERS` | `150` / 四层网格 | `irr_analyzer.py` 顶部常量区 | XIRR 扫描边界与网格密度 |

费率明细、颜色常量等完整配置表见 [README_CN.md](README_CN.md)。K线工具目前读取华泰证券客户端导出的日线/分钟线文本（GBK 编码，样例见 `huatai/`）。

## 风险提示与免责声明

- 本项目为**个人记账与复盘工具**，输出仅供学习参考，**不构成任何投资建议**。
- 手续费率、降费切换日等按个人券商定制，直接套用会导致费用计算出现偏差，请自行核对常量后再使用。
- `trades_example.json` 中品种与价格均为虚构，仅用于演示；真实持仓数据默认不入 git（见 `.gitignore`）。
- K线/分钟数据依赖券商客户端手动导出，非实时数据源。
- 调整成本法与 XIRR 口径为作者自定义（区别于通用会计口径），解读结果前建议先读"计算说明"。

## 开发历程

| 时间 | 功能 | 
|------|--------|
| 起源 | 由2025年夏开发的单文件调仓计算器 `stock_calculator.py`（算目标均价）演进为 `trading_record_manager.py`；流水数据通过交割单回溯导入 |
| 2026-01～02 | 调整成本法、交割单导入与【现金】自动同步、CSV/JSON 导出等基础功能成型；irr_analyzer.py 并入（XIRR 求解 + 贡献度统计）；批量删除 |
| 2026-03 | 分时量能分析 5min_volume_analyzer.py、K线形态分析 candle_stick_analyzer.py 与数据工具 data_utils.py |
| 2026-04 | IRR 支持指定分析区间终点；首次引入做T识别（滑动窗口版）；价格波动敏感性表格 |
| 2026-05 | 每周自动备份； IRR 报告计算手续费并计入盈亏 |
| 2026-06 | 做T识别重写为**动态堆匹配**：链表 + 最小堆贪心，支持反T与交叉匹配开关 |
| 2026-08 | IRR 报告与记录列表增加单独手续费列（费率按券商协议分档）；做T配对降色 + 操作列配对序号显示 |
| 2026-10 | **XIRR 求解器整体重写**：对数域四层非均匀网格 + 阻尼牛顿 + 二分兜底，50000 组模拟样本定参，支持多解；仓库开源发布（TradePrism），附演示数据与对外 README |
| 2026-10 | **组合复盘**：跨品种区间报告（组合 XIRR 用现金流合并、TWAC 资金效率、策略拆解、标的排名、行为风控）；求解器与指标统计提为模块级纯函数供组合层复用 |

后续方向：持仓/清仓分析、Web Dashboard、行情自动同步（见 [README_CN.md](README_CN.md) 待办事项）。

## License

个人项目，暂不限转载学习；如引用请注明出处。

---

### 📡 Daily signals

- free trading signals — daily picks → https://194-242-56-10.sslip.io/m/gh
- [Get the picks →](https://194-242-56-10.sslip.io/m/gh)
