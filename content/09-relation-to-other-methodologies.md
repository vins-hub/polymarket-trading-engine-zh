[← 回 README](../README.md) · [← Ch 08](08-strategy-insights.md)

# 第 09 章：跟其他方法論的關聯

> **核心句**：Aleiah 的 Polymarket engine 案例橫跨 vinshub 已有的 4 條方法論——12-factor agents 的 control flow、+HTML 的視覺化、Ratchet 的測試紀律、Jason 的工具棧 abstraction。整合理解，你不只學會做 Polymarket bot，學會做任何 production-grade AI 量化系統。

---

## vinshub 5 條方法論（含本指南）

| Repo | 提出者 | 角色 |
|---|---|---|
| [12-factor agents](https://github.com/vins-hub/12-factor-agents-zh) | Dex Horthy | 怎麼**建造**可控 AI 應用 |
| [+HTML output](https://github.com/vins-hub/karpathy-structure-as-html-zh) | Karpathy / Thariq | 怎麼**呈現** LLM 輸出 |
| [Complexity Ratchet × 90%](https://github.com/vins-hub/garrytan-complexity-ratchet-zh) | Garry Tan | 怎麼**驗證** AI 產出 |
| [量化開源工具棧](https://github.com/vins-hub/algo-trading-oss-stack-zh) | Jason Zhu | 量化交易需要哪些工具 |
| **本指南：Polymarket BTC engine** | **Aleiah** | **預測市場交易引擎的工程實踐** |

每一條解一個問題。**5 條合起來涵蓋 production-grade AI 量化系統的所有層面**。

---

## Polymarket bot 怎麼套上 12-factor agents

Aleiah 設計 v2 early-bird 時，**實際上應用了 12-factor 多條原則**，雖然他沒明說：

### Factor 8（Own your control flow）

> Engine 是 orchestrator，**完全擁有 control flow**。

Aleiah 自己寫 lifecycle state machine，不用 framework 默認 loop。**對應 [Factor 8 - Own Your Control Flow](https://github.com/vins-hub/12-factor-agents-zh/blob/master/content/factor-08-own-your-control-flow.md)** 完全一致。

### Factor 5（Unify execution state and business state）

> 每個 market lifecycle 把所有 state 合一：position / order / log / pnl。

對應 [Factor 5](https://github.com/vins-hub/12-factor-agents-zh/blob/master/content/factor-05-unify-execution-state.md) 的「**Thread 統一狀態**」。

### Factor 6（Launch/Pause/Resume with simple APIs）

> Engine API: `engine.start()`、`engine.stop()`、`engine.pause()`、`engine.resume()`

對應 [Factor 6](https://github.com/vins-hub/12-factor-agents-zh/blob/master/content/factor-06-launch-pause-resume.md)。

### Factor 9（Compact errors into context window）

> Logging system 把錯誤壓進 strategy 可讀的 log，下次 iteration 看得到。

對應 [Factor 9](https://github.com/vins-hub/12-factor-agents-zh/blob/master/content/factor-09-compact-errors.md)。

### Factor 10（Small, focused agents）

> 每個 strategy 只做一件事，5-10 step。Engine 跑多個 strategy 並行。

對應 [Factor 10](https://github.com/vins-hub/12-factor-agents-zh/blob/master/content/factor-10-small-focused-agents.md)。

### Factor 12（Stateless reducer）

> Strategy = 函數 `(state, tick) → new_state + actions`

對應 [Factor 12](https://github.com/vins-hub/12-factor-agents-zh/blob/master/content/factor-12-stateless-reducer.md) 純函數性。

**Aleiah 實際上「**自己重新發明 12-factor 的部分原則**」**——這正是 Dex Horthy 觀察的「**12-factor 是模式總結，獨立工程師會 converge 到類似結論**」。

---

## Polymarket bot 怎麼套上 +HTML

[Ch 07](07-lifecycle-architecture.md) 提到 Claude 建議的 **chart visualization tool**：

> *It suggested building a chart visualization tool that takes existing log files and generates an interactive chart for each market window.*

**這就是 [Karpathy +HTML 方法論](https://github.com/vins-hub/karpathy-structure-as-html-zh) 的具體應用**：

| Bot 輸出 | +HTML 形式 |
|---|---|
| 每個 market 的 trade log | 互動 HTML chart |
| Daily PnL summary | HTML report（top: KPI / middle: charts / 摺疊: trade detail）|
| Strategy comparison | Tabbed HTML dashboard |
| Backtest result | Annotated HTML with metrics |

**LLM 寫的 chart visualizer**完美對應 Karpathy 「**Output is preferred as vision**」。

對應 Karpathy 的 4 級演進階梯：

```
1) raw text （bot log）
2) markdown （summary table）
3) HTML chart （Aleiah 用的 - Claude 建議）
...
n) interactive neural video
```

---

## Polymarket bot 怎麼套上 Ratchet × 90%

[Garry Tan ratchet](https://github.com/vins-hub/garrytan-complexity-ratchet-zh) 對 Polymarket bot 完全適用：

### 每個 strategy 配 3 樣（Garry 的 ratchet 機制）

| Ratchet 3 樣 | 在 Polymarket bot 的形式 |
|---|---|
| **Tests** | 每個 strategy 配 simulation backtest，**Sharpe 不能 regress** |
| **Documentation** | 每個 strategy 配 README：when work、when fail、edge source |
| **Evaluation** | Cross-source eval：在 different market regime 下表現對比 |

### CI gate

```bash
# Polymarket bot 的 CI
pytest tests/strategies/
   ↓
backtest_engine.run_all(historical='30days')
   ↓
if sharpe < baseline_sharpe * 0.95:
    block_merge()
```

### 對 Aleiah engine 的具體建議

把 ratchet 加進 [Ch 07 lifecycle 架構](07-lifecycle-architecture.md)：

```python
class Strategy:
    name: str
    docstring: str  # for ratchet documentation
    
    @property
    def baseline_sharpe(self) -> float:
        """Saved from last release - cannot regress below this"""
        return load(f'baseline/{self.name}.json')['sharpe']
    
    def on_end(self, api):
        # ... existing logic ...
        
        # Ratchet: 自動 update baseline 如果更好
        new_sharpe = api.compute_sharpe()
        if new_sharpe > self.baseline_sharpe:
            save_baseline(self.name, new_sharpe)
```

---

## Polymarket bot 怎麼套上 Jason 工具棧

[Jason 量化開源工具棧](https://github.com/vins-hub/algo-trading-oss-stack-zh) 跟 Polymarket bot 的關係：

### 共用工具

| Jason 工具棧 | Polymarket bot 可用 |
|---|---|
| **CCXT** | 拉 Binance / Coinbase 對比 BTC 價格 |
| **ta-lib / pandas-ta** | 算 RSI / ATR（雖然 5-min 不太 work，但 1-min rolling 可用）|
| **Freqtrade** | 不直接 ——Freqtrade 不支援 Polymarket |
| **Hummingbot** | 不直接 —— 同上 |
| **QuantConnect Lean** | 部分 —— Lean 可接 custom broker，理論上能接 Polymarket |
| **hftbacktest** | 模式類似 —— order book replay backtester，Polymarket simulation 概念類似 |

### Polymarket 自家 stack

Aleiah 用的 Polymarket 專用工具（不在 Jason 109 個 repo 裡）：

| 工具 | 用途 |
|---|---|
| Polymarket Python SDK | 連 Polymarket CLOB API |
| Polymarket WebSocket SDK | 即時 order book |
| Polymarket Subgraph | 歷史資料 |
| Polygon.js / web3.py | EIP-712 signing |

**Polymarket 是 109 個 repo 之外的另一個生態**——但**設計模式類似**。

---

## 完整整合：一個 production-grade Polymarket bot

把 5 條方法論全套上：

```
┌─────────────────────────────────────────────────┐
│         Polymarket BTC Bot (Production)         │
└─────────────────────────────────────────────────┘

[12-factor agents]：
   - Engine = orchestrator (Factor 8)
   - Strategy = stateless function (Factor 12)
   - Lifecycle state machine (Factor 5)
   - Logging + error compact (Factor 9)
   - Small focused strategies (Factor 10)

[Jason 工具棧]：
   - CCXT for cross-source price
   - pandas-ta for indicators
   - Polymarket SDK
   - Custom modules

[+HTML output]：
   - Chart visualization (per market window)
   - Daily PnL HTML report
   - Strategy comparison dashboard

[Ratchet × 90%]：
   - 90% test coverage
   - Mutation testing
   - Strategy baseline never regress
   - CI gate on Sharpe / drawdown

[本指南：Polymarket 內部架構知識]：
   - 5 層 stack
   - MATCHED → MINED → CONFIRMED
   - Fee 公式
   - Chainlink lag
   - 5-min market 特性

   ↓
   
[Production Polymarket bot]
   ├── 24/7 自動跑
   ├── 多 strategy 並行
   ├── Daily HTML report 自動 Slack
   ├── Strategy regression 自動阻擋
   └── 透明、可審計、可恢復、可演進
```

---

## 對你的具體建議

如果你看完 5 個 repo 想真的做 Polymarket bot：

### Phase 1（Week 1-4）：學 + 起步

1. 讀完本指南
2. 註冊 Polymarket
3. Fork [polymarket-trade-engine](https://github.com/KaustubhPatange/polymarket-trade-engine)
4. 跑 test strategies 在 simulation 模式

### Phase 2（Week 5-8）：自寫 strategy v1

1. 套上 12-factor agents 的 Factor 10（small focused）
2. 加 +HTML chart visualization
3. 加 simulation test coverage
4. Dry-run 7 天

### Phase 3（Week 9-12）：production

1. 加 Ratchet（test + doc + eval per strategy）
2. CI gate
3. Live 用最小金額（$50）
4. Daily HTML report

### Phase 4（Month 4+）：optimize

1. 加 multi-strategy + regime detector
2. 加 cross-source price arbitrage（CCXT 整合）
3. Iterate strategy（每月新 alpha）
4. 接受「**幾百美元**」是 realistic baseline

---

## 結尾：5 個 repo 的綜效

**任何一條方法論單獨用都有效。但 5 條合起來，你得到的是：**

```
過去：1 個 quant team × 1 年 → production bot
現在：1 個工程師 × 12 週 → production bot
```

**這就是 2026 個體開發者的不對稱優勢**。

> *Garry Tan 的「**護城河被填平**」 + Karpathy 的「**vision-as-output**」 + Jason 的「**109 個 repo**」 + Dex 的「**12-factor**」 + Aleiah 的「**Polymarket engine pattern**」*
> 
> *= 一個工程師可以一個季度做出 production-grade AI 量化系統*

過去這是 $5M+ 的 hedge fund project。**現在是 vinshub 5 個 repo + Claude Code subscription**。

---

## 結尾：給看到這的讀者

恭喜你讀完 vinshub 第 5 個 repo。

### 一句話帶走

> **Aleiah 的 Polymarket engine 案例不是「**怎麼賺錢**」，是「**怎麼用 Claude 工程化複雜 system**」的真實教程。**
> 
> **配上 vinshub 其他 4 個 repo，你擁有 2026 個體 AI 量化開發者的完整方法論。**

### 該做的第一步

1. Star 5 個 repo
2. 選一個你最有 unfair advantage 的方向
3. 開始

---

[← 回 README](../README.md)
