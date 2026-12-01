<div align="center">

# README Launchpad

</div>

<p align="center"><strong>讓 AI Agent 把儲存庫事實寫成清楚、容易上手的 GitHub README</strong></p>

<p align="center">查證專案、安排頁面、呈現實際成果，並維護多語言版本。</p>

<p align="center"><a href="README.md">简体中文</a> · <a href="README.en.md">English</a> · <a href="README.zh-TW.md">繁體中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.es.md">Español</a></p>

<p align="center"><a href="#安裝與上手">安裝與上手</a> · <a href="#適用情境">適用情境</a> · <a href="SKILL.md">技能規則</a></p>

<p align="center">
  <a href="#試做一次-readme-審查">
    <img src="assets/readme-preview.zh-TW.png" alt="繁體中文 README 預覽，呈現可複製的審查指令與預期結果。點選前往上手步驟。" width="840">
  </a>
</p>

## 安裝與上手

README Launchpad 是一項 [Agent Skill](https://agentskills.io/specification)。將完整技能目錄放到所用助理的技能目錄，再依該助理的方式呼叫。審查需要讀取目標儲存庫，改寫需要編輯權限，執行命令和發布則取決於宿主能力與授權。

### 安裝範例 · Codex

在 macOS、Linux 或其他相容的 shell 中，先安裝 Git，再將儲存庫複製到 [Codex 使用者技能目錄](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills)：

```bash
mkdir -p "$HOME/.agents/skills"
git clone https://github.com/Zimzheng/readme-launchpad.git \
  "$HOME/.agents/skills/readme-launchpad"
```

如果已用 Git 複製過儲存庫，可以在原目錄執行 `git pull --ff-only`。

### 試做一次 README 審查

```text
用 readme-launchpad 審查目前儲存庫的 README。
按影響排序，指出安裝或首次使用的問題。
查證儲存庫裡的依據，先提出建議。
```

**預期結果。** 按優先順序列出問題，每項包含涉及的章節、查證依據與修改建議。

## 適用情境

- **新建或重寫** · 核對程式碼和範例，再安排首頁、展示、安裝與首次使用。
- **局部修改** · 修改指定段落，按需要同步相關連結、範例或翻譯。
- **審查或發布準備** · 找出難懂的步驟、無法執行的流程與缺少依據的描述。檢查公開素材，並追溯借鑑做法的來源。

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
