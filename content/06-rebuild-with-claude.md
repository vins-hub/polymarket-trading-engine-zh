[← 回 README](../README.md) · [← Ch 05](05-engine-v1-late-entry.md)

# 第 06 章：用 Claude 重新設計 — Opus 4.6 + Plannotator 工作流

> **核心句**：Aleiah 用 Claude Code (Opus 4.6) + Plannotator plugin 規劃 v2 引擎。這是「**AI 輔助複雜系統設計**」少數公開的真實案例。本章拆解他的工作流——AI 該做什麼、人類該做什麼、iteration 怎麼進行。

---

## Aleiah 用的工具

> *I used **Claude Code (Opus 4.6)** to plan the engine architecture, focusing on how to make it extensible and how simulation would work.*

> *I used the **Plannotator plugin** to plan with Claude, which provides a clean UI where you can read through the plan and give feedback to the agent.*

| 工具 | 角色 |
|---|---|
| **Claude Code** | Anthropic 的 CLI/IDE coding agent |
| **Opus 4.6** | 當時最強推理 model（v8.x 系列）|
| **Plannotator plugin** | Claude Code plugin，提供 plan-review UI + 回饋介面 |

**Plannotator**：讓 Claude 寫 plan、UI 顯示給人類讀、人類給 feedback、Claude 修 plan 的循環。**比純 chat 更結構化**。

---

## 「**Plan with Claude**」的具體流程

```
Phase 1: 人類給 high-level goal
  ↓
  「我要重寫 engine，extensible，有 simulation 系統」
  ↓
Phase 2: Claude 生成初版 plan
  ↓
  Plannotator UI 顯示 plan
  ↓
Phase 3: 人類 review，給 feedback
  ↓
  「lifecycle 怎麼設計？」「simulation 要模擬什麼？」
  ↓
Phase 4: Claude 改 plan
  ↓
  返回 Phase 2 → 多輪 iteration
  ↓
Phase 5: 確認最終架構
  ↓
  「就這個架構，請寫 skeleton」
  ↓
Phase 6: Claude 寫 skeleton code
  ↓
  人類 review、改、補強
```

關鍵 quote：

> *After several rounds of back and forth, we arrived at a final architecture that I was confident in.*

「**幾輪 back-and-forth**」是核心——**不是「給 Claude 一個 prompt 拿到 final answer**」，是**人類與 AI 共同 iterate**。

---

## Claude 在這個過程做了什麼

Aleiah 明確列出 Claude 的貢獻：

### 1. 規劃架構

> *I used Claude Code (Opus 4.6) to plan the engine architecture, focusing on how to make it extensible and how simulation would work.*

Claude 提案：
- Lifecycle-based 設計（start → run → end）
- Strategy 作為「**用 engine API 的函數**」
- Engine 作為 orchestrator
- 模擬系統包含 latency / partial fills / cancellation

### 2. 寫 initial skeleton

> *Once the planning was done, I asked Claude to create an initial skeleton based on this architecture, which it did quite well, including the simulation code.*

Claude 寫出：
- Engine 核心 class
- Market lifecycle state machine
- Strategy interface
- Simulation framework

### 3. 建議 chart visualization

> *It suggested building a chart visualization tool that takes existing log files and generates an interactive chart for each market window.*

**Claude 主動建議**：不只寫 code，還建議 missing 的工具。

### 4. 實作 logging system

> *I also knew I needed a solid logging system... Claude helped with both the planning and implementation here as well.*

---

## 人類在這個過程做什麼

從 v1 教訓 → v2 需求 → Claude 不知道的部分由人類提供：

### 1. 提供領域知識

Claude 不知道 Polymarket 的：
- MATCHED → MINED → CONFIRMED lifecycle
- Partial fill 整數除法
- Fee 公式
- Chainlink lag

**這些 Aleiah 必須告訴 Claude**，不然 plan 會有 bug。

### 2. 把 v1 教訓轉成 v2 需求

[Ch 05](05-engine-v1-late-entry.md) 的 4 個限制是 v2 的 input：
1. 必須 buy-and-sell
2. 必須有 simulation
3. 必須模擬真實條件
4. 必須抽象 strategy/engine

**Aleiah 拿這 4 條給 Claude，Claude 才能設計對應方案**。

### 3. Review plan、給 feedback

> *Plannotator plugin... provides a clean UI where you can read through the plan and give feedback to the agent.*

「**Several rounds back and forth**」就是這個 review-feedback 循環。

### 4. 最終 judgment

> *We arrived at a final architecture that I was confident in.*

「**confidence**」是人類的責任——Claude 提案，人類 sign-off。

---

## AI 不能幫你做的部分

Aleiah 在文章結尾 explicitly 講：

> *One thing worth mentioning is that **AI will not help you write a strategy directly. It is all about context.***

> *If you train a model on specific metrics like order book movements, gap behavior, and price divergence, you could potentially ask it to generate a strategy. **That is an experiment I want to try, but it is something for another time.***

| AI 能做 | AI 做不到 |
|---|---|
| 規劃架構 | 寫 trading strategy |
| 寫 boilerplate code | 找 alpha |
| 寫 simulation | 知道 microstructure 哪裡有 edge |
| 寫 logging | 判斷哪個 pattern 在哪個時段 work |
| 建議工具 | 評估 risk-adjusted return |

**Strategy = alpha = 你自己**。Engine = plumbing = 可以 AI 輔助。

這呼應 [Garry Tan 文章](https://github.com/vins-hub/garrytan-complexity-ratchet-zh) 的觀察：「**AI 在 boilerplate-heavy / setup-heavy / end-to-end test 最強**」。寫 strategy 不在這範圍。

---

## 為何「**Plannotator plugin**」這個工具重要

**Plannotator** 是 Claude Code 生態的 plan-review plugin。它解決一個關鍵痛點：

### 純 chat 的問題

```
You: 設計 engine 架構
Claude: [長篇 markdown response]
You: 改一下 X
Claude: [又長篇]
You: 又改 Y
Claude: [再長篇]
```

**你失去 mental map**——不知道改到第幾版、哪部分 stable、哪部分還在 iterate。

### Plannotator 的解法

```
[Plannotator UI 顯示完整 plan]
   ├── Section 1: Lifecycle Architecture ✓ approved
   ├── Section 2: Strategy Interface ⚠ comment on line 42
   ├── Section 3: Simulation 🔄 iterating
   └── Section 4: Logging ⏳ todo

[人類在 UI 上對特定 section comment]
   ↓
[Claude 只改該 section，其他 stable]
   ↓
[反復直到全 approved]
```

**結構化 iteration > free-form chat**。

---

## 這個工作流的可複製性

「**用 Claude 規劃 + 寫 skeleton**」對任何複雜系統都適用：

| 系統類型 | 對應步驟 |
|---|---|
| Trading bot | Aleiah 案例 |
| Web app backend | 列出 routes / models → Claude 寫 skeleton |
| Data pipeline | 列出 sources / transforms / sinks → Claude 寫 |
| ML training | 列出 data / model / loss / eval → Claude 寫 |
| CLI tool | 列出 commands / args / output → Claude 寫 |

**模式都一樣**：
1. 你提供領域知識 + 限制 + 目標
2. AI 提案架構
3. iterate 直到 confidence
4. AI 寫 boilerplate skeleton
5. 你補核心邏輯 + alpha

---

## 對讀者的建議

如果你要複製 Aleiah 工作流寫自己的 bot：

### Setup

1. 裝 Claude Code（或對應 IDE plugin）
2. 開 Plannotator（如果 available）或用任何 plan-review 工具
3. 準備你的領域知識文件（如 [Ch 02-04](02-polymarket-under-hood.md) 這份指南）

### Phase 1：給 high-level

```
Prompt to Claude:
我要寫一個 Polymarket BTC 5-min 自動交易 bot。
領域知識在這份文件：[paste Ch 02-04]
v1 我犯過這些錯：[paste Ch 05]
v2 我要：buy-and-sell、simulation 系統、strategy 跟 engine 解耦。

請設計架構，輸出 plan，我會 review。
```

### Phase 2-4：iterate

對每個 section 給 feedback。**不要怕 reject Claude 的提案**——你領域比它熟。

### Phase 5：skeleton

```
Prompt:
架構 OK。請寫 initial Python skeleton：
- engine/orchestrator.py
- engine/lifecycle.py
- engine/strategy.py
- engine/simulation.py
- engine/logging.py

包含 docstring 跟 type hints。先不寫 strategy，那是我的事。
```

### Phase 6：你補核心

Claude 給你 plumbing，**你寫 alpha**。

---

## 「**Cross-pollination with Garry Tan ratchet**」

把 [Garry Tan 棘輪](https://github.com/vins-hub/garrytan-complexity-ratchet-zh) 套到這個工作流：

每個 Claude 寫的部分都加：

| Ratchet 3 樣 | 對應 |
|---|---|
| **Tests** | 每個 engine API 單元測試 |
| **Documentation** | Plannotator plan 本身是文件 |
| **Evaluation** | Simulation 跑 test strategy 看 baseline 表現 |

**v3 改 engine 時不能 regress 這些**。這就是 production-grade bot 的工程紀律。

---

## 本章小結

| 觀念 | 為何重要 |
|---|---|
| Claude Code + Plannotator 是工作流，不是工具 | 模式可複製到任何複雜系統 |
| Several rounds back-and-forth | iteration > one-shot |
| 人類提供領域知識，AI 提供架構 | 雙人配合 |
| AI 寫 skeleton 不寫 strategy | strategy = alpha = 你 |
| Plannotator 解決純 chat 失序問題 | 結構化 iteration |
| 套上 ratchet 機制 | production-grade |

---

## 接下來

➡️ [Chapter 07: Lifecycle 架構](07-lifecycle-architecture.md) — early-bird engine 的完整設計
