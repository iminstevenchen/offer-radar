<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img alt="Offer Radar：追蹤每個職缺、篩選每則職缺、由你自己決定何時申請" src="assets/banner-light.svg">
</picture>

一份設計藍圖，教你打造私人、本機優先的求職指揮中心：含 Chrome 剪藏工具、公司追蹤清單，以及由人把關的 AI 工作流程。

![version](https://img.shields.io/badge/version-1.5.0-12B3A8?style=flat-square) ![last updated](https://img.shields.io/badge/last%20updated-2026--12--16-2F5BFF?style=flat-square) ![license](https://img.shields.io/badge/license-MIT-E4308F?style=flat-square) ![stack](https://img.shields.io/badge/stack-Node.js%20%7C%20Chrome%20MV3%20%7C%20vanilla%20JS-1B1B19?style=flat-square) ![deps](https://img.shields.io/badge/dependencies-0-FF7A1A?style=flat-square) ![local](https://img.shields.io/badge/data-100%25%20local-12B3A8?style=flat-square)

[English](README.md) · **繁體中文**

[**為什麼做**](#為什麼做這個) · [**運作方式**](#運作方式) · [**功能**](#功能) · [**快速開始**](#快速開始) · [**文件**](#專案內容) · [**意見回饋**](#意見回饋與建議)

</div>

---

| | |
|---|---|
| **作者** | Steven Chen（[@iminstevenchen](https://github.com/iminstevenchen)） |
| **版本** | 1.5.0 |
| **最後更新** | 2026-12-16 |
| **著作權** | © 2026 Steven Chen |
| **授權** | MIT（見 [LICENSE](LICENSE)） |

## 為什麼做這個

認真求職其實是資料管理問題。在一個求職季裡，我追蹤了超過一百個職缺，來源包括 LinkedIn、學校平台、公司徵才網站、招募人員的信，以及就業博覽會筆記。試算表很快就過時，截止日被漏掉，我還花了好幾小時研究那些悄悄排除簽證贊助的職缺。

我做這套系統是為了解決三件事：

1. **單一資料來源**：每筆申請、截止日和狀態都在同一處。
2. **減少手動檢查**：追蹤清單會掃描公司徵才網站的新職缺，瀏覽器擴充功能會讀取職缺並告訴我值不值得花時間。
3. **更安全的決策**：每個篩選步驟都記錄事實的來源，沒有人按下最後的按鈕，就不會送出或寄出任何東西。

這個 repo 記錄了設計，讓你（或與你合作的 AI 程式助理）能做出自己的版本。

> **範圍說明**：這是一份設計指南，不包含我的個人資料、人脈或私人實作。你要建立自己的資料（見[打造專屬於你的版本](docs/05-make-it-yours.md)）。

## 運作方式

每個職缺都走同一條狀態流程。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/pipeline-dark.svg">
  <img alt="從 Observe 到 Offer 的狀態流程" src="assets/pipeline-light.svg">
</picture>

完整流程，包括職缺如何進入流程：

```mermaid
flowchart LR
    A[找到職缺<br/>LinkedIn、學校平台、<br/>公司網站、Email] --> B{篩選}
    B -->|Chrome 剪藏<br/>紅 / 黃 / 綠| C[Observe 觀望]
    B -->|追蹤清單<br/>新職缺| C
    C -->|到雇主自己的<br/>頁面確認| D[Want to apply 想申請]
    D -->|由你送出| E[Applied 已申請]
    E --> F[OA / 電話面試]
    F --> G[Interview 面試]
    G --> H[Final round 終面]
    H --> I[Offer]
    E -.-> X[Rejected / Withdrawn / Ghosted]
    F -.-> X
    G -.-> X
```

```mermaid
flowchart TB
    subgraph 你的電腦
        UI[app.html<br/>單頁介面] <--> S[server.js<br/>127.0.0.1:4173]
        EXT[Chrome 擴充功能<br/>token + 來源檢查] --> S
        S <--> J[(applications.json<br/>唯一資料來源)]
        S --> W[companies.js<br/>ATS 轉接器]
        J --> B[backups/]
    end
    W -. 只在你按下檢查時 .-> ATS[公開的徵才網站 API]
    AI[AI 助理<br/>編輯資料、起草回覆] <--> J
    YOU((你)) ==> |決定、送出、寄信| UI
```

## 功能

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/features-dark.svg">
  <img alt="六大功能：流程追蹤、公司追蹤清單、Chrome 剪藏、聯絡協助、安全設計、AI 工作流程" src="assets/features-light.svg">
</picture>

追蹤清單會讀取 Greenhouse、Lever、Ashby、SmartRecruiters、Workable、Workday 和 Oracle 的公開應徵者追蹤系統（ATS）端點。第一次檢查只建立基準，之後新出現的職缺會標記 **NEW**，保留 7 天。

### 它不是什麼

它不是自動投遞機器人，也不會變成那樣。系統負責準備，由你決定。


<div align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/divider-dark.svg">
  <img alt="" src="assets/divider-light.svg">
</picture>
</div>

## 快速開始

1. 閱讀[架構](docs/01-architecture.md)和[資料模型](docs/02-data-model.md)（約 10 分鐘）。
2. 把 `templates/applications.example.json` 複製到你自己的專案資料夾，命名為 `applications.json`。
3. 在該資料夾開啟你的 AI 程式助理，貼上 [`templates/kickoff-prompt.md`](templates/kickoff-prompt.md)。
4. 依照 [`docs/06-build-guide.md`](docs/06-build-guide.md) 一步一步做，每步都測試。
5. 完成 [`docs/05-make-it-yours.md`](docs/05-make-it-yours.md)，填入你自己的目標、規則和聯絡人。

需求：Node.js 18 以上、Google Chrome，以及能存取專案資料夾的 AI 程式助理。Email、行事曆和瀏覽器連接器能加快流程，但沒有它們應用程式也能執行。


<div align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/divider-dark.svg">
  <img alt="" src="assets/divider-light.svg">
</picture>
</div>

## 適合誰

- **應屆畢業生和研究所學生**：高量投遞時需要結構。
- **國際學生（F-1、OPT、STEM OPT）**：必須及早篩選簽證贊助與 E-Verify。篩選規則是選用的，容易修改或移除。
- **就業中心人員和同儕導師**：想要一套可分享的參考流程。
- **開發者**：想看零依賴 Node 應用、Manifest V3 擴充功能和人類把關的 AI 自動化的實用範例。

## 能幫上什麼

| 問題 | 系統怎麼做 |
|---|---|
| 資料散在各分頁和筆記 | 一份 `applications.json`，含狀態流程與截止日 |
| 漏掉新職缺 | 追蹤清單掃描公開 ATS 端點並標出新的 |
| 在不符資格的職缺上浪費時間 | 給出判斷，並引用確切的贊助相關句子 |
| 過期或假的連結 | 流程要求使用雇主自己的頁面、真實網址、職缺編號和日期 |
| 尷尬的聯絡 | 搜尋連結、聯絡人清單，以及永遠不會替你寄出的草稿 |
| 歷史紀錄遺失 | 附日期、只增不改的備註，每次編輯前先備份 |
| 隱私疑慮 | 只在本機迴路的伺服器、檢查 Host 與 Origin、以密鑰配對的擴充功能，無雲端、無帳號 |

## 專案內容

```
offer-radar/
├── README.md                          英文版
├── README.zh-TW.md                    你正在看的繁體中文版
├── LICENSE                            MIT，© 2026 Steven Chen
├── CHANGELOG.md                       附日期的版本紀錄
├── CONTRIBUTING.md                    如何提供意見或建議
├── assets/                            橫幅、功能卡片、流程條（淺色與深色 SVG）
├── docs/
│   ├── 01-architecture.md             元件、資料夾結構、安全模型
│   ├── 02-data-model.md               資料結構、狀態、去重規則
│   ├── 03-companies-and-extension.md  ATS 轉接器、追蹤邏輯、聯絡、擴充功能
│   ├── 04-workflows.md                AI 輔助流程與防護
│   ├── 05-make-it-yours.md            你必須自己個人化的部分
│   ├── 06-build-guide.md              逐步建置順序
│   └── 07-skills-and-knowledge.md     用到的技能與背後的知識
│   └── zh-TW/                         docs 的繁體中文翻譯
└── templates/
    ├── applications.example.json
    ├── applications.schema.json
    ├── referral-contacts.example.json
    ├── claude-project-instructions.md
    └── kickoff-prompt.md
```

## 設計原則

- **零依賴**：只用 Node 內建模組（`http`、`fs`、`crypto`）。不用安裝，不用審查第三方套件。
- **本機優先**：你的資料留在你的電腦。
- **人類把關**：系統負責準備，送出、寄信、簽名由你來。
- **預設可還原**：每次都依序備份、編輯、重建。
- **以證據為準**：經驗法則會標明是經驗法則，每個查證過的事實都有日期和來源。

<details>
<summary><b>這個專案練到的技能</b>（完整對照見 <a href="docs/07-skills-and-knowledge.md">docs/07</a>）</summary>

<br>

資料建模 · REST API 設計 · 本機工具的資安設計 · 整合公開 ATS API · 規則式文字分析 · Chrome Manifest V3 · 原生 JavaScript 介面 · 以測試資料為基礎的測試 · 人類把關的 AI 自動化 · 隱私設計 · 技術寫作

</details>


<div align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/divider-dark.svg">
  <img alt="" src="assets/divider-light.svg">
</picture>
</div>

## 關於作者

我是 Steven Chen，Vanderbilt University 資料科學碩士（Master of Science in Data Science）的研究生。我把這套系統做成自己求職用的工具，再把設計寫成文件，讓其他人能沿用這個做法。我習慣先建立資料模型、把枯燥的部分自動化、讓人掌控重要的動作，並把規則寫下來以便重複使用。

系統與規則由我設計，開發則借助 AI（Claude）協作，每一步我都會審查並測試輸出。本指南中的流程如實描述了這種合作，包括 AI 必須停下來詢問的地方。

## 意見回饋與建議

歡迎提出建議、指正和想法。

- **開 issue**：回報錯誤、不清楚的段落或功能需求。
- **寄 Email**：**chenimin1006@gmail.com**，私下回饋或建議。
- 請**不要**在 issue 或 Email 中附上個人文件、履歷或帳號密碼。

詳見 [CONTRIBUTING.md](CONTRIBUTING.md)。

## 免責聲明

本指南僅為一般資訊，不是法律或移民建議。工作授權規則（OPT、STEM OPT、H-1B、E-Verify）會變動，也因個人情況而異，請向學校國際學生辦公室和雇主確認。流程中使用的評論網站和第三方資料可能不完整或過時，使用前請先查證。請遵守各網站的使用條款：本指南讀取的公開徵才 API 本來就是為此公開的，而 LinkedIn 等需登入的網站只會在你自己的瀏覽器中開啟，絕不爬取。

## 授權與著作權

Copyright © 2026 Steven Chen。以 [MIT License](LICENSE) 釋出。

**你可以**使用、複製、修改、分享並以此為基礎創作，包括商業用途。
**你必須**在任何複本或主要部分中保留著作權聲明和授權文字。若你發布源自本指南的內容，請附上明顯的署名，例如「based on offer-radar by Steven Chen」並附回連結，我會很感謝。
**你不可以**把本指南當成自己的原創作品，或移除作者姓名。本授權依現狀提供，不附任何保證。

授權僅涵蓋本 repo 中的原創文字、圖表、範本和素材，不會改變此處提到的其他專案的授權。那些專案屬於各自的作者，沿用各自的條款。

## 致謝

撰寫本指南時參考了 santifer 的 [career-ops](https://github.com/santifer/career-ops)，這是另一個開源的求職系統（MIT 授權）。本 repo 沒有複製 career-ops 的任何檔案。在重用其程式碼或名稱前，請先閱讀它的授權與商標政策。
