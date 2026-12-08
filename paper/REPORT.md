# Paper-trading report (B+C+A)

_Paper money for each strategy: simulated fills on real Delta market data; zero orders sent, no API keys used. Generated 2026-12-08 02:56 UTC._

| Strategy | Equity | P&L | P&L % | Days (G/R) | Max DD | Fees |
|---|---|---|---|---|---|---|
| `all_in_one` (B) | $100,731.96 | +$731.96 | +0.73% | 47 (20/21) | -0.41% | $82.17 |
| `credit_spread` (C) | $100,000.00 | +$0.00 | +0.00% | 5 (0/0) | +0.00% | $0.00 |
| `rwa_positional` (A) | $104,612.01 | +$4,612.01 | +4.61% | 46 (24/22) | -27.07% | $160.66 |

> Strategies trade *separate simulated accounts*; their numbers are independent (per-strategy equity, PnL, fees).

---
## Strategy B — `all_in_one`

_Initial equity $100,000.00. Start 2026-10-22._

Equity **$100,731.96** · P&L **+$731.96** (+0.73%) · trading days **47** (green 20 / red 21) · max drawdown **-0.41%** · fees $82.17

- Closed lots: 0
- Open unrealized PnL: **+$784.47**
- Open positions: `BTCUSD -62`, `ETHUSD +171`, `PAXGUSD -986`, `XAUTUSD -490`
_(Option P&L, when applicable, is an approximate Black-Scholes model.)_

### PnL calendar
### October 2026  — month +$93.60

| Mon | Tue | Wed | Thu | Fri | Sat | Sun |
|---|---|---|---|---|---|---|
|   |   |   | · | · |   |   |
| · | · | · | · | · |   |   |
| · | · | · | · | · |   |   |
| · | · | · | **22** 0.00 | **23** 0.00 | **24** 0.00 | **25** 0.00 |
| **26** 0.00 | **27** -$273.41 | **28** +$9.10 | **29** +$72.05 | **30** +$302.84 | **31** -$16.99 |   |

### November 2026  — month +$377.29

| Mon | Tue | Wed | Thu | Fri | Sat | Sun |
|---|---|---|---|---|---|---|
|   |   |   |   |   |   | **1** -$3.15 |
| **2** -$60.99 | **3** +$82.08 | **4** -$353.68 | **5** +$71.55 | **6** +$42.67 | **7** -$3.76 | **8** -$1.63 |
| **9** -$165.40 | **10** +$32.08 | **11** +$57.12 | **12** +$217.93 | **13** +$67.12 | **14** +$125.13 | **15** -$54.79 |
| **16** -$2.88 | **17** +$15.81 | **18** +$184.97 | **19** +$221.98 | **20** +$86.78 | **21** -$15.75 | **22** -$0.24 |
| **23** -$103.79 | **24** +$37.08 | **25** +$117.60 | **26** -$88.94 | **27** -$70.91 | **28** -$33.77 | **29** -$22.94 |
| **30** 0.00 |   |   |   |   |   |   |

### December 2026  — month +$261.07

| Mon | Tue | Wed | Thu | Fri | Sat | Sun |
|---|---|---|---|---|---|---|
|   | **1** +$98.64 | **2** -$57.54 | · | **4** +$316.17 | **5** -$61.63 | **6** -$31.55 |
| **7** +$27.16 | **8** -$30.18 | · | · | · |   |   |
| · | · | · | · | · |   |   |
| · | · | · | · | · |   |   |
| · | · | · | · |   |   |   |

_(UTC days. `**day** +$PnL` = recorded session day; `·` = weekday with
no session; weekends without data left blank. Future days left blank.)_

### Daily stats (last 30 recorded days)

| Date | Day PnL | Equity (MTM) | Cash | Unrealized | Trades | Fees | Sessions | Open positions |
|---|---|---|---|---|---|---|---|---|
| 2026-12-08 | -$30.18 | $100,731.96 | $99,947.49 | +$784.47 | 0 | $0.00 | 1 | BTCUSD-62, ETHUSD+171, PAXGUSD-986, XAUTUSD-490 |
| 2026-12-07 | +$27.16 | $100,762.13 | $99,947.49 | +$814.65 | 0 | $0.00 | 1 | BTCUSD-62, ETHUSD+171, PAXGUSD-986, XAUTUSD-490 |
| 2026-12-06 | -$31.55 | $100,734.97 | $99,947.49 | +$787.48 | 0 | $0.00 | 3 | BTCUSD-62, ETHUSD+171, PAXGUSD-986, XAUTUSD-490 |
| 2026-12-05 | -$61.63 | $100,766.52 | $99,947.49 | +$819.03 | 0 | $0.00 | 2 | BTCUSD-62, ETHUSD+171, PAXGUSD-986, XAUTUSD-490 |
| 2026-12-04 | +$316.17 | $100,828.15 | $99,947.49 | +$880.66 | 0 | $0.00 | 3 | BTCUSD-62, ETHUSD+171, PAXGUSD-986, XAUTUSD-490 |
| 2026-12-02 | -$57.54 | $100,511.98 | $99,947.49 | +$564.49 | 0 | $0.00 | 1 | BTCUSD-62, ETHUSD+171, PAXGUSD-986, XAUTUSD-490 |
| 2026-12-01 | +$98.64 | $100,569.52 | $99,947.49 | +$622.03 | 0 | $0.00 | 2 | BTCUSD-62, ETHUSD+171, PAXGUSD-986, XAUTUSD-490 |
| 2026-11-30 | +$0.00 | $100,470.89 | $99,947.49 | +$523.40 | 0 | $0.00 | 1 | BTCUSD-62, ETHUSD+171, PAXGUSD-986, XAUTUSD-490 |
| 2026-11-29 | -$22.94 | $100,470.89 | $99,947.49 | +$523.40 | 0 | $0.00 | 2 | BTCUSD-62, ETHUSD+171, PAXGUSD-986, XAUTUSD-490 |
| 2026-11-28 | -$33.77 | $100,493.83 | $99,947.49 | +$546.34 | 0 | $0.00 | 3 | BTCUSD-62, ETHUSD+171, PAXGUSD-986, XAUTUSD-490 |
| 2026-11-27 | -$70.91 | $100,527.60 | $99,947.49 | +$580.11 | 0 | $0.00 | 2 | BTCUSD-62, ETHUSD+171, PAXGUSD-986, XAUTUSD-490 |
| 2026-11-26 | -$88.94 | $100,598.51 | $99,947.49 | +$651.02 | 0 | $0.00 | 2 | BTCUSD-62, ETHUSD+171, PAXGUSD-986, XAUTUSD-490 |
| 2026-11-25 | +$117.60 | $100,687.45 | $99,947.49 | +$739.96 | 0 | $0.00 | 2 | BTCUSD-62, ETHUSD+171, PAXGUSD-986, XAUTUSD-490 |
| 2026-11-24 | +$37.08 | $100,569.84 | $99,947.49 | +$622.35 | 0 | $0.00 | 2 | BTCUSD-62, ETHUSD+171, PAXGUSD-986, XAUTUSD-490 |
| 2026-11-23 | -$103.79 | $100,532.77 | $99,947.49 | +$585.28 | 0 | $0.00 | 2 | BTCUSD-62, ETHUSD+171, PAXGUSD-986, XAUTUSD-490 |
| 2026-11-22 | -$0.24 | $100,636.56 | $99,947.49 | +$689.07 | 0 | $0.00 | 2 | BTCUSD-62, ETHUSD+171, PAXGUSD-986, XAUTUSD-490 |
| 2026-11-21 | -$15.75 | $100,636.80 | $99,947.49 | +$689.31 | 0 | $0.00 | 3 | BTCUSD-62, ETHUSD+171, PAXGUSD-986, XAUTUSD-490 |
| 2026-11-20 | +$86.78 | $100,652.55 | $99,947.49 | +$705.06 | 0 | $0.00 | 2 | BTCUSD-62, ETHUSD+171, PAXGUSD-986, XAUTUSD-490 |
| 2026-11-19 | +$221.98 | $100,565.77 | $99,947.49 | +$618.28 | 0 | $0.00 | 3 | BTCUSD-62, ETHUSD+171, PAXGUSD-986, XAUTUSD-490 |
| 2026-11-18 | +$184.97 | $100,343.79 | $99,947.49 | +$396.30 | 0 | $0.00 | 3 | BTCUSD-62, ETHUSD+171, PAXGUSD-986, XAUTUSD-490 |
| 2026-11-17 | +$15.81 | $100,158.82 | $99,947.49 | +$211.33 | 0 | $0.00 | 2 | BTCUSD-62, ETHUSD+171, PAXGUSD-986, XAUTUSD-490 |
| 2026-11-16 | -$2.88 | $100,143.01 | $99,947.49 | +$195.52 | 0 | $0.00 | 2 | BTCUSD-62, ETHUSD+171, PAXGUSD-986, XAUTUSD-490 |
| 2026-11-15 | -$54.79 | $100,145.89 | $99,947.49 | +$198.40 | 0 | $0.00 | 3 | BTCUSD-62, ETHUSD+171, PAXGUSD-986, XAUTUSD-490 |
| 2026-11-14 | +$125.13 | $100,200.68 | $99,947.49 | +$253.19 | 0 | $0.00 | 3 | BTCUSD-62, ETHUSD+171, PAXGUSD-986, XAUTUSD-490 |
| 2026-11-13 | +$67.12 | $100,075.54 | $99,947.49 | +$128.06 | 0 | $0.00 | 3 | BTCUSD-62, ETHUSD+171, PAXGUSD-986, XAUTUSD-490 |
| 2026-11-12 | +$217.93 | $100,008.42 | $99,947.49 | +$60.93 | 0 | $0.00 | 2 | BTCUSD-62, ETHUSD+171, PAXGUSD-986, XAUTUSD-490 |
| 2026-11-11 | +$57.12 | $99,790.49 | $99,947.49 | -$157.00 | 0 | $0.00 | 3 | BTCUSD-62, ETHUSD+171, PAXGUSD-986, XAUTUSD-490 |
| 2026-11-10 | +$32.08 | $99,733.37 | $99,947.49 | -$214.12 | 0 | $0.00 | 3 | BTCUSD-62, ETHUSD+171, PAXGUSD-986, XAUTUSD-490 |
| 2026-11-09 | -$165.40 | $99,701.29 | $99,947.49 | -$246.19 | 0 | $0.00 | 2 | BTCUSD-62, ETHUSD+171, PAXGUSD-986, XAUTUSD-490 |
| 2026-11-08 | -$1.63 | $99,866.69 | $99,947.49 | -$80.80 | 0 | $0.00 | 4 | BTCUSD-62, ETHUSD+171, PAXGUSD-986, XAUTUSD-490 |

_(Day PnL: closing equity vs previous recorded day close; MTM includes
 unrealized PnL of open positions. Trades = fills journaled that day.)_

### Trades (last 25 fills, newest first)

| Time (UTC) | Symbol | Side | Size | Price | Notional | Fee | Kind |
|---|---|---|---|---|---|---|---|
| 2026-10-27 14:47:22 | XAUTUSD | SELL | 490 | 3677.92 | $1,802.18 | $0.18 | `lotentry` |
| 2026-10-27 14:47:18 | PAXGUSD | SELL | 986 | 4052 | $3,995.27 | $0.40 | `lotentry` |
| 2026-10-27 14:47:15 | ETHUSD | BUY | 171 | 2328.45 | $3,981.65 | $1.99 | `lotentry` |
| 2026-10-27 14:47:14 | BTCUSD | SELL | 62 | 80227 | $4,974.07 | $2.49 | `lotentry` |
| 2026-10-27 07:30:07 | XAUTUSD | BUY | 488 | 4550 | $2,220.40 | $0.22 | `lotentry` |
| 2026-10-27 07:30:04 | PAXGUSD | SELL | 995 | 4014.75 | $3,994.68 | $0.40 | `lotentry` |
| 2026-10-27 07:30:00 | BTCUSD | SELL | 62 | 79699.5 | $4,941.37 | $2.47 | `lotentry` |
| 2026-10-27 07:23:51 | BTCUSD | BUY | 62 | 79673 | $4,939.73 | $2.47 | `deriskexit` |
| 2026-10-27 07:22:27 | PAXGUSD | BUY | 995 | 4018 | $3,997.91 | $0.40 | `deriskexit` |
| 2026-10-27 07:22:27 | XAUTUSD | SELL | 489 | 4087.16 | $1,998.62 | $0.20 | `deriskexit` |
| 2026-10-27 07:21:31 | XAUTUSD | BUY | 489 | 4360.47 | $2,132.27 | $0.21 | `lotentry` |
| 2026-10-27 07:21:27 | PAXGUSD | SELL | 995 | 4015.24 | $3,995.16 | $0.40 | `lotentry` |
| 2026-10-27 07:21:25 | ETHUSD | BUY | 173 | 2305.85 | $3,989.12 | $1.99 | `lotentry` |
| 2026-10-27 07:21:24 | BTCUSD | SELL | 62 | 79672 | $4,939.66 | $2.47 | `lotentry` |
| 2026-10-27 07:19:38 | ETHUSD | SELL | 173 | 2304.25 | $3,986.35 | $1.99 | `deriskexit` |
| 2026-10-27 07:18:13 | BTCUSD | BUY | 62 | 79668.5 | $4,939.45 | $2.47 | `deriskexit` |
| 2026-10-27 07:16:47 | PAXGUSD | BUY | 996 | 4015.09 | $3,999.03 | $0.40 | `deriskexit` |
| 2026-10-27 07:16:47 | XAUTUSD | SELL | 489 | 3763.35 | $1,840.28 | $0.18 | `deriskexit` |
| 2026-10-27 07:15:49 | XAUTUSD | BUY | 489 | 4085 | $1,997.57 | $0.20 | `lotentry` |
| 2026-10-27 07:15:44 | PAXGUSD | SELL | 996 | 4013.63 | $3,997.58 | $0.40 | `lotentry` |
| 2026-10-27 07:15:42 | ETHUSD | BUY | 173 | 2301.4 | $3,981.42 | $1.99 | `lotentry` |
| 2026-10-27 07:15:41 | BTCUSD | SELL | 62 | 79580.5 | $4,933.99 | $2.47 | `lotentry` |
| 2026-10-27 07:13:55 | ETHUSD | SELL | 173 | 2302.8 | $3,983.84 | $1.99 | `deriskexit` |
| 2026-10-27 07:12:30 | BTCUSD | BUY | 62 | 79595 | $4,934.89 | $2.47 | `deriskexit` |
| 2026-10-27 07:11:04 | PAXGUSD | BUY | 996 | 4013.37 | $3,997.32 | $0.40 | `deriskexit` |

_(All-time fills: **66** — showing the 25 most recent. Kind decoded from client_order_id.)_


## Strategy C — `credit_spread`

_Initial equity $100,000.00. Start 2026-10-23._

Equity **$100,000.00** · P&L **+$0.00** (+0.00%) · trading days **5** (green 0 / red 0) · max drawdown **+0.00%** · fees $0.00

- Closed lots: 0
- Open unrealized PnL: **+$0.00**
- Open positions: none
_(Option P&L, when applicable, is an approximate Black-Scholes model.)_

### PnL calendar
### October 2026

| Mon | Tue | Wed | Thu | Fri | Sat | Sun |
|---|---|---|---|---|---|---|
|   |   |   | · | · |   |   |
| · | · | · | · | · |   |   |
| · | · | · | · | · |   |   |
| · | · | · | · | **23** 0.00 | **24** 0.00 | **25** 0.00 |
| **26** 0.00 | **27** 0.00 | · | · | · |   |   |

_(UTC days. `**day** +$PnL` = recorded session day; `·` = weekday with
no session; weekends without data left blank. Future days left blank.)_

### Daily stats (last 30 recorded days)

| Date | Day PnL | Equity (MTM) | Cash | Unrealized | Trades | Fees | Sessions | Open positions |
|---|---|---|---|---|---|---|---|---|
| 2026-10-27 | +$0.00 | $100,000.00 | $100,000.00 | +$0.00 | 0 | $0.00 | 1 | — |
| 2026-10-26 | +$0.00 | $100,000.00 | $100,000.00 | +$0.00 | 0 | $0.00 | 4 | — |
| 2026-10-25 | +$0.00 | $100,000.00 | $100,000.00 | +$0.00 | 0 | $0.00 | 1 | — |
| 2026-10-24 | +$0.00 | $100,000.00 | $100,000.00 | +$0.00 | 0 | $0.00 | 2 | — |
| 2026-10-23 | +$0.00 | $100,000.00 | $100,000.00 | +$0.00 | 0 | $0.00 | 4 | — |

_(Day PnL: closing equity vs previous recorded day close; MTM includes
 unrealized PnL of open positions. Trades = fills journaled that day.)_

### Trades (last 25 fills, newest first)

_No fills journaled yet._


## Strategy A — `rwa_positional`

_Initial equity $100,000.00. Start 2026-10-22._

Equity **$104,612.01** · P&L **+$4,612.01** (+4.61%) · trading days **46** (green 24 / red 22) · max drawdown **-27.07%** · fees $160.66

- Closed lots: 0
- Open unrealized PnL: **+$4,772.67**
- Open positions: `PAXGUSD -55724`, `SLVONUSD +41256`, `USOONUSD -10621`, `XAUTUSD -13609`
_(Option P&L, when applicable, is an approximate Black-Scholes model.)_

### PnL calendar
### October 2026  — month +$17,523.24

| Mon | Tue | Wed | Thu | Fri | Sat | Sun |
|---|---|---|---|---|---|---|
|   |   |   | · | · |   |   |
| · | · | · | · | · |   |   |
| · | · | · | · | · |   |   |
| · | · | · | **22** -$843.73 | **23** +$6,963.64 | **24** -$538.18 | **25** -$3,365.19 |
| **26** +$2,119.75 | **27** +$276.12 | **28** -$1,277.37 | **29** +$2,806.38 | **30** +$10,588.29 | **31** +$793.53 |   |

### November 2026  — month -$16,307.90

| Mon | Tue | Wed | Thu | Fri | Sat | Sun |
|---|---|---|---|---|---|---|
|   |   |   |   |   |   | **1** +$191.51 |
| **2** -$623.19 | **3** -$5,777.11 | **4** -$10,328.30 | **5** +$1,257.65 | **6** +$2,181.79 | **7** -$263.70 | **8** +$942.45 |
| **9** -$850.07 | **10** +$5,812.48 | **11** +$810.38 | **12** +$9,089.52 | **13** -$1,634.13 | **14** -$9,928.23 | **15** -$3,458.39 |
| **16** +$557.99 | **17** +$892.08 | **18** -$9,909.59 | **19** -$1,547.33 | **20** +$3,898.25 | **21** -$1,711.39 | **22** -$260.13 |
| **23** +$6,951.18 | **24** -$2,410.73 | **25** -$13,911.64 | **26** +$8,562.25 | **27** +$4,391.74 | **28** +$939.00 | **29** -$172.23 |
| · |   |   |   |   |   |   |

### December 2026  — month +$3,396.67

| Mon | Tue | Wed | Thu | Fri | Sat | Sun |
|---|---|---|---|---|---|---|
|   | **1** -$4,090.41 | **2** +$261.73 | · | **4** +$5,143.15 | **5** -$512.69 | **6** +$1,248.77 |
| **7** -$4,276.10 | **8** +$5,622.21 | · | · | · |   |   |
| · | · | · | · | · |   |   |
| · | · | · | · | · |   |   |
| · | · | · | · |   |   |   |

_(UTC days. `**day** +$PnL` = recorded session day; `·` = weekday with
no session; weekends without data left blank. Future days left blank.)_

### Daily stats (last 30 recorded days)

| Date | Day PnL | Equity (MTM) | Cash | Unrealized | Trades | Fees | Sessions | Open positions |
|---|---|---|---|---|---|---|---|---|
| 2026-12-08 | +$5,622.21 | $104,612.01 | $99,839.34 | +$4,772.67 | 0 | $0.00 | 1 | PAXGUSD-55724, SLVONUSD+41256, USOONUSD-10621, XAUTUSD-13609 |
| 2026-12-07 | -$4,276.10 | $98,989.80 | $99,839.34 | -$849.55 | 0 | $0.00 | 1 | PAXGUSD-55724, SLVONUSD+41256, USOONUSD-10621, XAUTUSD-13609 |
| 2026-12-06 | +$1,248.77 | $103,265.90 | $99,839.34 | +$3,426.55 | 0 | $0.00 | 3 | PAXGUSD-55724, SLVONUSD+41256, USOONUSD-10621, XAUTUSD-13609 |
| 2026-12-05 | -$512.69 | $102,017.13 | $99,839.34 | +$2,177.79 | 0 | $0.00 | 2 | PAXGUSD-55724, SLVONUSD+41256, USOONUSD-10621, XAUTUSD-13609 |
| 2026-12-04 | +$5,143.15 | $102,529.82 | $99,839.34 | +$2,690.47 | 0 | $0.00 | 3 | PAXGUSD-55724, SLVONUSD+41256, USOONUSD-10621, XAUTUSD-13609 |
| 2026-12-02 | +$261.73 | $97,386.67 | $99,839.34 | -$2,452.68 | 0 | $0.00 | 1 | PAXGUSD-55724, SLVONUSD+41256, USOONUSD-10621, XAUTUSD-13609 |
| 2026-12-01 | -$4,090.41 | $97,124.94 | $99,839.34 | -$2,714.41 | 0 | $0.00 | 2 | PAXGUSD-55724, SLVONUSD+41256, USOONUSD-10621, XAUTUSD-13609 |
| 2026-11-29 | -$172.23 | $101,215.34 | $99,839.34 | +$1,376.00 | 0 | $0.00 | 2 | PAXGUSD-55724, SLVONUSD+41256, USOONUSD-10621, XAUTUSD-13609 |
| 2026-11-28 | +$939.00 | $101,387.57 | $99,839.34 | +$1,548.23 | 0 | $0.00 | 3 | PAXGUSD-55724, SLVONUSD+41256, USOONUSD-10621, XAUTUSD-13609 |
| 2026-11-27 | +$4,391.74 | $100,448.57 | $99,839.34 | +$609.23 | 0 | $0.00 | 2 | PAXGUSD-55724, SLVONUSD+41256, USOONUSD-10621, XAUTUSD-13609 |
| 2026-11-26 | +$8,562.25 | $96,056.83 | $99,839.34 | -$3,782.52 | 0 | $0.00 | 2 | PAXGUSD-55724, SLVONUSD+41256, USOONUSD-10621, XAUTUSD-13609 |
| 2026-11-25 | -$13,911.64 | $87,494.58 | $99,839.34 | -$12,344.76 | 0 | $0.00 | 2 | PAXGUSD-55724, SLVONUSD+41256, USOONUSD-10621, XAUTUSD-13609 |
| 2026-11-24 | -$2,410.73 | $101,406.22 | $99,839.34 | +$1,566.88 | 1 | $7.47 | 2 | PAXGUSD-55724, SLVONUSD+41256, USOONUSD-10621, XAUTUSD-13609 |
| 2026-11-23 | +$6,951.18 | $103,816.95 | $99,846.82 | +$3,970.14 | 0 | $0.00 | 2 | PAXGUSD-55724, SLVONUSD+41256, USOONUSD-7782, XAUTUSD-13609 |
| 2026-11-22 | -$260.13 | $96,865.78 | $99,846.82 | -$2,981.04 | 0 | $0.00 | 2 | PAXGUSD-55724, SLVONUSD+41256, USOONUSD-7782, XAUTUSD-13609 |
| 2026-11-21 | -$1,711.39 | $97,125.91 | $99,846.82 | -$2,720.91 | 0 | $0.00 | 3 | PAXGUSD-55724, SLVONUSD+41256, USOONUSD-7782, XAUTUSD-13609 |
| 2026-11-20 | +$3,898.25 | $98,837.30 | $99,846.82 | -$1,009.51 | 6 | $23.20 | 2 | PAXGUSD-55724, SLVONUSD+41256, USOONUSD-7782, XAUTUSD-13609 |
| 2026-11-19 | -$1,547.33 | $94,939.05 | $99,870.01 | -$4,930.96 | 0 | $0.00 | 3 | PAXGUSD-55724, SLVONUSD+41256, USOONUSD-4956, XAUTUSD-13609 |
| 2026-11-18 | -$9,909.59 | $96,486.39 | $99,870.01 | -$3,383.63 | 1 | $7.08 | 3 | PAXGUSD-55724, SLVONUSD+41256, USOONUSD-4956, XAUTUSD-13609 |
| 2026-11-17 | +$892.08 | $106,395.97 | $99,877.09 | +$6,518.88 | 0 | $0.00 | 2 | PAXGUSD-55724, SLVONUSD+24226, USOONUSD-4956, XAUTUSD-13609 |
| 2026-11-16 | +$557.99 | $105,503.89 | $99,877.09 | +$5,626.80 | 0 | $0.00 | 2 | PAXGUSD-55724, SLVONUSD+24226, USOONUSD-4956, XAUTUSD-13609 |
| 2026-11-15 | -$3,458.39 | $104,945.90 | $99,877.09 | +$5,068.80 | 0 | $0.00 | 3 | PAXGUSD-55724, SLVONUSD+24226, USOONUSD-4956, XAUTUSD-13609 |
| 2026-11-14 | -$9,928.23 | $108,404.29 | $99,877.09 | +$8,527.20 | 8 | $26.16 | 3 | PAXGUSD-55724, SLVONUSD+24226, USOONUSD-4956, XAUTUSD-13609 |
| 2026-11-13 | -$1,634.13 | $118,332.52 | $99,903.25 | +$18,429.27 | 1 | $0.64 | 3 | PAXGUSD-55724, SLVONUSD-1361, USOONUSD-4956, XAUTUSD-13609 |
| 2026-11-12 | +$9,089.52 | $119,966.66 | $99,903.89 | +$20,062.76 | 0 | $0.00 | 2 | PAXGUSD-55724, SLVONUSD-1361, USOONUSD-4956, XAUTUSD-15262 |
| 2026-11-11 | +$810.38 | $110,877.13 | $99,903.89 | +$10,973.24 | 0 | $0.00 | 3 | PAXGUSD-55724, SLVONUSD-1361, USOONUSD-4956, XAUTUSD-15262 |
| 2026-11-10 | +$5,812.48 | $110,066.75 | $99,903.89 | +$10,162.86 | 0 | $0.00 | 3 | PAXGUSD-55724, SLVONUSD-1361, USOONUSD-4956, XAUTUSD-15262 |
| 2026-11-09 | -$850.07 | $104,254.27 | $99,903.89 | +$4,350.37 | 0 | $0.00 | 2 | PAXGUSD-55724, SLVONUSD-1361, USOONUSD-4956, XAUTUSD-15262 |
| 2026-11-08 | +$942.45 | $105,104.34 | $99,903.89 | +$5,200.45 | 0 | $0.00 | 4 | PAXGUSD-55724, SLVONUSD-1361, USOONUSD-4956, XAUTUSD-15262 |
| 2026-11-07 | -$263.70 | $104,161.89 | $99,903.89 | +$4,257.99 | 0 | $0.00 | 3 | PAXGUSD-55724, SLVONUSD-1361, USOONUSD-4956, XAUTUSD-15262 |

_(Day PnL: closing equity vs previous recorded day close; MTM includes
 unrealized PnL of open positions. Trades = fills journaled that day.)_

### Trades (last 25 fills, newest first)

| Time (UTC) | Symbol | Side | Size | Price | Notional | Fee | Kind |
|---|---|---|---|---|---|---|---|
| 2026-11-24 02:58:32 | USOONUSD | SELL | 2839 | 131.6 | $37,361.24 | $7.47 | `exit` |
| 2026-11-20 17:04:23 | USOONUSD | SELL | 2839 | 136.2 | $38,667.18 | $7.73 | `bracket` |
| 2026-11-20 17:04:23 | USOONUSD | SELL | 1886 | 136.2 | $25,687.32 | $5.14 | `bracket` |
| 2026-11-20 17:03:59 | USOONUSD | SELL | 940 | 136.2 | $12,802.80 | $2.56 | `bracket` |
| 2026-11-20 17:03:59 | USOONUSD | BUY | 953 | 136.8 | $13,037.04 | $2.61 | `rung3` |
| 2026-11-20 17:03:59 | USOONUSD | BUY | 946 | 136.8 | $12,941.28 | $2.59 | `rung2` |
| 2026-11-20 17:03:59 | USOONUSD | BUY | 940 | 136.8 | $12,859.20 | $2.57 | `rung1` |
| 2026-11-18 07:45:34 | SLVONUSD | BUY | 17030 | 41.55 | $70,759.65 | $7.08 | `exit` |
| 2026-11-14 15:14:34 | SLVONUSD | BUY | 17030 | 43.86 | $74,693.58 | $7.47 | `bracket` |
| 2026-11-14 15:14:34 | SLVONUSD | BUY | 12785 | 43.86 | $56,075.01 | $5.61 | `bracket` |
| 2026-11-14 15:14:34 | SLVONUSD | BUY | 8532 | 43.86 | $37,421.35 | $3.74 | `bracket` |
| 2026-11-14 15:14:09 | SLVONUSD | BUY | 4270 | 43.86 | $18,728.22 | $1.87 | `bracket` |
| 2026-11-14 15:14:09 | SLVONUSD | SELL | 4245 | 43.84 | $18,610.08 | $1.86 | `rung4` |
| 2026-11-14 15:14:09 | SLVONUSD | SELL | 4253 | 43.84 | $18,645.15 | $1.86 | `rung3` |
| 2026-11-14 15:14:09 | SLVONUSD | SELL | 4262 | 43.84 | $18,684.61 | $1.87 | `rung2` |
| 2026-11-14 15:14:08 | SLVONUSD | SELL | 4270 | 43.84 | $18,719.68 | $1.87 | `rung1` |
| 2026-11-13 01:16:00 | XAUTUSD | BUY | 1653 | 3888.62 | $6,427.89 | $0.64 | `exit` |
| 2026-10-31 06:00:02 | XAUTUSD | BUY | 1653 | 3793.31 | $6,270.34 | $0.63 | `bracket` |
| 2026-10-31 05:59:58 | XAUTUSD | SELL | 1653 | 3774.42 | $6,239.12 | $0.62 | `rung1` |
| 2026-10-30 06:06:19 | PAXGUSD | SELL | 18546 | 3996.97 | $74,127.81 | $7.41 | `exit` |
| 2026-10-27 14:44:08 | PAXGUSD | SELL | 18546 | 4052.23 | $75,152.66 | $7.52 | `bracket` |
| 2026-10-27 14:44:08 | PAXGUSD | SELL | 13896 | 4052.23 | $56,309.79 | $5.63 | `bracket` |
| 2026-10-27 14:44:08 | PAXGUSD | SELL | 9255 | 4052.23 | $37,503.39 | $3.75 | `bracket` |
| 2026-10-27 14:43:42 | PAXGUSD | SELL | 4623 | 4052.56 | $18,734.98 | $1.87 | `bracket` |
| 2026-10-27 14:43:42 | PAXGUSD | BUY | 4650 | 4054.49 | $18,853.38 | $1.89 | `rung4` |

_(All-time fills: **64** — showing the 25 most recent. Kind decoded from client_order_id.)_

