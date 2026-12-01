<div align="center">

# README Launchpad

</div>

<p align="center"><strong>面向 AI Agent 的 GitHub README 撰写、改写与审查技能</strong></p>

<p align="center">从仓库事实出发，组织内容、做演示、核验上手路径，并维护多语言版本。</p>

<p align="center"><a href="README.md">简体中文</a> · <a href="README.en.md">English</a> · <a href="README.zh-TW.md">繁體中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.es.md">Español</a></p>

<p align="center"><a href="#安装与上手">安装与上手</a> · <a href="#示例--从零撰写-readme">撰写示例</a> · <a href="#为什么用-readme-launchpad">为什么用</a> · <a href="#功能">功能</a> · <a href="SKILL.md">技能规则</a></p>

<p align="center">
  <a href="#示例--从零撰写-readme">
    <img src="assets/readme-preview.zh-CN.png" alt="简体中文撰写示例。展示如何请 Agent 编写 README 初稿，以及预期交付内容。" width="840">
  </a>
</p>

## 为什么用 README Launchpad

如果只需要快速拼出一份 Markdown，readme.so 提供可编辑的章节，ReadmeAI 可以从仓库生成草稿。已经有支持 Agent Skills 的助手时，github-readme-generator 也能依据代码、清单和测试撰写、更新或审查 README。 [readme.so](https://github.com/octokatherine/readme.so#readme) · [ReadmeAI](https://github.com/eli64s/readme-ai#readme) · [github-readme-generator](https://github.com/pekral/github-readme-generator#readme)

**README Launchpad 适合把 README 当作长期维护的项目入口。** 比如一次发版改了安装命令，演示截图和多个语言版本也要跟进。它把仓库核验、定位说明、视觉呈现和发布检查交给同一个 Agent 工作流，并让维护者在交付时看清哪些步骤实际跑过、哪些只查过源码、哪些还待验证。

## 功能

- **核对事实与定位。** 从代码、配置、依赖清单和示例确认项目现在能做什么。读者需要在相似方案之间选择时，核实差异并写清适用条件。
- **编写和更新 README。** 组织项目介绍、功能、可复制的安装命令与首次成功的示例。支持从零起草、整页改写、定点更新和只读审查。
- **设计视觉演示。** 选择真实截图、命令输出或图示，制作适合 GitHub 的呈现，并链接到对应示例或演示。生成与渲染取决于所用工具。
- **同步多语言版本。** 同步已选语言中的功能描述、命令、导航和图片说明，检查各版本是否互相链接。
- **校验与交付。** 随附的 Python 脚本可检查本地链接、资源、语言入口和常见敏感文本模式。Agent 另行核对外部链接、运行效果和页面呈现，记录每项验证的实际状态。

## 适用场景

- **从零撰写** · 根据代码、配置和使用示例，为新项目或缺少文档的仓库写出第一份 README。
- **改写已有文档** · 可以重构整页、补充演示或只更新一节，同步受影响的命令、链接和翻译。
- **只做审查** · 按影响列出事实、上手路径和页面呈现的问题，附上依据与修改建议。
- **发布前检查** · 验证可公开的链接与素材，检查常见敏感信息，并追溯采用内容的来源。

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
