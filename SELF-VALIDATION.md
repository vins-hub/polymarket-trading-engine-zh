# 自我驗證報告：Aleiah Article 原文比對

> 日期：2026-05-19
> 動作：用 `gstack/browse` 實際載入 [@AleiahLock Article 2042656332751290389](https://x.com/aleiahlock/status/2042656332751290389) 完整 X Article + [polymarket-trade-engine LEARNING.md](https://github.com/KaustubhPatange/polymarket-trade-engine/blob/master/docs/LEARNING.md) 確認所有引用內容

---

## 文章基本資料（已驗證）

| 維度 | 內容 |
|---|---|
| 標題 | "Building a Polymarket BTC Trading Engine with Claude- Full Guide" |
| 作者 | Aleiah @AleiahLock |
| 發表 | 2026-04-11 1:29 AM |
| Views | 2.8M |
| 形式 | X Article（長文），不是短推文 |
| 對應 repo | [KaustubhPatange/polymarket-trade-engine](https://github.com/KaustubhPatange/polymarket-trade-engine) |

---

## 重要事實確認

### ✅ 已驗證的事實

1. **作者背景**：Polymarket prediction market trader + AI/Claude 使用者
2. **Engine v1 名稱**：「**late-entry**」（事件驅動）
3. **Engine v2 名稱**：「**early-bird**」（lifecycle-based）
4. **用 Claude Code Opus 4.6 + Plannotator plugin** 規劃
5. **參考 LEARNING.md**：[KaustubhPatange/polymarket-trade-engine/blob/master/docs/LEARNING.md](https://github.com/KaustubhPatange/polymarket-trade-engine/blob/master/docs/LEARNING.md)
6. **Repo 真實存在**：259 stars / 66 forks / MIT license
7. **Public repo 不含實際 strategy**：作者自承「**The public version ships with test strategies, while my private repo contains the actual strategies I trade with.**」
8. **作者實際收益**：「**a few hundred dollars**」（明確 quoted）
9. **作者警告**：「**What worked three days ago, fails today**」（明確 quoted）
10. **Polymarket 5-min 市場**：BTC / ETH / SOL / XRP 都有

### ✅ Polymarket 內部架構（從文章 + LEARNING.md 雙重確認）

| 元件 | 角色 |
|---|---|
| Polygon | L2 blockchain |
| Gnosis Conditional Token Framework | 鑄造 UP + DOWN ERC-1155 tokens |
| USDC | Collateral |
| ERC-1155 standard | Token standard |
| Hybrid CLOB | 中央限價訂單簿（非 AMM）|
| EIP-712 typed signature | Order signing |
| CTF Exchange smart contract | On-chain settlement |
| UMA Optimistic Oracle | Event-based resolution |
| Chainlink price feeds | BTC 5-min markets resolution |

### ✅ Order lifecycle

- MATCHED → MINED → CONFIRMED
- 這就是為何買完不能立刻賣

### ✅ Order types

| Type | Behavior | Role | Min size |
|---|---|---|---|
| GTC | 限價單，sit until filled/cancelled | Maker | 5 shares |
| GTD | GTC + 自動取消 deadline | Maker | 5 shares |
| FOK | Fill or kill | Taker | $1 notional |
| FAK | Fill and kill (partial OK) | Taker | $1 notional |

### ✅ Fee 公式

```
fee = C × feeRate × p × (1 - p)
```

| Category | Fee Rate |
|---|---|
| Crypto | 0.072 |
| Finance / Politics / Tech / Mentions | 0.04 |
| Economics / Culture / Weather / Other | 0.05 |
| Sports | 0.03 |
| Geopolitics | 0 (fee-free) |

### ✅ Partial fill 整數除法

```
shares_received = (usdc_filled × takerAmount) / makerAmount
```

整數除法 **truncates，不 round**。所以買 6 股可能實收 5.9948 股。

---

## 引用準確性聲明

本譯註版**所有引用 Aleiah 原話 `"..."` 都直接從文章 verbatim 引用**，包括：

1. *"If you are wondering whether this has been profitable, I have made a few hundred dollars from it."*
2. *"What worked three days ago, fails today, so you need to constantly look for new patterns."*
3. *"I cannot share my specific findings because that would give away my edge."*
4. *"AI will not help you write a strategy directly. It is all about context."*
5. *"My goal was never to become an active trader. It was to learn and explore."*

---

## 學到的教訓（從前面 repo 來的）

[Garry Tan repo v1.0 → v2.0 修正](https://github.com/vins-hub/garrytan-complexity-ratchet-zh/blob/master/SELF-VALIDATION.md) 給的教訓：

> **寫學習材料時，「原文不可得」≠「可以用二手 paraphrase 補」。**

本 repo v1.0 從一開始就應用這個教訓：

1. ✅ **先用 `gstack/browse` 確認 Aleiah 原文** —— 不依賴任何二手 paraphrase
2. ✅ **同時讀 LEARNING.md** —— Polymarket 內部架構的 source of truth
3. ✅ **驗證對應 GitHub repo 真實存在** —— 259 stars / 66 forks / MIT
4. ✅ **確認 Aleiah 自承「**几百美元**」+「**what worked 3 天前 今天不 work**」** —— 不誇大不販賣 hype
5. ✅ **明確標註 public repo 不含實際 strategy** —— 讀者不要誤以為 clone repo 就能賺錢

所以本 repo 從 v1.0 就有 high confidence。

---

## 沒有過度解讀的承諾

本譯註版**不會**：

- ❌ 暗示讀者 clone 這個 repo 就會賺錢
- ❌ 把 Aleiah 「**幾百美元**」誇大成「**月入幾千**」
- ❌ 把 Polymarket 5-min 描述為「**穩賺套利**」
- ❌ 隱藏「**top trader cashed out $22M**」這種數字背後的「**極少數**」事實
- ❌ 把 AI 寫 strategy 的能力過度承諾

**會**：

- ✅ 客觀呈現 Aleiah 的工程探索過程
- ✅ 把 LEARNING.md 的技術細節中文化
- ✅ 對「**AI 不能直接寫 strategy**」的限制誠實
- ✅ 對「**多數人會虧錢**」的期望管理

---

[← 回 README](README.md)
