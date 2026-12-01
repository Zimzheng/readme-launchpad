<a id="readme-launchpad"></a>

<div align="center">

# ![README Launchpad](assets/launchpad-cover.png)

</div>

<p align="center"><strong>為 AI Agent 提供 GitHub README 的撰寫、改寫與審查流程</strong></p>

<p align="center">根據儲存庫資料安排內容、呈現範例、查證上手步驟，並維護多語言版本。</p>

<p align="center"><a href="README.md">简体中文</a> · <a href="README.en.md">English</a> · <a href="README.zh-TW.md">繁體中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.es.md">Español</a></p>

<p align="center"><a href="#工作流程">工作流程</a> · <a href="#安裝與上手">安裝與上手</a> · <a href="#如何選擇">如何選擇</a> · <a href="SKILL.md">技能規則</a></p>

適合需要同步維護上手步驟、展示與多語言說明的儲存庫。一項變更牽動上述內容時，Agent 逐項核對，並說明哪些已完成實際驗證。

## 工作流程

### 定位與證據

- **查證事實與定位。** 依程式碼、設定、清單和範例確認目前功能。讀者需要在相近方案間選擇時，查證相關差異並說明適用條件。

### 撰寫、改寫與展示

- **撰寫與更新 README。** 安排專案介紹、功能、可複製的安裝步驟與首次成功的範例。可從零起草、改寫整頁、修改單節或進行唯讀審查。
- **設計視覺展示。** 選擇真實截圖、命令輸出或圖示，並連到對應範例或展示。素材製作與頁面呈現取決於可用工具。

### 多語言維護與發布檢查

- **同步多語言版本。** 更新所選語言中的功能描述、命令、導覽與圖片說明，檢查各版本是否互相連結。
- **驗證與交付。** 隨附的 Python 指令碼檢查本機連結、資源、語言入口及常見敏感文字模式。Agent 另外檢查外部連結、執行結果與頁面呈現，記錄各項驗證狀態。

## 安裝與上手

README Launchpad 是一項 [Agent Skill](https://agentskills.io/specification)。將完整技能目錄放到所用助理的技能目錄，再依該助理的方式呼叫。撰寫、改寫與審查都會查證儲存庫資料。修改檔案、執行命令和公開發布分別取決於宿主能力與任務授權。

### 安裝範例 · Codex

在 macOS、Linux 或其他相容的 shell 中，先安裝 Git，再將儲存庫複製到 [Codex 使用者技能目錄](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills)：

```bash
mkdir -p "$HOME/.agents/skills"
git clone https://github.com/Zimzheng/readme-launchpad.git \
  "$HOME/.agents/skills/readme-launchpad"
```

如果已用 Git 複製過儲存庫，可以在原目錄執行 `git pull --ff-only`。

### 範例 · 從零撰寫 README

```text
用 readme-launchpad 為目前的專案撰寫 README。
先查證程式碼、設定和範例，再寫專案介紹與上手步驟。
有可查證的成果時，選一項放到首頁展示。
```

**預期交付**是一份 README 初稿，包含專案介紹、可複製的上手步驟，以及適合這個專案的範例。

## 如何選擇

**需要同步維護說明、展示和譯版時，可優先考慮 README Launchpad。** 例如 CLI 改了安裝方式，Agent 可在同一次變更更新主 README、受影響的譯版和展示連結，交付時說明哪些命令實際執行過、哪些依原始碼確認。這個儲存庫就是實例：五種語言共用一套導覽，隨附的指令碼可一次檢查各版的本機連結、圖片路徑及語言切換。

- **在瀏覽器中手動編排段落。** readme.so 支援編輯、拖放、預覽與匯出。 [readme.so](https://github.com/octokatherine/readme.so#readme)
- **透過 CLI 從儲存庫產生初稿。** ReadmeAI 支援多種模型服務，也提供離線模式。 [ReadmeAI](https://github.com/eli64s/readme-ai#readme)
- **重點是依原始碼撰寫或進行唯讀審查。** github-readme-generator 提供證據規則與交付前驗證，也支援唯讀審查。 [同類技能的流程](https://github.com/pekral/github-readme-generator#readme)

## 驗證

有 Python 3 時，可在技能儲存庫中執行以下檢查。指令碼會檢查本機連結、資源與常見敏感文字模式。產品事實、線上連結、實際執行與視覺效果需另外驗證。

[寫作與歸因](references/readme-playbook.md) · [視覺設計](references/visual-design.md) · [驗證與交付](references/verification.md)

```bash
python3 scripts/validate_readme.py README.md --repo-root . \
  --variants README.en.md README.zh-TW.md README.ja.md README.es.md
```

## 參考來源

- **Skillshare** 提供集中式語言切換、首頁操作入口與前段預覽的參考。 [語言切換原始碼](https://github.com/runkids/skillshare/blob/main/README.md#L7-L9) · [專案首頁](https://github.com/runkids/skillshare#readme)
- **Bane Sullivan 的 README 指南**啟發了先呈現簡明安裝，再給出最小用法。 [指南原文](https://github.com/banesullivan/README)
- **GitHub 格式文件**提供章節連結和相對圖片路徑的語法依據。 [官方文件](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax#section-links)
- **uv** 在 Highlights 中以簡短的功能描述連到詳細文件；本頁也把流程細節留在手冊。 [uv Highlights](https://github.com/astral-sh/uv#highlights)
