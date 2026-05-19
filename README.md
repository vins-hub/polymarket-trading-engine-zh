# 用 Claude 構建 Polymarket BTC 自動交易引擎（繁體中文精解版）

> 來源：[@AleiahLock Article 2042656332751290389](https://x.com/aleiahlock/status/2042656332751290389)
> 標題：**Building a Polymarket BTC Trading Engine with Claude — Full Guide**
> 對應 GitHub repo：**[KaustubhPatange/polymarket-trade-engine](https://github.com/KaustubhPatange/polymarket-trade-engine)**（259 stars, 66 forks）
> 對應 LEARNING 文檔：[docs/LEARNING.md](https://github.com/KaustubhPatange/polymarket-trade-engine/blob/master/docs/LEARNING.md)
> 譯註版本：v1.0 · 2026-05-19 · vins-hub/vinshub
> Self-validation：本版用 `gstack/browse` 實際載入原文 + 目標 repo + LEARNING.md 確認
> 授權：CC BY-SA 4.0

---

## 一句話濃縮

> **一個傳統 long-term 投資者，用 Claude Code Opus 4.6 + Plannotator plugin，把自己構建 Polymarket BTC 5 分鐘預測市場自動交易引擎的全部過程公開。從 v1「late-entry」事件驅動到 v2「early-bird」lifecycle 架構，包含 Polymarket 內部完整解剖、訂單簿微結構、AI 規劃工作流。**

---

## 為何這篇 Article 重要

### 1. 它不是「**怎麼賺錢**」教學，是「**怎麼工程化**」實錄

絕大多數預測市場 / 套利 / 交易部落格停留在「**策略 idea**」。
這篇是少數**把整個 engineering 過程完整寫出來**的：架構、bug、重構、教訓。

> *"I cannot share my specific findings because that would give away my edge, but I can tell you that no single strategy will win all the time."*
> 
> 「我不能分享具體 strategy（會給出 edge），但能告訴你沒有單一 strategy 能永遠贏。」

**讀者學到的不是 strategy，是 building**。

### 2. 它是「**AI 輔助複雜系統開發**」的真實案例

作者用了：
- **Claude Code (Opus 4.6)** 規劃架構
- **Plannotator plugin** 提供 plan-review UI
- 幾輪 back-and-forth iteration
- AI 寫初始 skeleton + simulation code
- AI 建議 chart visualization tool

這是 **Garry Tan 講的「**用 AI 寫複雜 system**」的真實樣本**。

### 3. 它有 2.8M views

X 上 2.8 million views——表示這個主題**極具大眾興趣**，但**深度技術內容稀缺**。本譯註版填補中文社群空白。

---

## 心智模型

```
            傳統交易 vs Polymarket 5-min 預測市場
        ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

                          Polymarket
        ┌──────────────────────────────────────────┐
        │                                          │
        │   每 5 分鐘開新 market                     │
        │   問題：「**5 分鐘後 BTC 在 X 上還下？**」      │
        │                                          │
        │   你買 UP 或 DOWN 股票（每股 $0.00-$1.00）  │
        │   股價 = 市場認為機率                       │
        │                                          │
        │   到期 BTC 高於 X：UP 股 $1.00, DOWN $0   │
        │   到期 BTC 低於 X：DOWN 股 $1.00, UP $0   │
        │                                          │
        └──────────────────────────────────────────┘
                            ↓
                  快速、可量化、自動化友善
                  ↓
                  但 5 分鐘對傳統指標 (RSI/MACD/EMA) 太短
                  ↓
                  alpha 來自 order book microstructure
```

---

## 學習路徑

| 章節 | 內容 | 適合誰 |
|---|---|---|
| [00. 原文完整對照](content/00-original-article.md) | 完整英文 + 中譯 | 想看一手 |
| [01. 預測市場 101](content/01-prediction-markets-101.md) | 二元預測市場入門 + Polymarket 基本概念 | 完全新手 |
| [02. Polymarket 內部架構](content/02-polymarket-under-hood.md) | Polygon + Gnosis CTF + ERC-1155 + UMA + Chainlink + CLOB | 想懂底層 |
| [03. 訂單簿機制](content/03-order-book-mechanics.md) | Bids/Asks/Spread/Limit orders/Maker-Taker/Fees/Partial fills | 工程師 |
| [04. BTC 5 分鐘市場](content/04-btc-5min-markets.md) | Price to Beat / Gap / Resolution / Chainlink price feed | 想交易這個市場 |
| [05. 第一版引擎 late-entry](content/05-engine-v1-late-entry.md) | Event-driven / 95% 勝率但虧錢的教訓 | 學系統設計 |
| [06. 用 Claude 重新設計](content/06-rebuild-with-claude.md) | Opus 4.6 + Plannotator + iteration 完整流程 | AI 工程派 |
| [07. Lifecycle 架構](content/07-lifecycle-architecture.md) | early-bird engine 設計、market state machine | 工程師 |
| [08. 邊角策略與 exit signal](content/08-strategy-insights.md) | 「沒有單一 strategy 永遠贏」+ exit 比 entry 重要 | 想真實做交易 |
| [09. 跟其他方法論的關聯](content/09-relation-to-other-methodologies.md) | 跟 12-factor / +HTML / Ratchet / Jason 工具棧整合 | 系統派 |

---

## 30 秒急救包

如果你完全沒接觸 Polymarket，**這週做 3 件事**：

1. **去 [polymarket.com](https://polymarket.com) 註冊，看 BTC 5-min market 怎麼運作**
2. **讀 [polymarket-trade-engine docs/LEARNING.md](https://github.com/KaustubhPatange/polymarket-trade-engine/blob/master/docs/LEARNING.md)**（本譯註 Ch 02-04 基於此）
3. **不要急著真錢——先看 demo strategy**

---

## 你會學到的核心概念

| 概念 | 為何重要 |
|---|---|
| **Gnosis Conditional Token Framework** | 預測市場核心機制，$1 USDC 鑄出 UP+DOWN 兩個 ERC-1155 token，set 可贖回 $1 |
| **Hybrid CLOB**（中央限價訂單簿）| 不像 Uniswap 用 AMM，Polymarket 用 off-chain matching + on-chain settlement |
| **EIP-712 typed signature** | 訂單怎麼簽名上鏈 |
| **MATCHED → MINED → CONFIRMED** | 訂單生命週期，為何買完不能立刻賣 |
| **Maker vs Taker fee** | Maker (GTC/GTD) 免費；Taker (FOK/FAK) 收費 `C × feeRate × p × (1-p)` |
| **Partial fill 整數除法** | 為何訂 6 股實際收 5.9948 股，不是 bug 是 on-chain 算術特性 |
| **Price to Beat / Gap** | 5 分鐘市場核心參數 |
| **Chainlink price feed** | 5 分鐘市場 resolution 機制 |
| **Lifecycle architecture** | 引擎核心設計，start→run→end 狀態機 |
| **AI 不能直接寫 strategy** | 但能規劃架構、寫 skeleton、做 visualization |

---

## 作者背景

> **Aleiah @AleiahLock**
> 
> Sport Prediction market hustler @Polymarket | Ai guru | Claude master

作者**自己揭露**了重要 caveat：

> *"If you are wondering whether this has been profitable, I have made a few hundred dollars from it."*
> 「如果你想知道有沒有賺錢，我從中賺了幾百美元。」

**這不是「**賺大錢**」case study**，是「**工程探索**」case study。作者**有全職工作**，主要週末做。**目標是學習 + 探索**，不是成為 active trader。

**這對讀者更有價值**——你看到的是真實的工程旅程，不是 hype 過的「**月入百萬**」廣告。

---

## 真實「賺錢」期望管理

> *"What worked three days ago, fails today, so you need to constantly look for new patterns and identify whatever edge you can find."*
>
> 「三天前 work 的今天不 work——你要不斷找新 pattern。」

**Polymarket BTC 5-min 不是 ATM**：
- 它是 zero-sum（所有玩家加起來零和，加 fee 是 negative-sum）
- 大多數人虧錢
- 少數人靠 edge 賺
- 「**top traders cashed out over $22M**」是極少數
- 多數人「**百元級**」（如作者）

**讀本指南學的是工程能力，不是賺錢承諾**。

---

## 對應的 GitHub repo

🎯 **[KaustubhPatange/polymarket-trade-engine](https://github.com/KaustubhPatange/polymarket-trade-engine)**

| 統計 | 數字 |
|---|---|
| Stars | 259（成長中）|
| Forks | 66 |
| License | MIT（可商用）|
| 主要文檔 | [LEARNING.md](https://github.com/KaustubhPatange/polymarket-trade-engine/blob/master/docs/LEARNING.md)（極詳細的 Polymarket 解剖）|

**注意**：作者 Aleiah 在 article 中說：

> *"The repository is the public-facing version of the engine and regularly syncs from my private repo. The only difference is the strategies: the public version ships with test strategies, while my private repo contains the actual strategies I trade with."*

**Public repo 不含實際 strategy**，只有 test strategies。Strategy 是 alpha 不公開。

---

## 心智模型：兩個 engine 演進

```
v1: late-entry (event-driven)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

[Order book 即時更新]
       ↓
[Signal: RSI / ATR / cross-source price divergence]
       ↓
[Buy → hold to resolution]
       ↓
[Exit only on stop loss]

      ↓ 問題：95% 勝率但 5% 損失大
       ↓ 沒 buy-and-sell 能力
       ↓ 沒 simulation 系統

v2: early-bird (lifecycle-based)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

每個 market 是 lifecycle：
  start → run → end → compute PnL

引擎 = orchestrator
策略 = 函數，使用引擎 API
模擬系統 = 鏡像真實 latency / partial fills / order cancellation

可 buy 也可 sell
有 exit signal 而非 hold-to-resolve
```

---

## 譯註者觀察

這篇 article 在中文圈幾乎沒人解析。**它的價值不在「**Polymarket 賺錢秘訣**」**，而在：

1. **預測市場底層工程的完整解剖**（很難找到的中文資料）
2. **AI 輔助複雜系統開發的真實過程**（Claude Code Opus 4.6 實戰）
3. **Engine v1 → v2 重構的教訓**（過度依賴 win rate / 缺乏 buy-and-sell / 缺乏 simulation）
4. **誠實的期望管理**（「賺了幾百美元」+「what worked 3 天前 今天不 work」）

跟 vinshub 已有的 [量化開源工具棧](https://github.com/vins-hub/algo-trading-oss-stack-zh) 構成「**傳統量化 + 預測市場**」的雙翼。

---

## 修正歷史

| 版本 | 日期 | 動作 |
|---|---|---|
| v1.0 | 2026-05-19 | 第一版，**已用 gstack/browse 實際載入原文 + LEARNING.md 確認**，無 paraphrase 風險 |

---

## 接下來

➡️ [Chapter 00: 原文完整對照](content/00-original-article.md) — Aleiah 原文 + 完整中譯（強烈建議先讀）

或

➡️ [Chapter 01: 預測市場 101](content/01-prediction-markets-101.md)
