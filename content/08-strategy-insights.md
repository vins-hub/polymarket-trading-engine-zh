[← 回 README](../README.md) · [← Ch 07](07-lifecycle-architecture.md)

# 第 08 章：邊角策略與 Exit Signal — Aleiah 的 Meta 觀察

> **核心句**：Aleiah 不分享具體 strategy（會給 edge），但分享他對 strategy 的 meta 觀察。本章把他的 5 個核心 strategy insight + 「**AI 不能直接寫 strategy**」的限制完整中文化。

---

## Insight 1：沒有單一 strategy 永遠贏

Aleiah 的 explicit 警告：

> *No single strategy will win all the time.*

這跟「**找到一個神 strategy 就賺翻**」的幻想完全相反。

### 為何

| 因素 | 為何破壞 strategy |
|---|---|
| **市場 regime 變** | bull / bear / sideways 各需不同 alpha |
| **Microstructure 變** | 大 trader 進場改變 order book pattern |
| **Liquidity 變** | volume 變化改變 slippage |
| **Competitor adapt** | 你的 alpha 被 reverse engineer |
| **Chainlink update 頻率變** | resolution lag 變 |
| **Polymarket fee schedule 變** | edge 邊際被吃 |
| **新 trader 進場** | retail 行為跟 quant 不同 |

**Strategy 在某個 regime work，regime 變就死**。

### Implication

不要「**all in 一個 strategy**」。要有：

1. **Multi-strategy portfolio**（mean reversion + trend + microstructure）
2. **Regime detector**（判斷現在哪個 regime，挑對應 strategy）
3. **Continuous research**（每月找新 alpha 補充）

---

## Insight 2：Edge = 知道 trading window 在哪

> *When you study the order book and indicators, you will find certain patterns that only appear during specific periods of the day and not always.*
>
> *Your edge is knowing when those windows are and only trade during that period.*

**Strategy 不是 24/7 work**——它在「**特定時段**」work。

### 例子（推測）

| 時段（UTC）| 可能 pattern |
|---|---|
| 0-4am | Asia 主導，volume 低 |
| 4-8am | Asia close, Europe open |
| 8-12am | Europe 主導，volume 中 |
| 12-4pm | US open，volume 高 |
| 4-8pm | US active，最高 volume |
| 8-12pm | US close，volume 降 |

**某個 strategy 可能只在 US open 時段 work**（high volume = 你 fill 容易）。**Asia low volume 時段同樣 strategy 會 fail**（fill 慢 → microstructure 變化跟你預期不同）。

### Implication

```python
class WindowedStrategy(Strategy):
    def on_tick(self, api):
        hour_utc = api.current_hour_utc()
        if 13 <= hour_utc <= 20:  # US active
            self.run_microstructure_logic(api)
        else:
            self.do_nothing()  # Skip 不適合時段
```

**不交易也是策略**。99% 時間什麼都不做，1% 時間瘋狂 trade。

---

## Insight 3：Exit Signal 比 Entry 重要

> *It is also not about winning every round. You will lose sometimes, but your strategy should have excellent exit signals that minimize how much you lose.*

[Ch 05](05-engine-v1-late-entry.md) 的 v1 教訓重申：**95% 勝率仍虧錢就是 exit signal 爛**。

### 好 exit signal 的特性

1. **Profit-locking**：有適當利潤就 exit，不貪
2. **Stop loss**：反向 X% 立刻 cut
3. **Time-based**：剩 60 秒前 force exit
4. **Pattern-based**：reverse pattern 出現就 exit
5. **Liquidity-based**：order book 變薄就 exit

### Exit 不只是「**stop loss**」

| Exit 類型 | 觸發 |
|---|---|
| **Take profit** | 利潤 > X% |
| **Stop loss** | 損失 < -Y% |
| **Trailing stop** | 從高點回撤 Z% |
| **Time stop** | 剩餘 < N 秒 |
| **Volatility stop** | ATR > 某閾值（市場太亂）|
| **Liquidity stop** | spread > 某閾值（賣不掉）|

**Pro strategy 配 2-3 種 exit 同時跑**。任一觸發就 exit。

---

## Insight 4：AI 不能直接寫 strategy（但能輔助）

> *AI will not help you write a strategy directly. It is all about context.*

但 Aleiah 也說：

> *If you train a model on specific metrics like order book movements, gap behavior, and price divergence, you could potentially ask it to generate a strategy.*

**這是 frontier 議題**。

### 為何 AI 不能直接寫 strategy

| 阻礙 | 解釋 |
|---|---|
| **AI 沒看過你的 order book log** | 它不知道 microstructure 細節 |
| **AI 不知道你的 risk tolerance** | 寫 strategy 要 case-by-case |
| **AI 訓練資料停 N 個月前** | 現在的 microstructure 它沒看過 |
| **Backtest overfitting 風險** | AI 寫 strategy 不知道你已用過哪些 idea |
| **缺乏領域 first principle** | Microstructure 直覺難 transfer |

### 但 AI 能輔助什麼

1. **規劃 strategy 框架**（看 Ch 06 工作流）
2. **寫 boilerplate**（strategy class 結構）
3. **實作 helper function**（指標計算、 order book parsing）
4. **產生 simulation fixture**（模擬 order book 場景）
5. **代讀 academic paper**（你提供 paper，AI 解釋）
6. **產生 test case**

### 「**Future experiment**」

Aleiah 自己想試但還沒：

> *If you train a model on specific metrics like order book movements, gap behavior, and price divergence, you could potentially ask it to generate a strategy. That is an experiment I want to try, but it is something for another time.*

**這是 frontier**：fine-tune LLM 在 microstructure 資料上，讓它輸出 trading strategy。

2026 還沒有 production 案例。但 [Garry Tan 系列](https://github.com/vins-hub/garrytan-complexity-ratchet-zh) 暗示這方向會 work。

---

## Insight 5：誠實的期望管理

Aleiah 自承的兩個 brutal truth：

### Truth 1：「**幾百美元**」收益

> *If you are wondering whether this has been profitable, I have made a few hundred dollars from it.*

**不是「**月入幾千**」，不是「**月入百萬**」**。**幾百美元，整個 project**。

對 2.8M views 的 article 而言，這個誠實度令人尊敬。

### Truth 2：「**三天前 work 今天不 work**」

> *What worked three days ago, fails today, so you need to constantly look for new patterns and identify whatever edge you can find.*

Strategy 半衰期極短。**這份 paper 適合 weekend hobby，不適合「**辭職全力做**」**。

Aleiah 自己：

> *I have a full-time job, and keeping this up every day is not sustainable, so I try to only trade during weekends when I have the time.*

---

## 對讀者的建議

讀完 Aleiah 文章，**不要**：

- ❌ 想著「**clone repo 就賺錢**」
- ❌ 辭職全力做 Polymarket
- ❌ 借錢做 Polymarket
- ❌ 期望「**穩賺 strategy**」存在

**要**：

- ✅ 把這當「**學工程能力**」的 project
- ✅ 用「**輸完不會痛**」的金額試
- ✅ 接受「**幾百美元級**」是 realistic
- ✅ 真正想用 Polymarket 變 income：認真讀 [量化開源工具棧](https://github.com/vins-hub/algo-trading-oss-stack-zh) 12 週路線圖、把 Polymarket 當 portfolio 的 1 個 strategy 不是全部

---

## 5 個 insight 速查

| # | Insight | 對 bot 設計影響 |
|---|---|---|
| 1 | 沒單一 strategy 永遠贏 | Multi-strategy + regime detector |
| 2 | Edge = 知道 window 在哪 | Time-based filter |
| 3 | Exit > Entry | 配 2-3 種 exit signal |
| 4 | AI 不直接寫 strategy（但輔助）| 用 AI 做 plumbing |
| 5 | 期望管理 | 「**幾百美元**」是 realistic |

---

## Aleiah 結尾的金句

> *My goal was never to become an active trader. It was to learn and explore a subject that genuinely interests me, and to write articles like this so others can learn from my experience.*

「**目標從不是成為 active trader，是學習與探索**」。

**這應該是讀者讀完本 repo 的目標**：學工程 + 探索 microstructure，**不是賺錢**。

賺錢是 nice-to-have，學會工程 + 對微結構建立直覺，是 take-home。

---

## 本章小結

| 觀念 | 為何重要 |
|---|---|
| 沒單一 strategy 永遠贏 | 不要找「**神 strategy**」 |
| Edge = 時段知識 | 99% 不交易也是 strategy |
| Exit > Entry | v1 教訓的根本 |
| AI 不寫 strategy 但輔助 | 目前 frontier |
| 「**幾百美元**」誠實期望 | 防止 hype |

---

## 接下來

➡️ [Chapter 09: 跟其他方法論的關聯](09-relation-to-other-methodologies.md)
