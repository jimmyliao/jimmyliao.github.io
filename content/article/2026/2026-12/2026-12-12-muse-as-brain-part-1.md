---
title: "Muse as Brain Part 1：Antigravity CLI 裝在哪裡？放開發機 vs 放 Muse VM 的誠實取捨"
date: 2026-12-12T17:00:00+08:00
url: "/muse-as-brain-part-1/"
slug: "muse-as-brain-part-1"
description: "Google 的 agent CLI 很好裝，難的是決定它該住在哪一台機器——我們最後把 agy 放在家裡的 Linux 開發機，而不是 Muse 的 VM，理由是配額、記憶體與憑證半徑。"
featured: false
draft: true
toc: true
shareImage: "/images/muse-as-brain/part1-where-to-install-zh-4000.png"
thumbnail: "/images/muse-as-brain/part1-where-to-install-zh-4000.png"
categories:
  - AI
  - Architecture
  - Antigravity
tags:
  - Muse as Brain
  - Antigravity
  - DevFest Taipei
---

**副標**：Google 的 agent CLI 很好裝，難的是決定它該住在哪一台機器——我們最後把 `agy` 放在家裡的 Linux 開發機，而不是 Muse 的 VM，理由不是效能信仰，而是配額、記憶體與憑證半徑。

> **發表平台**：`blog.jimmyliao.net`（繁體中文正本）｜**系列**：Muse as Brain（Part 1／共 5 篇）｜**狀態**：完成稿（2026-12-11，待 Jimmy 審稿後發布）

---

Part 0 講了薄大腦架構：Muse 負責理解意圖、跨線記憶與拍板，寫碼、建置與真機 QA 交給家裡電腦上的手腳。

這一篇回答下一個很實際的問題：**手腳用的 agent CLI，要裝在哪裡？**

以 Google 的 Antigravity CLI（`agy`）為例。裝它只要一行指令，真正的取捨是：裝在 Muse 的 VM 裡，還是裝在家裡的開發機上？

先講我們的結論：**主力放在開發機，Muse VM 不裝重型工具鏈。** 這不是說 VM 永遠不能裝，而是我們的實測條件下，開發機贏在三件事：訂閱配額集中在一處、VM 記憶體有限、以及薄大腦不該兼職當 Build Server。

---

## 1. Antigravity CLI 是什麼？為什麼 GDE 角度值得看

Antigravity CLI 是 Google Antigravity 的終端機介面（TUI），執行檔叫 `agy`。Google 官方 Codelab 對它的描述是：把 Antigravity 核心的 agentic 能力——多步推理、多檔案編輯、tool calling、對話歷史——帶進終端機（[Hands-on with Antigravity CLI](https://codelabs.developers.google.com/antigravity-cli-hands-on)）。

從 GDE 角度看，它有兩個值得注意的點：

1. **它是 Google 的 agent CLI 入口**：如果你本來就在用 Gemini 生態系，`agy` 是把 agent 工作流放進終端機、腳本與自動化裡的官方路徑。
2. **它適合當「手腳」**：CLI 的好處是可被派工、可被腳本喚醒、可在終端機 block 裡被監看狀態。Part 2 會講我們怎麼讓 Muse 安全地遠端操控家裡電腦上的 `agy`；這一篇先把安裝與選址講清楚。

---

## 2. 安裝步驟：兩種裝法，同一套指令

好消息是：不管你選開發機還是 VM，安裝指令相同。差別只在你在哪一台機器上執行、以及後續的登入與維護成本。

### 2.1 前置條件

- 一台 Linux 或 macOS 機器（本篇以 Linux 開發機為主，macOS 指令相同）
- `curl` 可用
- 一個 Google 帳號（第一次啟動登入用，登入是你本人要做的動作）

### 2.2 安裝（官方腳本）

macOS／Linux：

```bash
curl -fsSL https://antigravity.google/cli/install.sh | bash
```

如果你跟我們一樣不喜歡直接 pipe 到 bash，先下載、看過再執行：

```bash
curl -fsSLO https://antigravity.google/cli/install.sh
less install.sh
bash install.sh
```

安裝腳本會挑選對應你系統的 binary、驗證 SHA512 校驗碼後，把 `agy` 放到 `~/.local/bin/agy`，並協助把該目錄加入 PATH。社群實測紀錄也走同一條路：2026-12-10 一位社群朋友用官方腳本安裝，SHA512 驗證通過，binary 落在 `~/.local/bin/agy`，版本 1.5.28。

Windows 讀者可用 PowerShell：

```powershell
irm https://antigravity.google/cli/install.ps1 | iex
```

### 2.3 驗證安裝

```bash
agy --version
agy --help
```

預期結果：`agy --version` 印出版本號（例如 `1.5.28`，實際版本以你安裝當下的最新版為準）；`agy --help` 印出可用參數清單。上面那位社群朋友的實測就是這兩道檢查都正常通過。

如果出現 `agy: command not found`，通常是 `~/.local/bin` 還沒進 PATH。把下面這行加進你的 shell 設定檔（bash 用 `~/.bashrc`，zsh 用 `~/.zshrc`）再重開終端機：

```bash
export PATH="$HOME/.local/bin:$PATH"
```

### 2.4 第一次啟動與登入（你本人要做的步驟）

在你的專案目錄裡啟動：

```bash
mkdir agy-cli-projects
cd agy-cli-projects
agy
```

第一次啟動會要求登入。官方 Codelab 的流程是：選擇 **Google OAuth**，瀏覽器開啟 Google 登入，授權後把畫面上的代碼貼回終端機。登入成功後會依序問你配色主題、接受服務條款，以及「是否信任這個資料夾」——`agy` 需要你授權才能讀寫與執行該專案的檔案，確認是你自己的專案再按 Yes。

這一步沒有捷徑：**登入是帳號持有者本人的動作**，任何文章或 agent 都不該假裝替你完成。我們那位社群朋友的實測也停在這裡——安裝與版本驗證完成，Google 帳號登入待本人進行。這正是誠實的狀態標記：安裝完成 ≠ 可用完成。

### 2.5 跑一個小任務驗證可用

登入後，先用非互動模式跑一個無害的小問題，確認整條鏈通了：

```bash
agy -p "What is the gcloud command to deploy to Cloud Run"
```

預期結果：終端機直接印出回答，不進入互動介面。接著進互動模式輸入 `/help` 看指令清單，再用 `/config` 檢查 **Tool Permission** 設定——官方 Codelab 說明預設是 `request-review`：agent 執行終端機指令或寫檔前會先問你。初學者建議維持預設，不要一上來就切到全自動。

設定會存在 `~/.gemini/antigravity-cli/settings.json`；不熟 JSON 的話，用 `/config` 改就好，不要手改。

---

## 3. 取捨對照：開發機 vs Muse VM

![agy 裝在哪裡：決策流程圖](/images/muse-as-brain/part1-where-to-install-zh-4000.png)
*圖 1：先問用途，再問資源——多數長期寫碼場景會落在開發機。*

| 面向 | 放開發機（家裡的 Linux 機器） | 放 Muse VM |
|---|---|---|
| **配額** | 訂閱配額集中在一台主力機，多個手腳共用同一池，監控消耗斜率容易 | 配額分散到 VM 一份，兩邊都要盯，撞牆時更難判斷誰燒的 |
| **記憶體** | 開發機記憶體為建置與測試而設，`node_modules`、build log 留在本機 | VM 記憶體有限，我們實測時曾只剩約 131 MB free；再塞工具鏈容易互相拖慢 |
| **憑證半徑** | 部署金鑰、雲端登入都留在手腳端，Muse 只收摘要，爆炸半徑小 | VM 同時是協調者又持有執行憑證，Part 0 講的隔離直接破功 |
| **網路與延遲** | repo 與工具都在本機，建置不走網路；Muse 經加密內網派工 | 每次建置都要把程式碼與輸出搬進搬出 VM，上下文跟著膨脹 |
| **維護** | 一台主力機更新、備份、監看狀態（Rex block 的 `program_status`） | 兩套環境各裝一份、各更新一次，版本漂移遲早發生 |
| **適合任務** | 長時間寫碼、建置、真機 QA、多專案並行 | 偶爾的小任務、備援、教學示範 |

我們的選擇背後有一條明文原則（2026-11-30 定下）：**所有 agent 開發與 auth 工作走開發機，Muse 的 VM 保持薄路由，不裝 `agy`、`gcloud`、Docker 這類重型工具，除非負責人明示改變。**

這裡要誠實交代一個張力：我們也認真想過「在 Muse 的機器上也裝 `agy`，用訂閱配額多支援一些工作」。討論後的結論不是「永遠不裝」，而是「先想清楚再裝」——VM 記憶體已經吃緊，若真要裝，只適合小任務與備援定位，重活仍然走開發機。這篇文章寫的是這個取捨過程，不是假裝我們已經在 VM 上裝好一套平行環境。

---

## 4. 方案與進階功能：先標待查證，不捏造

Antigravity 有免費與付費方案，進階功能（例如遠端 agent、多 agent 協作類功能）的可用範圍會隨方案與版本變動。**本篇不引用未經官方文件逐項核對的價格與配額數字**；我們目前能確認的是官方 Codelab 寫明的安裝、登入與基本設定流程。

> **待查證（發布前以 Google 官方文件為準）**：AI Pro／Ultra 各方案對 Antigravity CLI 的額度與模型可用範圍、Remote Agents 與 swarm 類功能的方案門檻。查證後會補進本篇的更新版，不會用猜測數字充版面。

實務建議：先用免費方案把第 2 節的安裝與小任務驗證跑通，確認你的工作流真的需要更高額度，再升級。安裝本身不需要付費方案。

---

## 5. 我們的做法小結與下一篇

- `agy` 主力裝在開發機，Muse 只做薄大腦：派工、收摘要、驗收證據。
- 安裝走官方腳本，SHA512 驗證、落點 `~/.local/bin/agy`，用 `agy --version` 與 `agy --help` 驗收。
- 登入是本人動作；安裝完成與可用完成是兩回事，狀態要分開標。
- VM 裝 `agy` 不是禁忌，但要先回答記憶體與維護成本，定位只做小任務備援。

**Part 2** 會接著講：裝好之後，怎麼讓 Muse 安全地遠端操控家裡電腦上的 `agy`——派工前先確認對方閒置、永不 force-send、每一筆派工都留下可稽核紀錄。

---

*參考*：Google 官方 Codelab [Hands-on with Antigravity CLI](https://codelabs.developers.google.com/antigravity-cli-hands-on)（安裝指令、登入流程、`settings.json` 路徑、Tool Permission 預設值）；系列規劃與 Part 0 的薄大腦架構。本篇的開發機／VM 取捨來自我們的實務環境（某學術研究單位的 36 小時 sprint 交付與某消費產品的持續維運都跑在同一套手腳上），數字僅引用實測值，未驗證處已標待查證。

*系列目錄：Muse as Brain Part 0–5，正本在 blog.jimmyliao.net。訂閱 memo 可收到每篇導讀。*