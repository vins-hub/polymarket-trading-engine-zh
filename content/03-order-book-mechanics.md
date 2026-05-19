[← 回 README](../README.md) · [← Ch 02](02-polymarket-under-hood.md)

# 第 03 章：訂單簿機制 — 微結構深度解剖

> **核心句**：Polymarket 用 hybrid CLOB（不是 AMM）。「**Order book 是 trading 的 source of truth**」這句話來自 Aleiah 文章。本章把 LEARNING.md 的訂單簿完整解剖中文化——bids / asks / spread / maker-taker / fee 公式 / partial fill 怪現象，每一個對你 bot 都關鍵。

---

## CLOB vs AMM

| 維度 | AMM（Uniswap）| CLOB（Polymarket、Binance）|
|---|---|---|
| 流動性來源 | LP pool（被動）| 訂單簿（主動）|
| 價格決定 | 數學公式（x*y=k）| 訂單匹配 |
| 你跟誰交易 | LP pool（pool 中的算法）| 另一個 trader（specific order）|
| 滑點 | 大訂單滑點明顯 | 取決於 book 深度 |
| 流動性提供 | 任何人加 LP 即可 | 必須掛 limit order |
| Gas 成本 | 每筆都鏈上 | Polymarket: off-chain match + on-chain settle |
| MM 角色 | LP 提供方 | maker 掛單 |

**Polymarket 選 CLOB**：跟 NYSE / NASDAQ / Binance 同模式，**price discovery 比 AMM 精準**，但需要 active market makers。

---

## Bids 與 Asks

訂單簿兩邊：

- **Bid**：買家願意付的「**最高價**」
- **Ask**：賣家願意收的「**最低價**」

來自 LEARNING.md：

```
Order Book (UP side)
BIDS (buyers)          ASKS (sellers)
┌──────────────────┐  ┌──────────────────┐
│ $0.52  ×  150    │  │ $0.55  ×  200    │  <-- best ask
│ $0.51  ×   80    │  │ $0.56  ×  120    │
│ $0.50  ×  300    │  │ $0.57  ×   90    │
│ $0.49  ×  220    │  │ $0.58  ×  400    │
│ $0.48  ×  100    │  │ $0.59  ×  150    │
└──────────────────┘  └──────────────────┘
       ^
   best bid

spread = $0.55 - $0.52 = $0.03
```

**Best bid**（$0.52）：最積極的買家
**Best ask**（$0.55）：最積極的賣家
**Spread**（$0.03）：兩者差距

---

## Spread 為何重要

Spread 是「**立即性 immediacy 的成本**」。

```
你要立刻買 → 必須付 ask 價（$0.55）
你要立刻賣 → 必須收 bid 價（$0.52）

買完立刻賣，無視市場移動：
  buy $0.55 → sell $0.52 → 虧損 $0.03/股
```

**Spread 越寬 = 進出成本越高**。

健康市場 spread 通常 $0.01-$0.02。
低流動性或波動劇烈時可擴到 $0.05-$0.10+。

對 bot：**永遠把 spread 計入 strategy**。如果 strategy edge < spread，**做不到**。

---

## Limit Orders 怎麼成交

Polymarket **只有 limit order**（無 market order）。

### 規則 1：你能拿到「**至少跟你限價一樣好**」的價格

```
你下：BUY 300 shares @ $0.56 (limit)

Order book asks:
$0.55 × 200  ──>  fill 200 @ $0.55
$0.56 × 120  ──>  fill 100 @ $0.56
─────────────────
total: 300 shares
avg price: $0.5533
```

注意：你下 $0.56，**但 $0.55 有人賣，你拿到更便宜的價格**。

### 規則 2：限價低於 best ask（買單）= 不立即 fill

```
你下：BUY 300 shares @ $0.52

Order book best ask: $0.55
你的 bid $0.52 < $0.55 → 不 cross spread
       ↓
你的訂單 sit on book，等賣家來 match
```

你變成了 **maker**。

### 規則 3：限價高於 best ask = 變 taker

```
你下：BUY 300 shares @ $0.60

Order book best ask: $0.55
你的 bid $0.60 > $0.55 → cross spread → 立即 fill @ $0.55+
       ↓
你變 taker，付 fee
```

---

## Makers vs Takers

| 角色 | 行為 | Polymarket 收費 |
|---|---|---|
| **Maker** | 掛單，提供流動性 | **0 fee** |
| **Taker** | 立即 fill，消耗流動性 | **收 fee** |

「**add liquidity → free, remove liquidity → pay**」是 CLOB 的設計哲學——獎勵流動性提供者。

---

## Fee 公式（這個一定要記）

來自 LEARNING.md：

```
fee = C × feeRate × p × (1 - p)
```

| 變數 | 意義 |
|---|---|
| C | shares 數量 |
| p | share 價格（$0.00 - $1.00）|
| feeRate | 類別 fee rate |

**`p × (1-p)` 項**：在 p = $0.50 時最大（= 0.25），在 p → $0 或 p → $1 時趨近 0。

意思：**接近 50/50 不確定的市場 fee 最高，極端確定的市場 fee 接近 0**。

### Fee Rate by Category

```
Category                              Fee Rate
─────────────────────────────────────────────
Crypto                                0.072
Finance / Politics / Tech / Mentions  0.04
Economics / Culture / Weather / Other 0.05
Sports                                0.03
Geopolitics                           0 (fee-free)
```

**BTC 5-min 是 Crypto = 0.072**。

### Fee 計算範例（從 LEARNING.md）

```
FOK buy 6 shares of UP @ $0.64 (crypto market)
fee = 6 × 0.072 × 0.64 × 0.36 = $0.0995
fee in shares = $0.0995 / $0.64 = 0.1555 shares
net shares = 6.00 - 0.1555 = 5.8445 shares

你花 $3.84 USDC，得到 5.8445 shares（不是 6）
```

**重要**：fee 在 **buy 時扣 shares**，在 **sell 時扣 USDC**。

### 對 bot 的重大 implication

> *"If you buy 6 shares with a FOK order and immediately try to sell 6 shares, the sell will fail because you only hold 5.8445 shares after fees."*

**買 6 賣 6 = fail**。Bot 必須記得「**你買到的不是 nominal 6 股，是 net shares**」。

---

## 4 種 Order Types

```
| Type | Behavior | Rests on book | Role | Minimum size |
|------|----------|---------------|------|--------------|
| GTC | 限價，等到 filled/cancelled | Yes | Maker | 5 shares |
| GTD | GTC + auto-cancel deadline | Yes | Maker | 5 shares |
| FOK | Fill entirely immediately, or kill | No | Taker | $1 notional |
| FAK | Fill what's available, kill rest | No | Taker | $1 notional |
```

### GTC vs GTD

- **GTC**（Good Till Cancelled）：掛到你手動取消為止
- **GTD**（Good Till Date）：到指定時間自動取消

Bot 角度：**永遠用 GTD**（避免忘記 cancel 累積殭屍 order）。

### FOK vs FAK

- **FOK**（Fill Or Kill）：100% fill 否則整單 reject
- **FAK**（Fill And Kill）：能 fill 多少 fill 多少，剩下 kill

LEARNING.md 的具體警告：

```
GTC buy 6 @ $0.59  --> 只有 1.5 shares 在 ask 移動前 fill
GTC sell 1.5      --> REJECTED: Size (1.5) lower than minimum: 5
FAK sell 1.5      --> 對 bid 賣出，清掉殘餘
```

**FAK 是 residual cleanup 更安全的 default** —— FOK 因 microscopic gap 整個 reject。

---

## Partial Fills 與 on-chain 整數除法

來自 LEARNING.md（這是 bot 常踩的微妙坑）：

> Even with no fees, you may receive slightly fewer shares than requested.

```
shares_received = (usdc_filled × takerAmount) / makerAmount
```

CTF Exchange 用**整數除法（truncate，不 round）**。

```
GTC buy 6 shares @ $0.51 — filled in two tranches:
Tranche 1: 5.31 shares (truncate down)
Tranche 2: 0.684806 shares (truncate down)
─────────────────
Actual credited: 5.994806 shares (not 6)
```

**這不是 fee，是 on-chain 算術 artifact**。每個 split fill 損失極小（< $0.01），但**如果 bot 寫「**買完 6 立刻賣 6**」**就會 fail。

### 對 bot 的 implication

```python
# 反模式
desired = 6
bot.buy(amount=desired)
# ... wait for confirm ...
bot.sell(amount=desired)  # ← 可能 fail，因 actual < 6

# 正解
desired = 6
bot.buy(amount=desired)
# ... wait for confirm + 查 actual balance ...
actual = bot.get_balance()
bot.sell(amount=actual)  # 賣實際持有量
```

**永遠賣「**actual balance**」，不是「**你想買的 nominal**」**。

---

## Liquidity 與 Slippage

> *A thin order book is dangerous.*

來自 LEARNING.md：

```
Thin book — buying 500 shares causes slippage:
$0.55 × 50   ──>  filled  50 @ $0.55
$0.56 × 30   ──>  filled  30 @ $0.56
$0.57 × 20   ──>  filled  20 @ $0.57
$0.60 × 400  ──>  filled 400 @ $0.60   <-- 大跳，深度薄

avg: $0.593 (expected $0.55)
slippage: $0.043 per share
```

評估 market 必看 **depth**——前 5 個 level 的累計 size。

**對 bot**：

```python
# 評估 order book 深度
def check_depth(order_book, side, target_size):
    cumulative = 0
    for level in order_book[side]:
        cumulative += level['size']
        if cumulative >= target_size:
            avg_price = compute_vwap(...)
            return avg_price
    return None  # depth 不夠
```

太薄就降低 order size，或換 market。

---

## 訂單生命週期：MATCHED → MINED → CONFIRMED

```
你下單
   ↓
Off-chain matching
   ↓
[MATCHED] - matching engine 配對成功
   ↓ (~50-500ms)
送進 Polygon mempool
   ↓
[MINED] - 進入一個 block（~2-3s）
   ↓
等待 block confirmations
   ↓
[CONFIRMED] - 足夠 confirmation（10-30s total）
   ↓
你的 wallet 顯示 token
```

**對 bot**：
- 等 [MATCHED] 收 receipt → 已成交但 share 未到帳
- 等 [CONFIRMED] → share 才能拿來下新單
- 這 10-30s gap 是 bot 必須處理的 state

---

## Resolution 後不會自動 cash out

來自 LEARNING.md：

> *Resolution does not automatically pay you out. Winners must explicitly redeem their shares — either through the Polymarket UI or programmatically — to convert them back to USDC.*

贏的 share **不會自動換 USDC**。必須 explicit call redeem。

**對 bot**：實作 redeem flow。

```python
# 每個 cycle 結束時
for market in resolved_markets:
    if my_position(market).is_winning:
        bot.redeem(market.id)  # 換 USDC
```

否則 USDC 鎖在合約裡。

---

## 訂單簿微結構的 alpha source

Aleiah 文章核心：「**5 分鐘對 RSI/MACD/EMA 太短，alpha 必須來自 microstructure**」。

可能的 microstructure signal：

| Signal | 解讀 |
|---|---|
| **大 bid wall 突然消失** | 賣壓即將來，做空 UP |
| **Spread 突然擴大** | 流動性枯竭，trader 撤離 |
| **Volume 暴增但價格不動** | 大筆 maker 在掛 hidden |
| **Bid/ask imbalance 極端** | 短期動能 |
| **Cross-source price divergence** | Binance vs Coinbase 不同步 → 套利 |
| **Round number 心理** | $70k / $80k 整數有 sticky |

**Aleiah 用 RSI + ATR + cross-source divergence 的 signal**——但承認「**95% 勝率仍虧錢**」。微結構 alpha 真的很難。

---

## 本章小結

| 概念 | 對 bot 影響 |
|---|---|
| Bid/Ask/Spread | 進出 cost，evaluate 每筆 |
| Limit-only orders | 必須懂 maker vs taker |
| Fee 公式 `C × feeRate × p × (1-p)` | 接近 $0.50 fee 最高 |
| Buy 6 實收 5.8445 | 永遠賣 actual balance |
| Partial fill 整數除法 | 0.005% 差別在 HFT 重要 |
| MATCHED → MINED → CONFIRMED | 10-30s gap |
| Resolution 不自動 cash out | 必須 explicit redeem |

懂這 7 點 = bot plumbing 不踩坑。

---

## 接下來

➡️ [Chapter 04: BTC 5 分鐘市場](04-btc-5min-markets.md)
