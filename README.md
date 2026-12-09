> 📊 **free trading signals — daily picks** · [daily picks](https://194-242-56-10.sslip.io/m/gh)

# binance-alpha-miner

A reinforcement-learning-based **Binance futures factor mining / backtesting** tool: it automatically searches for interpretable factor formulas over local Parquet K-line data (token sequences = features + operators, executed by StackVM), with command-line training/backtesting and an optional Web console.

In addition to standard OHLCV, it is purpose-built to work with Binance futures **alternative data** (open interest, funding rate, long/short ratio, taker buy/sell ratio, CVD), turning them into factors that can enter the formula search space.

[![License: AGPL v3](https://img.shields.io/badge/License-AGPL%20v3-blue.svg)](LICENSE)

> **Origin and license**: This project is a derivative work built on top of an open-source factor-mining project licensed under **AGPL-3.0**, and continues to be released under the same license in accordance with AGPL-3.0. During this development we **removed a piece of code from the original project that read login credentials from other software on the local machine**, and added Binance data support. See [SECURITY_CHANGES.md](SECURITY_CHANGES.md) for details.

---

## Installation

```bash
python -m pip install -r requirements.txt
# 本地 Parquet 训练/回测无需 MT5/A股/TradingView 等可选依赖；如需实时数据源再装：
# python -m pip install -r requirements-optional.txt
```

Core dependencies: `torch / pandas / pyarrow / numpy / loguru / python-dotenv`.

---

## Data format

The loader `data_pipeline/parquet_manager.py` adapts automatically to common K-line Parquet files:

| Item | Description |
|---|---|
| **Time column** | Auto-detects `ts / time / timestamp / open_time / datetime`, and normalizes milliseconds/seconds automatically |
| **Required columns** | `open / high / low / close` (if the volume column `volume/tick_volume` is missing, it is set to 0) |
| **File names** | Supports `BTCUSDT.parquet` without a timeframe suffix (**no renaming required**); the timeframe is inferred automatically (see below) |
| **Bad candles** | Rows with missing OHLC (data gaps/halts) are dropped automatically, so NaN returns don't drag down training |
| **Alternative columns** | Any of the columns below that are present are read in and turned into the corresponding factors; if missing, those factors are constantly 0 (no error, and older data keeps working) |

**Automatic timeframe inference (works the same in the Web and CLI, no need to rename your data)**, in order of priority:
1. An explicit `--timeframe 5m` (CLI only);
2. The `{symbol}_{timeframe}.parquet` filename suffix (e.g. `BTCUSDT_5m.parquet`);
3. A timeframe token in the parent directory name (e.g. `D:\币安币种数据_1m\BTCUSDT.parquet` → 1m);
4. `Config.DEFAULT_TIMEFRAME` (environment variable `KLINE_DEFAULT_TIMEFRAME`, default `5m`).

> So `D:\币安币种数据\BTCUSDT.parquet` is treated as 5m automatically and `D:\币安币种数据_1m\BTCUSDT.parquet` as 1m, **with not a single byte of your main data changed**.

Alternative data columns that are auto-detected:
`quote_vol, oi, oi_value, topls_pos, topls_acc, global_acc, taker_bs, funding_rate,
taker_buy_vol, taker_buy_quote_vol, count, cvd_delta_15s/1s/500ms`.

---

## New alternative-data factors (12, category `crypto_alt`)

Added on top of the original 65 price/volume factors (vocabulary = 77 features + 62 operators = 139 tokens).
**On data that only has OHLCV, these factors are constantly 0 and get pruned by the evaluator as constant columns, so the pure price/volume pipeline is unaffected.**

| Factor | Meaning | Factor | Meaning |
|---|---|---|---|
| `FUNDING_Z` / `FUNDING_MOM` | funding rate level / momentum | `TOPLS_POS` / `TOPLS_ACC` | top-trader positions / account long-short ratio |
| `OI_CHG` | open interest change rate | `GLOBAL_ACC` | global account long-short ratio (retail sentiment) |
| `OI_PRICE_DIV` | price/open-interest divergence | `SMART_DUMB_DIV` | top traders vs global divergence (smart money) |
| `TAKER_IMBALANCE` | taker buy/sell imbalance | `QUOTE_VOL_SURGE` | quote volume surge |
| `TAKER_BUY_FRAC` | taker buy volume share | `CVD_IMBALANCE` | CVD order-flow imbalance |

All factors are normalized with **causal rolling robust standardization** (each t uses only `[t-w+1..t]`, with no lookahead leakage).

---

## Usage

### Training

```bash
python train_binance.py --data-file "D:\币安币种数据\BTCUSDT.parquet" --timeframe 5m --from-scratch
```

- `--timeframe 5m` (required when the filename has no timeframe suffix)
- `--max-bars 60000`: use only the most recent N bars (a full 5m dataset has hundreds of thousands of bars, so start by getting things working on a recent window)
- `--steps 3000`: override the number of training steps (default 9000)
- `--reward-mode standard`: the default; `ftmo`/`forex` are forex-specific

Output: `strategies/best_{symbol}.json` (formula tokens, human-readable formula, validation score, vocabulary version).

### Backtesting

```bash
python backtest_binance.py --strategy strategies\best_BTCUSDT.json \
    --data-file "D:\币安币种数据\BTCUSDT.parquet" --timeframe 5m \
    --cost 0.0005 --slippage 0.0002 --split 0.7
```

- **Costs default to Binance USDT-M futures**: 5bp fee per side + 2bp slippage.
- `--split 0.7`: the first 70% is in-sample / the last 30% is out-of-sample; it directly prints the Sharpe change of out-of-sample vs in-sample so you can **spot overfitting at a glance**.
- Metrics: total return, annualized return, Sharpe, Sortino, Calmar, max drawdown, time in market, turnover, per-bar win rate.

The signal convention matches training: `position = tanh(factor)`, and `|position| < 0.05` counts as flat.

### Web console (optional)

```bash
python run_
[GNU AGPL-3.0](LICENSE)。修改、分发或通过网络提供服务时须以相同许可公开对应源代码。


---

**📡 free trading signals — daily picks** → https://194-242-56-10.sslip.io/m/gh
