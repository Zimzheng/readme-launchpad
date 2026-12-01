<a id="readme-launchpad"></a>

<div align="center">

# ![README Launchpad](assets/launchpad-cover.png)

</div>

<p align="center"><strong>面向 AI Agent 的 GitHub README 撰写、改写与审查技能</strong></p>

<p align="center">从仓库事实出发，组织内容、做演示、核验上手路径，并维护多语言版本。</p>

<p align="center"><a href="README.md">简体中文</a> · <a href="README.en.md">English</a> · <a href="README.zh-TW.md">繁體中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.es.md">Español</a></p>

<p align="center"><a href="#工作流">工作流</a> · <a href="#安装与上手">安装与上手</a> · <a href="#如何选择">如何选择</a> · <a href="SKILL.md">技能规则</a></p>

适合需要把上手路径、演示与多语言文档一起维护的仓库。一次改动涉及新的安装命令、预览和译版时，Agent 逐项核对，并交代哪些实际验证过。

## 工作流

### 定位与证据

- **核对事实与定位。** 从代码、配置、依赖清单和示例确认项目现在能做什么。读者需要在相似方案之间选择时，核实差异并写清适用条件。

### 撰写、改写与演示

- **编写和更新 README。** 组织项目介绍、功能、可复制的安装命令与首次成功的示例。支持从零起草、整页改写、定点更新和只读审查。
- **设计视觉演示。** 选择真实截图、命令输出或图示，制作适合 GitHub 的呈现，并链接到对应示例或演示。生成与渲染取决于所用工具。

### 多语言维护与发布检查

- **同步多语言版本。** 同步已选语言中的功能描述、命令、导航和图片说明，检查各版本是否互相链接。
- **校验与交付。** 随附的 Python 脚本可检查本地链接、资源、语言入口和常见敏感文本模式。Agent 另行核对外部链接、运行效果和页面呈现，记录每项验证的实际状态。

## 安装与上手

README Launchpad 是一个 [Agent Skill](https://agentskills.io/specification)。把整个技能目录放到所用助手配置的技能目录中，再按该助手的方式调用。撰写、改写和审查都会核对仓库资料。写入文件、执行命令和公开发布分别取决于宿主能力与任务授权。

### 安装示例 · Codex

在 macOS、Linux 或其他兼容的 shell 中，需要先安装 Git。以下命令克隆到 [Codex 用户技能目录](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills)：

```bash
mkdir -p "$HOME/.agents/skills"
git clone https://github.com/Zimzheng/readme-launchpad.git \
  "$HOME/.agents/skills/readme-launchpad"
```

已有 Git 克隆可以在原目录运行 `git pull --ff-only`。

### 示例 · 从零撰写 README

```text
用 readme-launchpad 为当前项目撰写 README。
先核对代码、配置与示例，再写项目介绍和上手步骤。
有可验证的结果时，选一份演示放到首页。
```

**预期交付**是一份 README 初稿，包含项目定位、可复制的上手步骤和适合该项目的示例。

<details>
<summary>展开查看撰写示例预览</summary>

<p align="center">
  <img src="assets/readme-preview.zh-CN.png" alt="简体中文撰写示例。展示如何请 Agent 编写 README 初稿，以及预期交付内容。" width="840">
</p>

</details>

## 如何选择

- **在浏览器中手动编排章节。** readme.so 提供可编辑、可拖放的章节，以及预览和导出。 [readme.so](https://github.com/octokatherine/readme.so#readme)
- **用 CLI 从仓库生成初稿。** ReadmeAI 支持多种模型服务，也提供离线模式。 [ReadmeAI](https://github.com/eli64s/readme-ai#readme)
- **让 Agent 按仓库证据撰写或审查。** github-readme-generator 也包含事实核对、交付前验证和只读审查；README Launchpad 在这类工作流中着重处理演示与译版的同步、公开发布前的素材与来源核对，以及验证状态的交接。 [同类技能的流程](https://github.com/pekral/github-readme-generator#readme)

## 校验

有 Python 3 时，可在技能仓库运行下面的校验。脚本检查本地链接、资源和常见敏感文本模式。产品事实、线上链接、实际运行和视觉效果需另行核对。

[写作与归因](references/readme-playbook.md) · [视觉设计](references/visual-design.md) · [验证与交付](references/verification.md)

```bash
python3 scripts/validate_readme.py README.md --repo-root .
```

## 参考来源

- **Skillshare** 提供了集中式语言切换、首屏任务入口和靠前的视觉演示参考。 [语言切换源码](https://github.com/runkids/skillshare/blob/main/README.md#L7-L9) · [项目首页](https://github.com/runkids/skillshare#readme)
- **Bane Sullivan 的 README 指南**启发了把简明安装与最小用法放在一起。 [指南原文](https://github.com/banesullivan/README)
- **GitHub 格式文档**提供章节链接和相对图片路径的语法依据。 [官方文档](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax#section-links)
- **uv** 的 Highlights 用短能力描述配深层文档链接；本页沿用这种层级，把完整细则留在手册。 [uv Highlights](https://github.com/astral-sh/uv#highlights)
