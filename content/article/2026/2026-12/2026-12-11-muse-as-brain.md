---
title: "Muse as Brain 系列目錄：薄大腦＋家裡電腦手腳"
date: 2026-12-11T23:50:00+08:00
url: "/muse-as-brain/"
slug: "muse-as-brain"
description: "讓個人助理維持薄大腦，把寫碼、建置與真機 QA 交給家裡開發機與 Mac 上的手腳。2026-12-13 DevFest Taipei 演講文字正本。"
featured: true
draft: false
toc: false
shareImage: "/images/muse-as-brain/part0-architecture-zh-4000.png"
thumbnail: "/images/muse-as-brain/part0-architecture-zh-4000.png"
categories:
  - AI
  - Architecture
  - Antigravity
tags:
  - Muse as Brain
  - Antigravity
  - DevFest Taipei
---

# Muse as Brain：薄大腦＋家裡電腦手腳

讓個人助理維持「薄大腦」——理解意圖、跨線記憶、由人拍板；把寫碼、建置與真機 QA 交給家裡開發機與 Mac 上的手腳（Antigravity CLI、Codex、OMP 等 agent CLI），兩端以加密內網、授權閘門與可驗收的派工紀律連接。

作者 Jimmy Liao，AI GDE。本系列是 2026-12-13 DevFest Taipei 演講「AI-Native Ops with Google Antigravity」的文字正本：演講現場講故事與證據，這裡放完整架構、安裝步驟與可重現流程。

## 系列文章

- **Part 0：薄大腦＋家裡電腦手腳的架構與 Token 經濟學** — 架構全圖、四條協作通道、Token 經濟學、單向門治理、Google 技術在哪裡。[/muse-as-brain-part-0/](/muse-as-brain-part-0/)
- **Part 1：Antigravity CLI 裝在哪裡？放開發機 vs 放 Muse VM 的誠實取捨** — Google 官方安裝步驟、SHA512 驗證、Google 登入、取捨對照表。[/muse-as-brain-part-1/](/muse-as-brain-part-1/)
- **Part 2：讓 Muse 安全地遠端操控家裡電腦上的 agy** — tmux-bridge → Rex 遷移、idle check 永不硬塞、39 筆 shadow 全一致才切換。[/muse-as-brain-part-2/](/muse-as-brain-part-2/)
- **Part 3–4（撰寫中）**：oab-computer 多機協作、Gateway 授權邊界、虛擬數字人 QA。
- **Part 5（撰寫中）**：openab-sb Room 與 sbcli——跨 Muse／跨 Agent 的即時橫向走廊。

## 怎麼讀

- 只想懂概念：讀 Part 0。
- 想自己裝 Antigravity CLI：直接讀 Part 1，照步驟跑完小任務驗證。
- 想讓雲端助理遠端派工給家裡電腦：Part 1 裝好後接 Part 2。

英文版在 dev.to GDE 組織（[Part 0: Thin Brain, Home Hands](https://dev.to/gde/muse-as-brain-thin-brain-home-hands-architecture-and-token-economics-l2e)），繁中正本以本頁連結的 blog 文章為準。

訂閱 memo（每週 5 分鐘，Solutions、Data＋AI）：https://memo.jimmyliao.net/
