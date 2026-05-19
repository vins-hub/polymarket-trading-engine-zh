[← 回 README](../README.md) · [← Ch 01](01-prediction-markets-101.md)

# 第 02 章：Polymarket 內部架構完整解剖

> **核心句**：Polymarket 的 5 層 stack — Application / Service / Protocol / Settlement / Resolution — 是 production-grade 預測市場的最完整公開設計。要寫 bot 就必須懂這 5 層，因為每層都會影響你的 order 行為。

---

## 完整 stack 圖（從 LEARNING.md 原文）

```
┌─────────────────────────────────────────────────┐
│              Application Layer                   │
│         (Web UI, Mobile, Trading Bots)           │
├─────────────────────────────────────────────────┤
│              Service Layer                       │
│       (CLOB API, Data API, Gamma API)            │
│     Off-chain order matching, EIP-712 signing    │
├─────────────────────────────────────────────────┤
│              Protocol Layer                      │
│   ┌──────────────┬──────────┬────────────────┐   │
│   │ CTF Exchange │ CTF Core │  USDC Token    │   │
│   │  (Swaps)     │ (Mint/   │  (Collateral)  │   │
│   │              │  Redeem) │                │   │
│   └──────────────┴──────────┴────────────────┘   │
├─────────────────────────────────────────────────┤
│              Settlement Layer                    │
│                 Polygon                          │
│      (L2 scaling, negligible gas fees)           │
├─────────────────────────────────────────────────┤
│              Resolution Layer                    │
│    Chainlink (price feeds) / UMA (event-based)   │
│      (Market outcome verification)               │
└─────────────────────────────────────────────────┘
```

---

## Layer 1：Application Layer

**包含**：
- [polymarket.com](https://polymarket.com) Web UI
- Polymarket mobile app
- **你的 trading bot**

**對 bot 開發者意義**：你寫的 bot 跟 Polymarket Web UI 在同一層——你 access 的是同樣的 service API。

---

## Layer 2：Service Layer

**包含**：

### CLOB API（最重要）

- 訂單下單、取消、查詢
- Off-chain matching engine
- EIP-712 typed signature 處理

```python
# 偽代碼：放單流程
order = {
    "side": "BUY",
    "price": 0.55,
    "size": 100,
    "marketId": "0x...",
    "orderType": "GTC"
}

# 1. Bot 用私鑰 EIP-712 簽名
signature = sign_eip712(order, private_key)

# 2. POST 到 CLOB API
response = clob_api.post_order(order, signature)

# 3. CLOB 把訂單放進 off-chain order book
# 4. Matching engine 媒合
# 5. 媒合成功後送上 Polygon
```

### Data API

抓 market 資訊：
- Active markets 列表
- Market 細節（Price to Beat / endTime / volume）
- 歷史 OHLCV
- 你的 portfolio / positions

### Gamma API

更高層的 metadata：
- Market category
- Tag / description
- 統計

---

## Layer 3：Protocol Layer

這層是 Polymarket 設計最巧妙的部分。**3 個合約**：

### CTF Core（Conditional Token Framework）

來自 Gnosis 開源的 CTF。職責：

- **Mint**：你存入 USDC，CTF 鑄造 UP + DOWN 兩個 ERC-1155 token
- **Redeem**：UP + DOWN 完整 set 可以換回 USDC（1 USDC ↔ 1 set）

```
你存 100 USDC
       ↓
CTF Core mint:
- 100 UP tokens
- 100 DOWN tokens
       ↓
你交易這些 token（買賣其中一邊或兩邊）
       ↓
Market resolve:
- UP 贏：100 UP tokens ↔ 100 USDC
- DOWN 贏：100 DOWN tokens ↔ 100 USDC
- 完整 set 永遠 ↔ 100 USDC
```

**為何這設計**：套利常數。如果 UP @ $0.6 + DOWN @ $0.5（合計 $1.1），任何人可以 mint 一 set @ $1，賣 UP+DOWN @ $1.1，淨賺 $0.1。**Arbitrage 把價格拉回 sum = $1**。

### CTF Exchange

職責：撮合 ERC-1155 token 的 swap。

當 off-chain matching engine 媒合到 buy + sell，把已簽好的 order pair 送進 CTF Exchange。CTF Exchange:
- 驗證雙方 EIP-712 signature
- atomic 執行 token + USDC swap
- 記錄交易

**這就是「**MATCHED → MINED → CONFIRMED**」**的具體實現。

### USDC Token

Polygon 上的 USDC，作為**唯一 collateral**。所有 trade 結算用 USDC。

---

## Layer 4：Settlement Layer — Polygon

Polymarket 為何選 Polygon 而不是 Ethereum L1？

| 維度 | Ethereum L1 | Polygon |
|---|---|---|
| Gas 費 | $5-50/tx | **< $0.01/tx** |
| 確認時間 | 12-30s | 2-3s |
| 安全性 | 最高 | 接受（PoS + checkpoint to L1）|

對「**每 5 分鐘新 market、每分鐘多筆訂單**」的場景，Polygon 是唯一可行選擇。L1 一筆 gas 就吃掉訂單利潤。

**對 bot 影響**：
- 你不用擔心 gas 費破產
- 但要懂 Polygon RPC 與 L1 不同
- 一些工具（Etherscan）要換成 Polygonscan

---

## Layer 5：Resolution Layer

「**Market 結束時，誰決定 UP 還是 DOWN 贏？**」這層處理。

### UMA Optimistic Oracle（事件結算）

用途：政治 / 體育 / 新聞事件 market

工作機制：

```
1. Market 結束時間到
   ↓
2. 任何人可以「propose」結果（質押 token）
   ↓
3. Challenge window 開啟（幾小時）
   ↓
4. 沒人 dispute → 自動接受
   ↓
5. 有人 dispute → 升級到 UMA token holders 投票
   ↓
6. 投票結果決定 final outcome
```

**優點**：去中心化、可處理主觀事件
**缺點**：**慢**（幾小時）+ 可能 manipulate（token holder 共謀）

### Chainlink Price Feeds（價格結算）

用途：**BTC / ETH / SOL / XRP 5 分鐘市場**

工作機制：

```
Market 結束時：
   ↓
Smart contract 讀 Chainlink price feed
   ↓
Chainlink price feed = 多交易所聚合中位數
   ↓
比較 final price vs Price to Beat
   ↓
自動 settle（fully automated, trustless）
```

**優點**：
- **秒級結算**
- 無人類介入
- 客觀（純數字）
- 無 manipulation 風險（聚合多交易所）

**缺點**：
- 只能用於有 Chainlink feed 的資產
- 依賴 Chainlink 整體可靠性

**Aleiah 文章專注 5-min BTC，因為 Chainlink 結算又快又自動，bot 友善**。

---

## 對 Bot 開發者的實用 implication

### Implication 1：訂單從你送出到 confirm，有 latency

```
你 click "buy"
   ↓
EIP-712 sign
   ↓ (< 100ms)
POST to CLOB API
   ↓ (off-chain matching, 50-500ms)
MATCHED
   ↓
Submit to Polygon
   ↓ (2-3s, MINED)
Block confirmed
   ↓ (10-30s, CONFIRMED)
你的 token 在 wallet
```

**Total: 12-30 秒從下單到能再用 token**。

**Bot 必須處理這段「**已下單但 share 還沒到帳**」的狀態**。

### Implication 2：買完不能立刻賣

承接上面：你買 100 UP @ $0.55。送上鏈但還 MINED 狀態時，**你的 wallet 還沒有 100 UP token**。如果 strategy 要「**買完馬上賣**」，會 fail。

Aleiah 寫的：

> *"This is also the reason why shares are not instantly available to sell after a buy."*

### Implication 3：5 分鐘窗口內可能來不及做完整 cycle

```
Market 開（t=0s）
t=10s: 你下單買
t=25s: CONFIRMED，share 到帳
t=180s: 你想 sell
t=195s: CONFIRMED，USDC 到帳
t=300s: Market resolve（如果你還在 hold）
```

如果你在 t=280s 才下 buy，**買完還沒 confirmed market 已 resolve**——你可能拿到 share 但 market 已結算（贏輸看 final price）。

**Bot 必須設計「**最晚下單時間**」buffer**。

### Implication 4：FOK / FAK 比 GTC 安全（但收 fee）

| Order Type | Maker/Taker | Fee | 何時用 |
|---|---|---|---|
| GTC | Maker (free) | 0 | 願意等 / 提供流動性 |
| GTD | Maker (free) | 0 | GTC + 自動 cancel 時間 |
| **FOK** | Taker | C × feeRate × p × (1-p) | 立刻要全部 fill |
| **FAK** | Taker | 同 | 立刻要 fill，剩餘 kill |

對 bot：**5 分鐘短限制下，多數時候用 FAK**（要立刻有 fill 才能 exit）。

詳見 [Ch 03 訂單簿機制](03-order-book-mechanics.md)。

---

## 完整 stack 對「**你能做什麼**」的 implication

| Bot 動作 | 對應 layer | 你需要懂 |
|---|---|---|
| 連 Polymarket | Application | HTTP + WebSocket |
| 抓 market list | Service (Data API) | REST API |
| 訂閱 order book | Service (CLOB WebSocket) | WebSocket |
| 下訂單 | Service → Protocol | EIP-712 signing |
| 訂單 confirm | Settlement (Polygon) | Block confirmation |
| 知道贏輸 | Resolution (Chainlink) | Price feed mechanism |
| Redeem 贏的 share | Protocol (CTF Core) | Token redemption |

**你 bot 寫的時候，每一層都會碰到**。

---

## 為何理解這 5 層改變一切

很多人寫 Polymarket bot 把它當 Binance bot 簡化看（「**就 buy/sell 嘛**」）。**寫到後面 bug 滿天飛**：
- 為何 buy 後 1 秒就 sell 會 fail？→ MATCHED 未 CONFIRMED
- 為何贏了 share 不自動換 USDC？→ 必須 explicit redeem
- 為何 fee 不固定？→ `C × feeRate × p × (1-p)` 公式
- 為何 FOK rejected 但 FAK OK？→ FOK 要 100% fill, FAK 部分 OK

**理解 5 層架構，這些都變預期內**。

---

## 本章小結

| Layer | 對 bot 影響 |
|---|---|
| Application | 你 bot 在這層運作 |
| Service (CLOB API) | 訂單入口 + WebSocket |
| Protocol (CTF) | UP+DOWN token、套利常數 |
| Settlement (Polygon) | 10-30 秒 confirm latency |
| Resolution (Chainlink) | 5-min market 自動結算 |

5 層通透 = 寫 bot 不會在 plumbing 卡住。

---

## 接下來

➡️ [Chapter 03: 訂單簿機制](03-order-book-mechanics.md) — Bids/Asks/Spread/Maker-Taker/Fees/Partial fills
