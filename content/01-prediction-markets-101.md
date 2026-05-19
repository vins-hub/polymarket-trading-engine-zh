[← 回 README](../README.md) · [← Ch 00](00-original-article.md)

# 第 01 章：預測市場 101 — Polymarket 入門

> **核心句**：Polymarket 不是賭場，是「**集體智慧的價格**」。每一張 share 的價格就是市場相信「**這個事件會發生**」的機率。理解這個 first principle，剩下的工程細節都圍繞它運轉。

---

## 什麼是預測市場

預測市場（prediction market）是個**讓你買賣「未來事件發生機率」**的市場。

| 傳統市場 | 預測市場 |
|---|---|
| 你買 Apple 股票 = 你押 Apple 未來變好 | 你買 "Trump 勝選" share = 你押 Trump 會贏 |
| 價格反映公司未來現金流 | 價格反映事件發生機率 |
| 結算用財報 | 結算用「事件有沒有發生」（0 或 1）|

**Polymarket** 是這類市場中**最大、最液態、跑在 Polygon blockchain 上**的平台。

---

## Binary Market（二元市場）

> 大部分 Polymarket market 是**二元的**：恰好兩個可能結果。

把它想成一枚硬幣兩面：**Yes / No**，或對 price market 來說 **UP / DOWN**。

關鍵性質：

> **兩邊的價格永遠加起來 = $1.00。**

來自 LEARNING.md：

```
Binary Market
┌──────────────┬──────────────┐
│     UP       │    DOWN      │
│   $0.55      │   $0.45      │
│              │              │
│  Wins if BTC │  Wins if BTC │
│  finishes    │  finishes    │
│  ABOVE ref   │  BELOW ref   │
└──────────────┴──────────────┘
UP + DOWN = $1.00
```

如果 UP 賣 $0.55，DOWN **必須**賣 $0.45。否則套利機會出現（買兩邊組合，$1.00 鎖定 payout）。

---

## 結算（Resolution）

當 market resolve（解算）時：
- **贏的那邊每股 pay $1.00**
- **輸的那邊每股 pay $0.00**
- 沒有部分 payout、沒有中間地帶

你要嘛對、要嘛錯。

```
你買 10 股 UP @ $0.45 → 花 $4.50

UP 贏：每股 $1.00 → 你收 $10.00 → 利潤 +$5.50
UP 輸：每股 $0.00 → 你收 $0.00 → 虧損 -$4.50
```

**簡單但 brutal**——沒有「**勉強合格**」的中間值。

---

## Share Price = Market-Implied Probability

這是預測市場最重要的觀念：

> **股價直接 = 市場認為事件發生的機率**

| Share 價 | Market 認為機率 | 你做什麼？ |
|---|---|---|
| $0.10 | 10% | 你押這事件「會發生」的話，10x return upside |
| $0.50 | 50% | 雙方對賭 |
| $0.90 | 90% | 你押這事件「不會發生」的話，10x return upside |

**例子**：「**Trump 2024 勝選**」share 在選前 1 個月賣 $0.65 → 市場認為 65% 機率 Trump 贏。

---

## 套利常數

來自 LEARNING.md 的核心論述：

> *A share priced at $0.45 implies a 45% chance of that outcome occurring, according to the market.*
> 
> *The math of profit and loss is simple. If you buy 10 shares of UP at $0.45 each, you spend $4.50. If UP wins, each share pays $1.00, so you receive $10.00 — a profit of $5.50.*

**EV（expected value）計算**：

```
EV = (機率 × payout 上漲) + ((1-機率) × payout 下跌) - 成本

買 10 股 UP @ $0.45：
EV = (P_UP × $10) + ((1-P_UP) × $0) - $4.50

如果你認為真機率 = 60%（市場 implied 45%）：
EV = 0.60 × $10 + 0.40 × $0 - $4.50 = $6 - $4.50 = +$1.50（正 EV）

如果你認為真機率 = 30%：
EV = 0.30 × $10 + 0.70 × $0 - $4.50 = $3 - $4.50 = -$1.50（負 EV）
```

**你的 alpha = 你估的真機率 vs 市場 implied 機率的差**。

---

## Polymarket 的 4 種市場類型

| 類型 | 例子 | Resolution 機制 |
|---|---|---|
| **政治** | Trump 2024 勝選 | UMA Optimistic Oracle |
| **加密** | BTC 一週後 > $80k | UMA / Chainlink |
| **體育** | 湖人贏 NBA finals | UMA |
| **5-min price** | BTC 5 分鐘後 > $68,500 | **Chainlink price feed**（fully auto）|

**Aleiah 文章專注「**5-min BTC market**」**——因為這是 polymarket 上**最液態、最自動化友善**的子市場。

---

## 為何 5 分鐘市場特別

| 特性 | 為何重要 |
|---|---|
| **每 5 分鐘新一輪** | 一天 288 個 markets（vs 政治一年才幾個）|
| **Chainlink 自動 resolve** | 不需要等人類投票，幾秒結算 |
| **BTC 跟 Binance / Coinbase 同步** | 不用看新聞，純數字遊戲 |
| **小資金可入場** | $1 起 |
| **無情緒因素** | 5 分鐘短期，pure microstructure |

但也有 brutal 特性：

| 限制 | 後果 |
|---|---|
| 5 分鐘太短，RSI/MACD/EMA 沒用 | 傳統 TA 無效 |
| 高 trading fee（crypto 0.072 feeRate）| Maker 才免費 |
| 一天 288 次決策疲勞 | 必須完全自動化 |
| Gap 越大 share 價越極端 | 邊角機會窗很短 |

---

## Polymarket vs 傳統交易所

| 維度 | Polymarket | Binance / OKX |
|---|---|---|
| 結算 | On-chain Polygon | 中心化 |
| Custody | Non-custodial（你的 USDC 在 smart contract）| Custodial |
| 流動性 | CLOB（中央限價訂單簿）| CLOB |
| 是否 AMM | **不是**（hybrid CLOB）| 不是 |
| Maker fee | **0%**（GTC/GTD）| -0.001% ~ 0.02% |
| Taker fee | `C × feeRate × p × (1-p)` 公式 | 0.04% ~ 0.1% |
| 訂單可立刻撤銷 | 是（GTC）| 是 |
| 買完可立刻賣 | **不**（MATCHED → MINED → CONFIRMED）| 是 |
| Market order | **不存在**（everything is limit）| 存在 |
| 槓桿 | 無 | 100x |
| 風險上限 | **你的本金**（不可能負）| 槓桿時可以爆倉 |

**Polymarket 在「**沒有 leverage / 沒有 unbounded loss**」這點上比 perpetual 友善**——你最多虧投入的 USDC。

---

## 你需要什麼才能在 Polymarket 上跑 bot

| 項目 | 必要 |
|---|---|
| Polygon 上的 wallet | ✅（MetaMask / 程式碼生成）|
| USDC on Polygon | ✅（從交易所 withdraw 或 swap）|
| Polymarket API key | ⚠️（部分功能需要）|
| Polymarket WebSocket access | ✅（公開）|
| Python / Node 環境 | ✅ |
| Gas 費（極少）| ✅（Polygon < $0.01 per tx）|

**門檻比 Binance 高**——需要懂 web3、wallet、signing。但 Aleiah 的 [open-source engine](https://github.com/KaustubhPatange/polymarket-trade-engine) 把這層 plumbing 抽象掉了。

---

## 為何中文社群討論度低

| 原因 | 解釋 |
|---|---|
| **VPN 需要** | Polymarket 對中國 IP 限制 |
| **USDC on Polygon 對中文用戶生疏** | 多數中文 user 用 USDT on TRC20 |
| **預測市場概念不熟** | 中文圈多數是「**交易**」不是「**機率交易**」 |
| **新平台** | Polymarket 2020 才上線，相對年輕 |
| **資料、教學少** | 本譯註版填補這個空白 |

---

## 與 [量化開源工具棧](https://github.com/vins-hub/algo-trading-oss-stack-zh) 的關聯

Polymarket bot 跟 Binance bot 共用很多概念：

| 概念 | Binance bot | Polymarket bot |
|---|---|---|
| Order book | ✅ | ✅ |
| Limit order | ✅ | ✅（only this）|
| Maker/Taker | ✅ | ✅ |
| WebSocket | ✅ | ✅ |
| RSI/MACD/EMA | 可用 | 5-min 太短不可用 |
| AMM | DEX 才有 | 不適用 |
| Stop loss | ✅ | ⚠️（5 分鐘短限）|
| Slippage | 大 | 大（CLOB 深度小）|

**從 Binance bot 過渡到 Polymarket bot 學習成本不高**，但要重新思考 alpha source（純微結構，沒有 fundamental）。

---

## 本章小結

| 觀念 | 為何重要 |
|---|---|
| 預測市場 = 機率價格 | First principle，所有後面都圍繞它 |
| Binary market UP + DOWN = $1 | 套利常數，價格永遠合理 |
| 5 分鐘市場 = 純 microstructure | 沒 fundamental，沒 RSI/MACD |
| Polymarket = hybrid CLOB + Polygon settlement | 跟傳統交易所結構不同 |
| Non-custodial + 無 leverage | 風險上限就是本金 |
| 中文社群討論少 = 本譯註填空白 | 你拿到先發 advantage |

---

## 接下來

➡️ [Chapter 02: Polymarket 內部架構](02-polymarket-under-hood.md) — 完整解剖
