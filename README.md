# README Launchpad

[简体中文](README.md) · [English](README.en.md)

**让 Codex 根据仓库里的事实，写出读得懂、能上手的 GitHub README。**

从核对功能和命令，到组织首页、演示和多语言版本。可以整页改写，也可以只修一节或先做审查。

[安装与试用](#安装与试用) · [看改版实例](#改版实例) · [查看技能规则](SKILL.md)

## 安装与试用

新安装需要 Git。把技能装到 [Codex 的用户技能目录](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills)：

```bash
mkdir -p "$HOME/.agents/skills"
git clone https://github.com/Zimzheng/readme-launchpad.git \
  "$HOME/.agents/skills/readme-launchpad"
```

在目标仓库中打开 Codex，输入下面这段请求。首次试用会得到按优先级排序的问题清单，每条指出涉及的章节和建议改法。

```text
用 $readme-launchpad 审查当前仓库的 README，暂时只给建议。
按优先级列出影响首次上手的问题，核对安装命令，并说明每条建议对应的章节。
中文为主，已有英文版也一起检查。
```

准备动手时，可以改成“按审查结果改写 README 并同步英文版”，或指定一个章节，例如“只修正安装说明和对应英文”。

已有 Git 克隆可在原目录执行 `git pull --ff-only`。其他支持 `SKILL.md` 的 Agent 可以按宿主配置加载整个技能目录。随附校验器需要 Python 3。

## 改版实例

**这份 README 就是一次实际改版。** [查看改版前的版本](https://github.com/Zimzheng/readme-launchpad/blob/68c1473d439ff1f0574f8fd12b083fa2de5496ca/README.md)

- **缩短上手路径。** 把安装和第一条可直接使用的审查请求放到长篇说明之前，并写明会得到什么结果。
- **让页面本身成为示例。** 首页直接链接改版实例；工作流图移到方法说明，供想了解过程的读者查看。
- **把参考写具体。** 每条署名说清采用了什么做法，并链接到能说明这项做法的原始页面。

## 工作方式

[![README Launchpad 工作流示意图。涵盖语言选择、仓库核验、编写与发布检查。](assets/readme-launchpad-workflow.svg)](SKILL.md)

Agent 根据代码、配置和示例核对描述与命令，然后按读者需要组织上手路径和演示。已有语言版本同步更新。交付时说明实际查过什么，例如是否执行安装和是否检查渲染页面。

在技能仓库中可运行随附的机械校验：

```bash
python3 scripts/validate_readme.py README.md --repo-root . --variants README.en.md
```

校验器检查本地链接、资源、语言入口和常见敏感文本模式。命令是否能运行、外部链接是否打开正确内容、页面是否易读，需要另外验证。

[内容与归因](references/readme-playbook.md) · [视觉设计](references/visual-design.md) · [验证与交付](references/verification.md)

## 参考来源

- **Skillshare** 的首屏任务导航启发了顶部的安装和实例入口；它的团队使用场景启发了用一条实际任务说明读者如何开始。 [首屏导航](https://github.com/runkids/skillshare#readme) · [团队使用场景](https://github.com/runkids/skillshare#why-skillshare)
- **Bane Sullivan 的 README 指南** 提出的最小用法和简明安装，体现在连续呈现的安装命令和首次审查请求。 [指南原文](https://github.com/banesullivan/README)
- **GitHub 官方格式文档** 是页内跳转和相对图片路径的语法依据。 [章节链接与相对路径](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax#section-links)
