[← 回 README](../README.md) · [← Ch 06](06-rebuild-with-claude.md)

# 第 07 章：Lifecycle 架構 — early-bird Engine 完整設計

> **核心句**：v2 引擎 early-bird 的核心抽象是「**market 是一個 lifecycle**」。Engine = orchestrator，Strategy = 函數使用 engine API。這個設計把 v1 的 4 個限制全解了。

---

## 為何叫 "early-bird"

> *You always start in a future market slot, **at least one ahead of the current one**, which is why I named it "early-bird."*
>
> *At no point can you start the engine in the current market.*

```
時間軸：

   現在的 market         next market         next+1 market
   (t=0~300s)            (t=300~600s)        (t=600~900s)
   [running]             [not yet open]      [not yet open]
   
   ↓
   不能在這裡 start    ←  你的 bot 必須在這之前 init
                          (early bird)
```

**為何這設計**：
- 5-min market 已開始時，order placement 已限期 ~270s
- 在 t=290s 才 init bot 等於沒時間執行任何 strategy
- 必須 **前一個 cycle 就 prepare 好下個 cycle**

---

## Core Abstraction：Market Lifecycle

每個 market 是一個 lifecycle，經過 3 個 state：

```
[start] → [run] → [end]
```

```python
class MarketLifecycle:
    def __init__(self, market_id, strategy_name):
        self.market_id = market_id
        self.state = 'created'
        self.strategy = create_strategy(strategy_name)
    
    def transition_to_start(self):
        """Market 即將開盤"""
        self.state = 'start'
        self.strategy.on_start(self.engine_api)
    
    def transition_to_run(self):
        """Market 開盤了"""
        self.state = 'run'
        self.strategy.on_run(self.engine_api)
    
    def transition_to_end(self):
        """Market 結束 + 結算"""
        self.state = 'end'
        self.strategy.on_end(self.engine_api)
        pnl = self.compute_pnl()
        self.notify_engine_complete(pnl)
```

---

## Engine = Orchestrator

Engine 的職責不是「**做 trading**」，是「**管理 multiple market lifecycle**」：

```python
class Engine:
    def __init__(self):
        self.active_markets = {}  # market_id → MarketLifecycle
        self.event_loop = ...
    
    def run(self):
        while True:
            # 偵測新 market 即將開盤
            for upcoming in self.poll_upcoming_markets():
                # 預先建立 lifecycle（early-bird）
                lifecycle = MarketLifecycle(upcoming.id, strategy=...)
                self.active_markets[upcoming.id] = lifecycle
                lifecycle.transition_to_start()
            
            # 偵測 market 開盤
            for market in self.poll_opening_markets():
                self.active_markets[market.id].transition_to_run()
            
            # 偵測 market 結束
            for market in self.poll_closing_markets():
                self.active_markets[market.id].transition_to_end()
            
            self.cleanup_completed_markets()
```

---

## Strategy = Function with Engine API

> *Each market runs **exactly one strategy** when it is created. You pass a parameter specifying which strategy you want to run.*

> *A strategy is simply a function that uses these APIs to place buy and sell orders.*

Strategy 介面：

```python
class Strategy:
    def on_start(self, api):
        """Market 還沒開，這裡 setup state"""
        pass
    
    def on_run(self, api):
        """Market 進行中，這裡 trade"""
        # 用 api.order_book, api.btc_price, api.gap 等
        # 用 api.place_order(), api.cancel_order() 等
        pass
    
    def on_tick(self, api):
        """Order book 有更新時觸發"""
        # 你的 alpha 邏輯
        pass
    
    def on_end(self, api):
        """Market 結束，cleanup"""
        # redeem winning shares 等
        pass
```

### Strategy 範例（pseudocode）

```python
class MyMicrostructureStrategy(Strategy):
    def on_start(self, api):
        self.entered = False
        self.entry_price = None
    
    def on_tick(self, api):
        ob = api.get_order_book()
        gap = api.get_gap()
        binance = api.get_external_price('binance')
        chainlink = api.get_chainlink_price()
        divergence = (binance - chainlink) / chainlink
        
        # Entry：cross-source divergence 信號
        if not self.entered and divergence > 0.001:
            self.entered = True
            self.entry_price = ob.best_ask
            api.place_order(side='BUY', token='UP', 
                          price=ob.best_ask, size=10, type='FAK')
        
        # Exit：利潤夠就 sell
        if self.entered:
            current_bid = ob.best_bid
            profit = current_bid - self.entry_price
            if profit > 0.05:  # 5 cents 利潤就 exit
                api.place_order(side='SELL', token='UP',
                              price=current_bid, size=10, type='FAK')
                self.entered = False
            
            # Time-based exit：剩 60 秒強制 exit
            if api.time_remaining() < 60:
                api.place_order(side='SELL', token='UP',
                              price=current_bid, size=10, type='FAK')
                self.entered = False
```

**注意這個 strategy 解決了 v1 的所有缺陷**：

- ✅ Buy-and-sell（不 hold to resolution）
- ✅ Exit signal 而非只有 stop loss
- ✅ 函數形式，跟 engine 解耦
- ✅ 用 engine API（簡單）

---

## Engine API

Engine 暴露給 strategy 的 API（推測自原文）：

### 讀資料

```python
api.get_order_book() → OrderBook
api.get_gap() → float  # current - price_to_beat
api.get_external_price('binance') → float
api.get_chainlink_price() → float
api.get_time_remaining() → int  # seconds until market close
api.get_my_position() → Position
api.get_my_balance() → Balance
```

### 下單

```python
api.place_order(side, token, price, size, type='FAK') → OrderResult
api.cancel_order(order_id) → bool
api.cancel_all_orders() → int  # count cancelled
```

### 高層

```python
api.flatten_position() → bool  # 一鍵 close 所有持倉
api.log(message, level='info')  # 寫進 strategy log
```

### Simulation API

```python
api.is_simulation() → bool  # 區分 simulation vs live
api.advance_time(seconds)  # 模擬時跳時間
```

---

## Simulation System

v1 的核心缺陷之一是「**沒 simulation**」。v2 的 simulation 必須模擬：

| 真實條件 | Simulation 怎麼處理 |
|---|---|
| Network latency | 模擬 50-500ms random latency |
| Partial fills | 模擬「**只 fill 一部分**」 |
| Order cancellation | 模擬交易所 reject |
| MATCHED → CONFIRMED 10-30s | 模擬這 10-30s delay |
| Fee 公式 | 套用真實 `C × feeRate × p × (1-p)` |
| Integer division | 模擬 truncate 損失 |
| Order book replay | 用真實歷史 order book 重播 |

### Simulation 的設計（推測）

```python
class Simulator:
    def __init__(self, historical_data_path):
        self.historical_data = load(historical_data_path)
        self.current_time = 0
        self.paper_balance = 1000.0  # USDC
        self.paper_positions = {}
    
    def simulate_order(self, side, price, size):
        # 1. Latency
        time.sleep(random.uniform(0.05, 0.5))
        
        # 2. Check order book at current time
        ob = self.historical_data.order_book_at(self.current_time)
        
        # 3. Match against book
        filled, avg_price = self.match(side, price, size, ob)
        
        # 4. Fee 計算
        fee = filled * 0.072 * avg_price * (1 - avg_price)
        
        # 5. Integer division truncation
        net_shares = floor(filled * (1 - fee_pct), precision=4)
        
        # 6. Update paper balance
        # ...
        
        return OrderResult(filled=net_shares, price=avg_price, fee=fee)
```

**完整模擬讓 strategy iteration 不用真錢**。

---

## Chart Visualization Tool

Claude 主動建議的：

> *It suggested building a chart visualization tool that takes existing log files and generates an interactive chart for each market window.*

```
[log file from a market]
   ↓
[chart visualizer reads log]
   ↓
[interactive HTML chart]
   ├── Top: BTC price over 5 minutes
   ├── Middle: Order book depth heatmap
   ├── Bottom: PnL over time
   └── Markers: 你的 entry / exit points
```

**這個工具是 strategy debugging 的神器**——「**為何這筆失敗？**」一眼看到。

呼應 [Karpathy +HTML 方法論](https://github.com/vins-hub/karpathy-structure-as-html-zh)：把 LLM 輸出 / log 視覺化成 HTML 是現代 dev 必備。

---

## Lifecycle 設計的 implication

### Implication 1：可以同時跑多 market

```python
engine.active_markets = {
    'market_001': lifecycle_with_strategy_A,
    'market_002': lifecycle_with_strategy_B,
    'market_003': lifecycle_with_strategy_A,
}
```

多個 market 各自獨立 lifecycle，互不干擾。

### Implication 2：可以一次跑多 strategy 比較

```python
# 給同一個 market 跑 N 個 strategy
for strategy in ['rsi_v1', 'rsi_v2', 'cross_source_v1', 'control']:
    lifecycle = MarketLifecycle(market_id, strategy=strategy)
    # 在 simulation 模式跑，比較哪個 PnL 高
```

### Implication 3：可以 paper-trade 跟 live 同時

```python
# 同一個 strategy 雙跑
simulation_engine.run(strategy=my_strat, mode='simulation')
live_engine.run(strategy=my_strat, mode='live')

# 對比 PnL，看 simulation 多接近 reality
```

### Implication 4：可以 backtest

```python
# Replay 過去 30 天歷史 order book
backtest_engine.run(strategy=my_strat, 
                    start='2026-04-01', 
                    end='2026-04-30')
```

**這 4 個 implication 是 v1 完全做不到的**——因為 v1 strategy 跟 engine 緊耦合。

---

## 完整 v2 對 v1 的對照

| 維度 | v1 late-entry | v2 early-bird |
|---|---|---|
| 啟動時機 | 任意時刻 | 必須在 current market 前 |
| Strategy/Engine | 緊耦合 | 解耦（strategy = 函數）|
| Buy-and-sell | ❌ | ✅ |
| Exit signal | 只有 stop loss | 可任意 exit logic |
| Simulation | ❌ | ✅ |
| Backtest | ❌ | ✅ via simulation engine |
| 多 strategy 並行 | ❌ | ✅ |
| Chart 可視化 | ❌ | ✅ |
| 抽象 | Ad-hoc | Lifecycle state machine |

**從 v1 到 v2 是完全重寫**，不是 incremental。

---

## 為何「**完全重寫**」是對的

過去人常說「**重寫不如重構**」。**但對 v1 這種「**設計根本不對**」的 case，重寫才對**。

Aleiah 文章暗示：

> *I did not know how to get started or how to make the engine extensible.*

**v1 沒考慮 extensibility**。要從不可 extensible 改到可 extensible，**改的成本 > 重寫**。

跟 [Garry Tan 「**Software is squishy now**」](https://github.com/vins-hub/garrytan-complexity-ratchet-zh) 呼應：AI agent 時代，重寫便宜，不要被「**重構優於重寫**」舊智慧綁死。

---

## 本章小結

| 概念 | 為何重要 |
|---|---|
| Lifecycle state machine (start→run→end) | 核心抽象 |
| Engine = orchestrator, Strategy = function | 解耦讓 reuse |
| Engine API 集中 plumbing | Strategy 簡潔 |
| Simulation 模擬真實條件 | 不燒真錢 iterate |
| Chart visualization | Debug 神器 |
| 同時多 market / 多 strategy / paper + live | v1 做不到 |
| 「**重寫 > 重構**」對根本錯誤的 system | AI 時代 cost 已變 |

---

## 接下來

➡️ [Chapter 08: 邊角策略與 exit signal](08-strategy-insights.md) — Aleiah 對 strategy 的 meta 觀察
