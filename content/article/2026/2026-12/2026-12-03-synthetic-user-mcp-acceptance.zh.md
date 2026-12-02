---
title: "在 stg 上用 Synthetic User 驗證 MCP 服務｜DevFest Taipei 熱身篇"
date: 2026-12-03T00:53:00+08:00
description: "Persona-driven Synthetic User (SU) for MCP Acceptance Testing：用 LLM 扮演人、確定性程式當 Oracle、Provenance 防假綠燈。"
featured: false
draft: false
toc: true
shareImage: "/images/fb_share.jpg"
thumbnail: "/images/fb_share.jpg"
codeMaxLines: 15
codeLineNumbers: false
figurePositionShow: true
categories:
  - AI
  - MCP
  - Testing
tags:
  - Synthetic User
  - MCP
  - DevFest Taipei
  - Acceptance Testing
---

在「文化典藏／學術檢索 MCP 專案」的交付與驗收過程中，我們常遇到一個兩難：單靠單元測試測不出真實使用者的多輪提問與邊界行為；但每次改版都請領域專家或助理手動點過一遍，既耗時又難以納入 CI。為此，我們在 `stg` 環境設計了一套以人設驅動的自動化驗收架構。

<!--more-->

## 1. 什麼是 Synthetic User（SU）？

**Synthetic User（SU）**在軟體測試與 HCI/UX 領域，指的是**由 AI（通常是 LLM）依特定人設（Persona）與行為約束所扮演的「合成／模擬使用者」**，用來對系統發起多輪提問、操作流程與邊界探索。在我們的 MCP 驗收場景中，SU 只代表一類提問行為模式（例如「**資料核對助理型**」與「**領域學者型**」），負責守住回歸底線與資料一致性——同時必須謹記：*SU 通過不等於真人滿意*。

## 2. 兩層架構：LLM 扮演人，確定性程式當 Oracle

> 核心原則：**LLM 只負責扮演人，判斷對錯交給確定性程式。**

```text
Persona (YAML) ─▶ Scenario ─▶ MCP Client Driver ─▶ stg (initialize → tools/list → tools/call) ─▶ Deterministic Oracle
```

- **第一層（Synthetic User）**：由 LLM 依人設（Persona）扮演使用者，負責生成提問與多輪追問。
- **第二層（Deterministic Oracle）**：由確定性程式負責判定對錯，檢查項目包含 `tool call` 呼叫是否正確、回傳 `schema`、答案是否有來源依據，以及人設定義的禁止失敗樣態。

這樣設計的好處是：**同一份對話紀錄重跑一定得到同一結論**，可以穩定放進 CI 流程。

> 💡 **小知識**：這裡的 *Oracle* 指的是軟體測試中的「測試預言機（Test Oracle）」，用來判定系統輸出對錯的權威機制——雖然不是電影《駭客任務》裡那位烤餅乾的先知（[The Oracle - Wikipedia](https://en.wikipedia.org/wiki/The_Oracle_(The_Matrix)) / [Matrix Wiki 圖集](https://matrix.fandom.com/wiki/Category:Images_of_the_Oracle)），但兩者都在做同一件事：在混亂中給出確定的答案。

## 3. MCP Client Driver：兩層之間唯一的管道

**MCP Client Driver** 是驅動被測 MCP 服務的測試執行器，扮演自動化 MCP 客戶端：

- 透過真實 MCP 協定（`initialize` → `tools/list` → `tools/call`）連線 `stg`，**不直連資料庫**。
- 完整記錄每次 request 與 response，並注入環境標記（`target=stg`、`backend=real|mock`、`data_snapshot`、`commit`）。
- **不做判斷，也不改寫回應**，忠實把證據交給 Oracle。

## 4. Golden Set 省 Token 策略

- **日常與每次 PR**：只重放少量人工審核過的 **Golden Set** 案例，搭配便宜模型與純程式 Oracle（近乎零 LLM 成本）。
- **發版前**：才開啟探索模式，讓人設自由追問以挖掘未知邊界。
- **沉澱與快取**：探索中發現的新失敗樣態，經人工審核後轉成 Golden Set；相同對話紀錄的判定結果可直接快取，不必重複呼叫 LLM。

## 5. Provenance 與 Preflight：杜絕「假綠燈」

為了避免測試連到 mock 後端卻誤以為通過 `stg` 驗收，每份測試報告都必須附上機器可驗證的來源標記（**Provenance**），包含實際 endpoint、版本、環境標記、人設與 Golden Set 版本。正式跑測前必須先執行 **Preflight** 預檢，若目標不是允許的 `stg` 就立即中止。

- **`MOCK-PASS`**：只證明測試流程本身能跑，**不能**當作驗收依據。
- **`STG-REAL-PASS`**：必須 Preflight 與 Provenance 驗證皆通過，且 Oracle 全數過關，才能關閉驗收項目。

## 6. 參考資料與延伸閱讀（References）

- **多輪對話模擬評測（realsim）**：*Synthetic Users, Real Differences: an Evaluation Framework for User Simulation in Multi-Turn Conversations*（arXiv）— 指出模擬使用者常忽略真實溝通摩擦，導致純模擬評測過度樂觀。
- **UI/UX 代理評估（PerceptUI）**：*PerceptUI: LLM Agents as Human-Aligned Synthetic Users for UI/UX Evaluation*（arXiv / CHI 相關領域）— 探討以 MLLM 作為代理評估者並降低模型偏誤。
- **跨領域基準與刻板印象陷阱**：*When Synthetic Users Fail: A Cross-Domain Benchmark of LLM-Simulated Human Survey Responses*（arXiv）— 揭示 LLM 過度依賴人口統計特徵而失真的現象。
- **Persona 條件化可靠性**：*Assessing the Reliability of Persona-Conditioned LLMs as Synthetic Survey Respondents*（arXiv）— 檢視多屬性 Persona prompting 在特定族群上的誤差。
- **業界實證討論（NN/g）**：Nielsen Norman Group（NN/g）針對 Synthetic Users 與 AI Personas 的系列研究 — 點出 *Mode Collapse（模式坍塌）* 與 *Sycophancy（迎合偏誤）*，建議將 SU 定位為輔助工具，不可取代真人最終驗收。
