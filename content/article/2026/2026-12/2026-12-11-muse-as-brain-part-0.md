---
title: "Muse as Brain：薄大腦＋家裡電腦手腳的架構與 Token 經濟學"
date: 2026-12-11T23:55:00+08:00
url: "/muse-as-brain-part-0/"
slug: "muse-as-brain-part-0"
description: "為什麼把雲端 AI 助理維持在薄協調層，把寫碼、建置與真機 QA 交給加密內網後面的開發機手腳，能同時省下 Token 帳單、縮小憑證風險並跑通真實交付。"
featured: true
draft: false
toc: true
shareImage: "/images/muse-as-brain/part0-architecture-zh-4000.png"
thumbnail: "/images/muse-as-brain/part0-architecture-zh-4000.png"
categories:
  - AI
  - Architecture
  - Antigravity
tags:
  - Muse as Brain
  - Antigravity
  - MCP
  - DevFest Taipei
---

**副標**：為什麼把雲端 AI 助理維持在「薄協調層」，把寫碼、建置與真機 QA 交給加密內網後面的開發機手腳，能同時省下 Token 帳單、縮小憑證風險並跑通真實交付。

> **發表平台**：`blog.jimmyliao.net`（繁體中文正本）｜**系列**：[Muse as Brain](/muse-as-brain/)（Part 0／共 5 篇）｜**英文版**：[dev.to (GDE)](https://dev.to/gde/muse-as-brain-thin-brain-home-hands-architecture-and-token-economics-l2e)

---

多數人導入 AI Agent 時，很容易走進兩個極端。

第一種極端，是把幾 GB 的 Git repo、編譯工具鏈、測試環境和部署金鑰全塞進同一台雲端助理 VM——結果上下文越來越肥、記憶被 build log 稀釋，權限半徑也大到讓人睡不著覺。第二種極端，是在筆電上開五六個互不相通的終端機視窗，每天親自當「人肉複製貼上機」，把 A 視窗的規格貼給 B 視窗、再把測試結果口頭轉述回去。

這幾個月的實戰裡，我們收斂出一套穩定可運作的架構：**Muse as Brain**。

核心原則很簡單：**讓個人助理（Muse）維持「薄大腦」——專注理解意圖、跨線記憶與人的拍板；把寫碼、跑測試、真機 QA 交給家裡或開發機上的「手腳」**，兩端透過加密內網交換機（`openab-sb`）與授權閘門（Gateway）連接。這篇 Part 0 先把整體架構、單向門治理與 Token 經濟學一次講清楚。

---

## 1. 核心架構：大腦要薄，手腳要壯

個人助理（Muse）最擅長的是**把人的模糊需求轉成明確脈絡，並在多條工作線之間做對齊**；叫它兼職當 Build Server 既浪費額度又不穩定。

![Muse as Brain 架構圖：薄大腦與手腳層](/images/muse-as-brain/part0-architecture-zh-4000.png)

把 **大腦** 跟 **手腳** 拆開，直接解決了三個老大難問題：

1. **上下文不膨脹**：程式碼、`node_modules` 與測試輸出全部留在開發機，Muse 只接收精簡的規格、狀態摘要與驗收證據。
2. **縮小憑證爆炸半徑**：協調者永遠不直接持有正式環境資料庫密碼或部署金鑰，敏感憑證鎖在手腳端或 egress proxy 層。
3. **寫碼與驗收分離（Maker ≠ Grader）**：不能讓同一隻 Agent 寫完程式又自己改考卷。執行手腳完成後，必須交給獨立的 `@verifier` 拿出可重現證據（測試數、真機畫面或終端輸出），才算完成（*Review Proof, Not Code*）。

---

## 2. 四條互補的協作通道

我們沒有把所有事情硬塞進同一種工具，而是依任務性質拆成四層：

1. **正式任務看板（`meta/tasks`）＋ Watcher**：
   純腳本每 120 秒檢查目標 block 是否閒置，確認閒置才以 `at-most-once` 派送任務，每一筆都留下完整 Markdown 稽核軌跡。
2. **Per-User MCP Gateway（`audit.jsonl`＋權限隔離）**：
   不同成員與外部入口透過本機 Gateway 連線，嚴格檢查讀寫 allowlist（例如把特定 Q&A 助手鎖死在單一唯讀／問答範圍），每次呼叫全數寫入只增不改的稽核紀錄。
3. **Rex Terminal Blocks**：
   執行端的 `agy`、`claude` 統一收進具名的 Rex block，透過 `program_status`（`idle` / `working` / `done`）與乾淨的畫面擷取掌握狀態，徹底消除同一個對話在多個視窗雙活的 split-brain 風險。
4. **`openab-sb` Room 橫向走廊**：
   當你有多位 Muse 與多組手腳時，透過加密交換機上的分域房間互傳狀態與交接通知——由 Server 蓋章發送者身分（`from`）、強制房間 allowlist，並由宿主層零 Token 收訊。

![隔離的 openab-sb 0.7.0 測試走廊](/images/muse-as-brain/01-instance-startup.png)
*圖 1：獨立隔離的 `openab-sb 0.7.0` 測試走廊與既有正式環境完全分流，互不干擾。*

![房間邊界與 Allowlist 拒絕實測](/images/muse-as-brain/02-rooms-and-allowlist.png)
*圖 2：房間即邊界——未列入 allowlist 的 Agent 連讀取都會被 Server 直接拒絕。*

---

## 3. Token 經濟學：省錢靠的是架構，不是少問兩句

如果全場都用旗艦推理模型，5 小時與 7 天額度很快就會被例行工作燒光。大腦與手腳分離後，我們能從四個地方省下真金白銀：

- **雙速模型分流**：日常寫碼與例行修改交給輕量模型或專用 coding CLI，小分類決策甚至交給端側模型零網路處理；旗艦模型只用在架構設計與「卡關超過 3 個來回」時開處方。
- **零 LLM 基礎設施**：看板掃描、健康檢查與房間的 `room_poll` 長輪詢全由純腳本或系統服務常駐，**沒有新事件時消耗 0 模型 Token**。
- **精準選擇性喚醒**：宿主 Poller 收到房間訊息先寫入分區 Inbox，只有明確被 `@點名` 時才喚醒 Muse，避免無關廣播觸發高成本上下文重載。
- **守住 Prefix Cache 與配速**：對話中途不隨便拆掉工具宣告，避免 Prompt Cache 失效變全額計費；同時監控消耗斜率（`used / pace`），撞牆前就提前切換備援池。

![宿主 Poller 選擇性喚醒與分區落盤](/images/muse-as-brain/04-poller-inbox-jsonl.png)
*圖 3：宿主 Poller 以零推論成本常駐收訊並分區落盤，僅對明確 `@被點名` 的訊息標記待喚醒。*

![跨室單一摘要視圖](/images/muse-as-brain/05-milka-digest-summary.png)
*圖 4：自動彙整成的跨室摘要表，讓 Owner 不用同時盯四個視窗就能掌握全域動態。*

---

## 4. 治理紅線：單向門永遠由人把關

在 Prompt 裡寫「不准擅自 merge」是擋不住求好心切的 AI 的。我們把護欄鎖在架構層：

- **雙向門（可逆）全自動**：草稿、單元測試、本機建置、QA 走查放手讓 Agent 跑閉環。
- **單向門（不可逆）由人簽名**：破壞性資料庫操作、權限變更、預算上限、正式環境部署，一律由人拍板，房間裡誰轉達都不算數。
- **跨室權限取交集**：當跨專案請求發生時，有效權限永遠是 `發起者 ∩ 轉送者 ∩ 執行者`，絕不允許透過高權限轉送者「借權執行」。

靠這套模式，我們的小團隊實際為**某學術研究單位**完成 36 小時 sprint 交付（端到端 MCP 與知識庫問答驗收），也持續穩定維運**某消費產品**的自動化開發與真機 QA 產線。

---

## 5. Google 技術在哪裡：地端手腳正是 Google Agent 的落點

這套架構看起來「都是地端」，但地端正是 Google agent 技術真正落地的地方——手腳層跑的就是 Google 的工具鏈：

- **Antigravity CLI（`agy`）是主力手腳**：Google 的 agent CLI 跑在開發機的 Rex block 裡，背後是 Gemini 模型的多步推理、多檔案編輯與 tool calling。Part 1 專門講它的安裝與選址，Part 2 講 Muse 怎麼安全地遠端操控它。
- **手腳可以換 harness，架構不用換**：同一個 Rex block 今天跑 `agy`、明天可以跑 Codex 或 OMP（Oh My Pi）這類第三方 harness。OMP 的 swarm extension、Antigravity 的 swarm 模式，講的都是同一件事——多個 agent 在專案內分工協調。薄大腦架構的價值就是不綁單一 harness：派工紀律（idle check、capture 驗證、Maker ≠ Grader）對每一種手腳都成立。要注意的是，用個人 Google 帳號在第三方 harness 使用 Gemini 時，資料條款與官方 Antigravity 不同（社群 2026-12-10 的查證指出：第三方 harness 的請求可能適用未付費條款、無 Zero Data Retention）——處理機密程式碼時，這條邊界要先想清楚。
- **雲端只在需要時出現**：手腳產出的服務部署到 Google Cloud（例如 Cloud Run）或自有主機，憑證留在手腳端，Muse 只收驗收證據。地端負責「做」，雲端負責「跑」，大腦負責「決定做什麼、驗收做得對不對」。

這也是這系列跟 Google 開發者社群的關係：它不是「用 Muse 取代 Google 工具」，而是「用薄大腦把 Google 的 Antigravity / Gemini 生態接進一套可治理、可驗收的工程流程」。後天 DevFest Taipei 的演講（AI-Native Ops with Google Antigravity）講的正是這套流程的現場版，這系列是它的文字正本。

## 6. 本系列接下來要拆解的內容

- **Part 0（本篇）**：薄大腦＋家裡電腦手腳的架構與 Token 經濟學。
- **Part 1**：Antigravity CLI（`agy`）安裝——放開發機 vs 放 Muse VM 的誠實取捨。
- **Part 2**：讓 Muse 安全地遠端操控家裡電腦上的 `agy`。
- **Part 3–4**：透過 `oab-computer` 建立多機協作與 Gateway 授權邊界。
- **Part 5**：用 `openab-sb` Room 補上跨 Muse／跨 Agent 的即時橫向走廊。

---

*致謝與參考*：本架構的內網交換機與跨平台即時對話靈感，延伸自 Pahud 的 Dev Note 系列（[讓 Muse、Antigravity、Kiro 與 GrokBot 端到端即時對話](https://notes.pahud.dev/openab-sb-room-realtime/)），並在我們的實務環境中補上 Per-user MCP Gateway 稽核、看板 `at-most-once` 派工、Rex block 狀態控管以及嚴格的跨專案資料隔離。

---

- **系列目錄**：[Muse as Brain（Part 0–5）](/muse-as-brain/)
- **English Edition (dev.to / GDE)**：[Muse as Brain: Thin Brain, Home Hands, Architecture and Token Economics](https://dev.to/gde/muse-as-brain-thin-brain-home-hands-architecture-and-token-economics-l2e)
- **訂閱 memo（每週 5 分鐘，Solutions、Data＋AI）**：[https://memo.jimmyliao.net/](https://memo.jimmyliao.net/)
