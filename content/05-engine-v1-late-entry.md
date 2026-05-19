[← 回 README](../README.md) · [← Ch 04](04-btc-5min-markets.md)

# 第 05 章：第一版引擎 late-entry — 95% 勝率仍虧錢的教訓

> **核心句**：Aleiah 第一版引擎 late-entry 是「**事件驅動 + signal 觸發 + hold to resolution + 只在 stop loss 退出**」。**95% 勝率聽起來完美，但 5% 損失放大了**——讓他意識到「**目標不是 always hold，是有利潤就 exit**」。本章拆解這個血淚教訓。

---

## 設計初衷

Aleiah 的明確動機：

> *I knew I needed to build an automated trading bot because there is no way a human should be involved in this process. **Emotions kick in and lead to more mistakes than any algorithm would make.***

> *I wanted to build a system around the patterns I identified, a script that would trade on my behalf. **If I lose, I lose purely because my algorithm did not work, not because of some emotional decision or third-party interference.***

**消除情緒** 是第一動機，不是「賺更多錢」。

---

## 一個核心 insight：「**Order book 是 source of truth**」

> *A good friend of mine told me that the order book is always the source of truth for trading in these kinds of markets.*

對 5-min market 來說，**沒有 fundamental、沒有新聞、沒有 long-term TA**——**剩下的就是 order book microstructure**。

於是 late-entry 設計圍繞「**訂閱即時 order book**」展開。

---

## late-entry 系統架構

```
┌─────────────────────────────────────────────┐
│   Polymarket Order Book WebSocket           │
└──────────────────┬──────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────┐
│   Order Book State（in-memory）              │
│   - Best bid / best ask                      │
│   - Depth per level                          │
│   - Spread                                   │
└──────────────────┬──────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────┐
│   Multi-source BTC Price                    │
│   - Binance                                  │
│   - Coinbase                                 │
│   - Chainlink itself                         │
└──────────────────┬──────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────┐
│   Signal Component                          │
│   - RSI calculation                          │
│   - ATR (Average True Range)                 │
│   - Cross-source price divergence            │
│   - Whale dump/pump detection                │
└──────────────────┬──────────────────────────┘
                   │ 觸發 buy signal
                   ▼
┌─────────────────────────────────────────────┐
│   Order Placement                           │
│   - Limit order @ best ask（taker）          │
│   - Minimize API calls                       │
│   - Reuse WebSocket for speed                │
└──────────────────┬──────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────┐
│   Position Monitor                          │
│   - Stop loss tracking                       │
│   - Bell curve pattern detection             │
│   - False signal filter                      │
│   - Wait until market resolution             │
└─────────────────────────────────────────────┘
```

---

## 核心 component 拆解

### Component 1：Live order book terminal display

> *The initial version of the script looked like this... The terminal view showed live order book coverage with real-time updates.*

```
┌──────── BTC UP Order Book (Market 0x1234...) ────────┐
│                                                       │
│  BIDS                       ASKS                      │
│  $0.55 × 120   ◄ best bid   $0.58 × 200  ◄ best ask  │
│  $0.54 × 80                 $0.59 × 150              │
│  $0.53 × 200                $0.60 × 90               │
│  $0.52 × 150                $0.61 × 80               │
│  $0.51 × 90                 $0.62 × 250              │
│                                                       │
│  Spread: $0.03 | Mid: $0.565                          │
│  BTC: Binance $68,420 | Coinbase $68,425 | CL $68,440 │
│  RSI(14): 42 | ATR: $50 | Gap: -$30                   │
└───────────────────────────────────────────────────────┘
```

Aleiah 「**stare at it for hours**」（盯著看好幾小時），觀察 trader 對 price movement 的反應 pattern。

**這個 staring 階段是學習的關鍵**——讓你「**內化**」microstructure 怎麼動。

### Component 2：Multi-source price aggregator

```python
sources = {
    'binance': fetch_binance_btc(),
    'coinbase': fetch_coinbase_btc(),
    'chainlink': fetch_chainlink_btc()
}

divergence = max(sources.values()) - min(sources.values())
relative_div = divergence / sources['chainlink']
```

**Divergence > 0.05%** 通常意味著有交易所領先 / 落後。

### Component 3：Signal generation

> *I used indicators like RSI, ATR, and cross-source price divergence to detect whale dumps or pumps and trigger a buy signal.*

具體（推測自原文）：

```python
def detect_signal(state):
    if state.rsi < 30 and state.atr > 60 and state.divergence > 0.0005:
        return 'BUY_UP'
    if state.rsi > 70 and state.atr > 60 and state.divergence < -0.0005:
        return 'BUY_DOWN'
    return None
```

**矛盾**：RSI 對 5-min 太短，但 Aleiah 仍用——可能因為「**rolling 60 秒的 RSI**」而非「**14 個 5-min 蠟燭的 RSI**」。

### Component 4：Order placement

> *I also wanted to minimize API calls and rely on the WebSocket wherever possible to reduce latency when placing orders.*

關鍵 insight：

- WebSocket 比 REST API 快
- 訂單匹配在 off-chain，所以下單 latency 影響成交位置
- 越多 API call 越慢

```python
# 用 WebSocket 已訂閱的 best ask，不重新查
buy_price = ws_state.best_ask
order = create_fak_order(side='BUY', token='UP', price=buy_price, size=...)
# 簽名 + post via WebSocket（如果 Polymarket 支援；否則 REST）
```

**注意**：原文提到「**Polymarket 沒 market order，everything is limit**」。所以「**buy at best ask**」實際上是「**limit order at best ask = effectively taker**」。

### Component 5：Position monitor

> *A separate component would monitor the position until the market slot ended. It placed the necessary stop losses, identified bell curve patterns, filtered out false signals, and only exited in the case of a stop loss being hit.*

包含：

- **Stop loss tracking**：價格反向走多少就 cut loss
- **Bell curve pattern**：偵測「**peak 過了**」（可能是「**進入分布頂端**」的訊號）
- **False signal filter**：太短時間反轉視為 noise
- **Hold to resolution**：除非 stop loss 觸發，否則 hold 到 t=300

**關鍵設計缺陷在最後一點**——下面會展開。

---

## 結果：95% 勝率仍虧錢

> *On the surface this approach looked like it worked, and it did about 95% of the time. But for that remaining 5%, I was losing a significant amount of money.*

數學上看：

```
假設 100 個 trades：
95 個贏 × 平均 +$0.05 利潤 = +$4.75
5 個輸 × 平均 -$1.00 損失 = -$5.00（hold to resolution，輸光）

淨：-$0.25 per 100 trades

95% 勝率，但淨虧錢。
```

**這是「**正期望但實際負期望**」的反例**——勝率掩蓋了 risk/reward 嚴重不對等。

---

## 為何 hold to resolution 是地雷

當你 buy UP @ $0.55：

```
Path 1（95% 案例，順利）：
t=10s buy UP @ $0.55
t=150s gap +$60, UP @ $0.78
t=290s gap +$70, UP @ $0.82
t=300s resolve UP wins → $1.00
利潤：$0.45/share

Path 2（5% 案例，地雷）：
t=10s buy UP @ $0.55
t=150s gap +$60, UP @ $0.78（看起來穩贏）
t=250s gap reversed -$40, UP @ $0.20
t=300s resolve DOWN wins → $0.00
損失：$0.55/share

問題：
- t=150s 你可以 +$0.23 sell exit
- 但 algorithm 設計成 hold to resolution
- 沒人 exit on profit，只 exit on stop loss
```

**Aleiah 的悟道**：

> *That is when it clicked: the goal is not to always hold shares until the market resolves. **As soon as you have an appropriate profit, you sell and exit.***

---

## 5% 為何如此致命

Polymarket 5-min market 特性：

| 特性 | 對 5% loss 的影響 |
|---|---|
| 5 分鐘短 | gap 可以瞬間 reverse 100% |
| Hold to resolution | 沒中途 exit |
| Resolution binary | 全贏或全輸（沒有「**少贏點**」）|
| 高 fee（crypto 0.072）| 即使贏也吃利潤 |

**簡單算術**：
- 95% × +$0.05（小贏）
- 5% × -$0.55（大輸 = $1 - $0.45 entry）
- = +$4.75 - $2.75 = **+$2/100 trades**（看似還可以）
- 但減去 fee：每筆 ~$0.04 fee
- 95 × $0.04 = -$3.80 fee
- **淨：+$2 - $3.80 = -$1.80**

**Edge 太薄，fee 吃光**。

---

## late-entry 的 4 個根本限制

Aleiah 自己列出：

### 限制 1：不能 buy-and-sell

> *It was not capable of a buy-and-sell strategy. It was purely signal-based: one buy, hold to resolution, no intermediate sell.*

設計只有 entry signal，沒 exit signal（除 stop loss）。

### 限制 2：沒 simulation 系統

> *I also needed a simulation system that could test against the real market using a paper wallet.*

**沒辦法 iterate strategy 不用真錢**。

### 限制 3：模擬不到真實條件

> *I needed a simulation environment that mirrored real-world conditions: latency, partial fills, unexpected order cancellations, and the inability to sell immediately after a buy.*

要模擬：
- Network latency
- Partial fills
- Unexpected cancellations
- 「**買完不能立刻賣**」（10-30s confirm）

**沒這些，backtest 數字不可信**。

### 限制 4：strategy 跟 engine 緊耦合

整個 engine 是為「**這一個 signal-based 策略**」寫的。換 strategy 要改 engine。

**沒抽象出「**策略 = 函數，引擎 = orchestrator**」**。

---

## 教訓總結

| 教訓 | 為何重要 |
|---|---|
| **勝率 ≠ 期望值** | 95% 勝率仍虧錢 |
| **Hold to resolution 是地雷** | 對 binary market 尤其 |
| **必須有 exit signal** | 不只 stop loss |
| **必須能 buy-and-sell** | 中途 lock profit |
| **必須有 simulation** | 否則 iterate 靠燒真錢 |
| **必須抽象 strategy/engine** | 否則 strategy 寫死 |

這 6 條教訓**直接定義 v2 early-bird 的設計需求**。

---

## 為何這個錯誤值得讀

這不是「**設計爛**」——這是「**第一次寫複雜系統的人都會犯**」的錯。Aleiah 的價值在於：

1. **公開承認錯了**（多數人不會）
2. **明確說出為何錯**（多數人說不清）
3. **拿這個錯設計 v2**（這才是成長）

讀這篇 chapter 不只是「**學 Polymarket bot**」，是學「**系統設計第一次寫不對的常見模式**」。

---

## 本章小結

| 概念 | 為何重要 |
|---|---|
| 「Order book 是 source of truth」 | 5-min market 沒 fundamental，只有 microstructure |
| 95% 勝率仍虧錢的數學 | 勝率不是 KPI |
| Hold to resolution 對 binary market 致命 | 沒中途 exit |
| 4 個根本限制 | v2 設計的 input |
| 第一次寫 system 都會犯這些錯 | 不是你笨，是常見模式 |

---

## 接下來

➡️ [Chapter 06: 用 Claude 重新設計](06-rebuild-with-claude.md) — Claude Code Opus 4.6 + Plannotator 規劃 v2
