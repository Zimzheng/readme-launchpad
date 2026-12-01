<div align="center">

# README Launchpad

</div>

<p align="center"><strong>让 AI Agent 把仓库事实写成清晰、好上手的 GitHub README</strong></p>

<p align="center">核对项目、组织页面、展示真实效果，并维护多语言版本。</p>

<p align="center"><a href="README.md">简体中文</a> · <a href="README.en.md">English</a> · <a href="README.zh-TW.md">繁體中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.es.md">Español</a></p>

<p align="center"><a href="#安装与上手">安装与上手</a> · <a href="#适用场景">适用场景</a> · <a href="SKILL.md">技能规则</a></p>

<p align="center">
  <a href="#试一次-readme-审查">
    <img src="assets/readme-preview.zh-CN.png" alt="简体中文 README 渲染预览，展示一条可复制的审查请求和预期结果。点击查看上手步骤。" width="840">
  </a>
</p>

## 安装与上手

README Launchpad 是一个 [Agent Skill](https://agentskills.io/specification)。把整个技能目录放到所用助手配置的技能目录中，再按该助手的方式调用。审查需要读取目标仓库，改写需要编辑权限，执行命令和发布还取决于宿主能力与授权。

### 安装示例 · Codex

在 macOS、Linux 或其他兼容的 shell 中，需要先安装 Git。以下命令克隆到 [Codex 用户技能目录](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills)：

```bash
mkdir -p "$HOME/.agents/skills"
git clone https://github.com/Zimzheng/readme-launchpad.git \
  "$HOME/.agents/skills/readme-launchpad"
```

已有 Git 克隆可以在原目录运行 `git pull --ff-only`。

### 试一次 README 审查

```text
用 readme-launchpad 审查当前仓库的 README。
按影响排序，指出安装或首次使用的问题。
核对仓库里的依据，先给建议。
```

**你会得到**一份按优先级排列的问题清单，每项写明涉及的章节、核对依据和建议改法。

## 适用场景

- **新建或重写** · 从代码和示例核对功能，安排首屏、演示、安装与首次使用。
- **定点修改** · 只改指定的部分，按需更新相关链接、示例和翻译。
- **审查或发布准备** · 找出读不通、跑不通或证据不足的地方，检查公开素材并追溯引用来源。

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
