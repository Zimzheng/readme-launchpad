<div align="center">

# README Launchpad

</div>

<p align="center"><strong>為 AI Agent 提供 GitHub README 的撰寫、改寫與審查流程</strong></p>

<p align="center">根據儲存庫資料安排內容、呈現範例、查證上手步驟，並維護多語言版本。</p>

<p align="center"><a href="README.md">简体中文</a> · <a href="README.en.md">English</a> · <a href="README.zh-TW.md">繁體中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.es.md">Español</a></p>

<p align="center"><a href="#安裝與上手">安裝與上手</a> · <a href="#範例--從零撰寫-readme">撰寫範例</a> · <a href="SKILL.md">技能規則</a></p>

<p align="center">
  <a href="#範例--從零撰寫-readme">
    <img src="assets/readme-preview.zh-TW.png" alt="繁體中文撰寫範例。示範如何請 Agent 撰寫 README 初稿，以及預期交付內容。" width="840">
  </a>
</p>

## 適用情境

- **從零撰寫** · 根據程式碼、設定與可用範例，為新專案或缺少文件的儲存庫寫第一份 README。
- **改寫既有文件** · 重整整頁、補充展示或只修改一節，並同步受影響的命令、連結與翻譯。
- **只做審查** · 按影響排列專案事實、上手步驟和頁面呈現的問題，提供依據與修改建議。
- **發布前檢查** · 查證公開連結與素材，檢查常見敏感資訊，並追溯採用內容的來源。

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

## 驗證

有 Python 3 時，可在技能儲存庫中執行以下檢查。指令碼會檢查本機連結、資源與常見敏感文字模式。產品事實、線上連結、實際執行與視覺效果需另外驗證。

[寫作與歸因](references/readme-playbook.md) · [視覺設計](references/visual-design.md) · [驗證與交付](references/verification.md)

```bash
python3 scripts/validate_readme.py README.md --repo-root .
```

## 參考來源

- **Skillshare** 提供集中式語言切換、首頁操作入口與前段預覽的參考。 [語言切換原始碼](https://github.com/runkids/skillshare/blob/main/README.md#L7-L9) · [專案首頁](https://github.com/runkids/skillshare#readme)
- **Bane Sullivan 的 README 指南**啟發了先呈現簡明安裝，再給出最小用法。 [指南原文](https://github.com/banesullivan/README)
- **GitHub 格式文件**提供章節連結和相對圖片路徑的語法依據。 [官方文件](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax#section-links)
