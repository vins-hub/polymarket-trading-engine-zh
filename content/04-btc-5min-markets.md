[← 回 README](../README.md) · [← Ch 03](03-order-book-mechanics.md)

# 第 04 章：BTC 5 分鐘市場 — Price to Beat / Gap / Resolution

> **核心句**：BTC 5-min market 是 Polymarket 的「**自動駕駛子市場**」——每 5 分鐘新一輪、Chainlink 自動結算、純數字遊戲。本章把這個 micro 子市場的所有機制中文化。

---

## 5 分鐘市場是什麼

來自 LEARNING.md：

> Every five minutes, a new market opens on Polymarket asking a simple question: **will the price of Bitcoin be above or below a reference price at the end of the five-minute window?**

每 5 分鐘新一輪：

```
Timeline of a single 5-minute market:

t=0s                                              t=300s
│                                                    │
│  Market opens                     Market closes    │
│  Price to beat = $68,450          BTC = $68,480    │
│                                                    │
│  ├── Order placement ──┤├── Trading ──┤├─ Close ─┤ │
│                                                    │
▼                                                    ▼
BTC: $68,450                                BTC: $68,480
Gap: +$30 (UP wins)
```

每天 **288 個 markets** 跑（24 × 60 / 5）。

---

## 三個核心概念

### 1. Price to Beat（基準價）

Market 開盤時，Polymarket 鎖定當下 BTC 價格作為 reference。

```
Market 開（t=0s）
   ↓
Polymarket 讀當下 BTC 價格 = $68,450
   ↓
Price to Beat = $68,450（鎖住，不再變）
   ↓
從此 market 唯一問題：5 分鐘後 BTC 在 $68,450 之上 or 之下？
```

### 2. Gap（差距）

任何時刻，gap = (當下 BTC) - (Price to Beat)

```
t=0s:    BTC = $68,450, gap = $0      (uncertain)
t=60s:   BTC = $68,470, gap = +$20    (UP slight)
t=120s:  BTC = $68,420, gap = -$30    (DOWN slight)
t=200s:  BTC = $68,550, gap = +$100   (UP strong)
t=290s:  BTC = $68,550, gap = +$100   (UP very likely to win)
t=300s:  BTC = $68,480, gap = +$30    (UP wins)
```

Gap 是 bot 的核心 input signal。

### 3. Resolution（結算）

5 分鐘窗口結束時：

```
Smart contract 讀 Chainlink BTC price feed
   ↓
比較 final price vs Price to Beat
   ↓
最終 > Price to Beat → UP shares = $1.00, DOWN = $0.00
最終 < Price to Beat → DOWN shares = $1.00, UP = $0.00
最終 = Price to Beat → 通常算 tie（依 Polymarket 規則細節）
   ↓
自動 settle，無需人類介入
```

---

## Gap 跟 share price 的對應

來自 LEARNING.md（這個表非常重要）：

```
Gap vs. share prices (approximate):

Gap        UP Ask    DOWN Ask    Confidence
──────────────────────────────────────────
+$120      $0.92     $0.08       Very high (UP)
+$40       $0.65     $0.35       Moderate (UP)
$0         $0.50     $0.50       Uncertain
-$40       $0.35     $0.65       Moderate (DOWN)
-$120      $0.08     $0.92       Very high (DOWN)
```

**Gap 越大 = market 越確信 = share 越極端**。

**這是 microstructure 的核心觀察**——share price 跟 BTC gap 高度相關。

### Bot 角度的 alpha

如果你能**比 market 更快**判斷 gap 的下一步走向，你有 alpha：

```
t=100s, gap = +$30, UP @ $0.62
       ↓
你看到 order book 顯示 buyer 在大力吃 ask
你看到 Binance / Coinbase price 比 Polymarket 反應更快
       ↓
你判斷：再 1 分鐘 gap 會擴到 +$80
你用 FAK buy UP @ $0.62
       ↓
t=160s, gap = +$80, UP @ $0.78
       ↓
你用 FAK sell UP @ $0.78
       ↓
利潤：$0.16/share × your size - fees
```

**alpha 來源是「**比 Polymarket order book 更快讀懂 BTC 真實價格走向**」**。

---

## 為何 5 分鐘對傳統 TA 太短

Aleiah 的明確說法：

> *BTC is a highly volatile asset, and a 5-minute window is far too short for traditional indicators like RSI, MACD, or EMA to reliably predict direction.*

理由：

| 指標 | 為何不 work 在 5 分鐘 |
|---|---|
| **RSI(14)** | 14 期 = 過去 14 個 5-min 蠟燭 = 70 分鐘前，跟下 5 分鐘無關 |
| **MACD(12,26,9)** | 跨 26 期 = 過去 130 分鐘，無關 |
| **EMA(20)** | 20 期 = 過去 100 分鐘，無關 |
| **Bollinger Bands** | 同 EMA，跨時段太長 |

**這些指標適合 hourly / daily，對 5-min market 純 noise**。

### 那什麼 work？

| Signal | 為何 work |
|---|---|
| **Live order book imbalance** | 真實當下供需 |
| **Cross-source price divergence** | Binance vs Coinbase 領先 lag |
| **Volume burst** | 大筆資金進入信號 |
| **Whale wallet activity**（on-chain）| 領先信號 |
| **Microsecond-level book changes** | HFT 級洞察 |

**這些都是 microstructure，不是 TA**。

---

## Chainlink Price Feed 的內部機制

5-min market 用 Chainlink。理解它運作可以幫你 anticipate resolution。

### Chainlink 怎麼決定 BTC 價格

```
1. Chainlink 多個 node 各自連多個交易所 API
2. 每個 node 拿 BTC/USD price (Binance / Coinbase / Kraken / Bitstamp / etc.)
3. 把所有 node 報的 price 做 median aggregation
4. 上鏈為 official BTC price
5. Update 頻率：每 ~60 秒，或 deviation > 0.5%
```

關鍵性質：

| 性質 | 含意 |
|---|---|
| **多交易所聚合中位數** | 抗單一交易所 manipulate |
| **Median 不是 average** | 抗極端值 |
| **60s 或 deviation 更新** | 不是真即時 |
| **延遲 ~30-60s** | Bot 必須意識到這個 lag |

### 對 bot 的 implication

如果 Binance 突然漲 0.5%，Chainlink 可能還沒更新。

```
t=250s: Binance BTC = $68,800
       Polymarket Chainlink = $68,500（still）
       Polymarket UP @ $0.55（基於 $68,500）
       
你判斷：Chainlink 很快會更新到 $68,750+
       UP 會 jump 到 $0.85+
       
你 FAK buy UP @ $0.55
       
t=270s: Chainlink updates → $68,750
       UP jumps to $0.85
       你 FAK sell UP @ $0.85
       利潤：$0.30/share
```

**這就是「**cross-source price divergence**」**的 alpha source。

但這是 well-known 套利機會，其他 bot 也在搶——**速度決勝**。

---

## 為何 5-min market 看似簡單實則殘酷

| 看似簡單 | 實際殘酷 |
|---|---|
| 5 分鐘短，loss 不會大 | 一天 288 次，小 loss 累積 |
| Gap 跟 price 對應清楚 | 但 fast moving，看到就晚了 |
| Chainlink 自動結算 | Chainlink lag 變 alpha 機會 + 反向 alpha 風險 |
| Maker 0 fee | Maker 要等成交，5 分鐘等不到 |
| Limit order 多種 | FOK 容易因 microscopic gap reject |

**Aleiah 的「**95% 勝率仍虧錢**」就反映這個 ——5% loss 在 fee + slippage + Chainlink lag 三層作用下放大**。

---

## Settlement 細節：到底誰拿到 $1.00

```
Market 結束 t=300s:
   ↓
Smart contract 觸發 settle
   ↓
讀 Chainlink BTC price = $68,485
   ↓
比較 Price to Beat = $68,450
   ↓
$68,485 > $68,450 → UP wins
   ↓
UP shares 變 redeemable for $1.00
DOWN shares 變 redeemable for $0.00
```

**但**：

> *Resolution does not automatically pay you out. Winners must explicitly redeem their shares.*

UP 持有者**還沒拿到 USDC**——必須 call `redeem()` 函數。

```python
# Bot 必須做
for market in completed_markets:
    if my_balance[market]['UP'] > 0 and market.winner == 'UP':
        clob.redeem(market.id, 'UP', my_balance[market]['UP'])
        # 這 call 把 UP token 換成 USDC
```

否則 token 鎖在 contract 裡。

---

## 對 BTC 5-min bot 開發者的 6 個 specific tip

### Tip 1：永遠記得「**買完不能立刻賣**」

5 分鐘 = 300 秒。買完 confirm 10-30 秒。實際可交易窗口 < 270 秒。

### Tip 2：絕對不要在最後 30 秒下單

```
t=270s 後下單 → 25 秒 confirm → t=295s 才能 sell
t=300s market resolve
→ 還沒 sell 就被結算，rely on outcome
```

設 **t=240s 為 hard cutoff**。最後 60 秒只做 exit / monitor。

### Tip 3：用 FAK 為 default

FOK 因 microscopic liquidity gap 就 reject 整單。FAK 部分 fill OK，剩餘 kill。

### Tip 4：監控 Chainlink lag

```python
binance_price = ccxt.binance().fetch_ticker('BTC/USDT')['last']
chainlink_price = polymarket.get_chainlink_btc()
divergence = (binance_price - chainlink_price) / chainlink_price

if divergence > 0.0005:  # 0.05%
    # Chainlink behind, expect UP to jump
    consider_buy_UP()
```

### Tip 5：永遠賣 actual balance

```python
# 反例
bot.buy('UP', 100)
bot.sell('UP', 100)  # might fail due to integer division

# 正解
bot.buy('UP', 100)
wait_for_confirm()
actual = bot.get_balance('UP', market_id)
bot.sell('UP', actual)
```

### Tip 6：自動 redeem

Cron 跑每 1 分鐘掃 resolved markets，自動 redeem winning shares。

---

## 跟其他預測市場類型對比

| 市場類型 | 例子 | 時長 | Resolution | 適合 bot? |
|---|---|---|---|---|
| **5-min BTC** | BTC > $68,450? | 5 min | Chainlink auto | ✅ 最適 |
| **每日 BTC** | BTC > $80,000 by EOD? | 24h | Chainlink | ✅ 適 |
| **事件** | Trump 2024 勝選 | 月-年 | UMA | ⚠️ 慢 |
| **體育** | 湖人贏 NBA | 小時 | UMA | ⚠️ 慢 |

**5-min BTC 對 bot 最友善**：自動結算、高頻、純數字、無事件不可預測性。

---

## 本章小結

| 概念 | 為何重要 |
|---|---|
| 每 5 分鐘新一輪 | 一天 288 個 markets |
| Price to Beat 鎖死 | Market 唯一 reference |
| Gap 跟 share price 高度相關 | bot 核心 input |
| 傳統 TA 對 5-min 無效 | 必須做 microstructure |
| Chainlink 自動結算 | 但 60s lag = alpha 機會 |
| 「買完不能立刻賣」 | 270s 有效視窗 |
| 6 個 specific tip | bot 不踩坑 |

---

## 接下來

➡️ [Chapter 05: 第一版引擎 late-entry](05-engine-v1-late-entry.md) — Aleiah 第一個 engine 的設計 + 95% 勝率仍虧錢的教訓
