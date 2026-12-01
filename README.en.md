<a id="readme-launchpad"></a>

<div align="center">

# ![README Launchpad](assets/launchpad-cover.png)

</div>

<p align="center"><strong>An agent skill for writing, improving, and reviewing GitHub READMEs</strong></p>

<p align="center">Turn repository evidence into useful docs, demos, verified setup steps, and maintained translations.</p>

<p align="center"><a href="README.md">简体中文</a> · <a href="README.en.md">English</a> · <a href="README.zh-TW.md">繁體中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.es.md">Español</a></p>

<p align="center"><a href="#workflow">Workflow</a> · <a href="#install-and-try">Install and try</a> · <a href="#choosing-a-tool">Choosing a tool</a> · <a href="SKILL.md">Skill instructions</a></p>

For repositories that maintain setup instructions, demos, and translations together. When one change touches all three, the agent checks each affected item and records what it actually verified.

## Workflow

### Positioning and evidence

- **Verify facts and positioning.** Establish current behavior from code, configuration, manifests, and examples. When readers face a real choice, verify the relevant differences and explain who benefits.

### Writing, revision, and demos

- **Write and update the README.** Structure the introduction, features, copyable installation steps, and a first successful example. Draft from scratch, rewrite the page, edit one section, or review without editing.
- **Present visual evidence.** Choose real screenshots, command output, or diagrams and link to the relevant example or demo. Asset creation and rendering depend on the available tools.

### Translations and release checks

- **Keep translations aligned.** Update claims, commands, navigation, and image descriptions across the selected languages, and check the links between versions.
- **Validate and hand off.** The bundled Python script checks local links, assets, language links, and common sensitive-text patterns. The agent checks external destinations, command results, and rendering separately, and reports their verification status.

## Install and try

README Launchpad is an [Agent Skill](https://agentskills.io/specification). Place the complete skill directory where your assistant loads skills, then invoke it using that assistant’s conventions. Writing, editing, and review use evidence from the repository. Changing files, executing commands, and publishing each depend on the host and the permissions for the task.

### Installation example · Codex

With Git installed, run this in a compatible shell on macOS, Linux, or another environment to clone into the [Codex user skills directory](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills):

```bash
mkdir -p "$HOME/.agents/skills"
git clone https://github.com/Zimzheng/readme-launchpad.git \
  "$HOME/.agents/skills/readme-launchpad"
```

For an existing Git clone, run `git pull --ff-only` in its original directory.

### Example · Write a README from scratch

```text
Use readme-launchpad to write this project’s README.
Check the code, configuration, and examples first.
Explain the project and show how to get started.
```

**Expected deliverable.** A first README draft with a clear introduction, copyable setup steps, and a relevant example.

<details>
<summary>View the writing example preview</summary>

<p align="center">
  <img src="assets/readme-preview.en.png" alt="English writing example with a request for a first README draft and its expected deliverable." width="840">
</p>

</details>

## Choosing a tool

- **Assemble sections in a browser.** readme.so supports editing and arranging sections, previewing the README, and exporting it. [readme.so](https://github.com/octokatherine/readme.so#readme)
- **Generate a first draft from a repository with a CLI.** ReadmeAI supports multiple model services and an offline mode. [ReadmeAI](https://github.com/eli64s/readme-ai#readme)
- **Have an agent write or audit from repository evidence.** github-readme-generator also covers evidence, pre-handoff validation, and read-only audits. README Launchpad emphasizes keeping demos and translations aligned, checking assets and credit before publication, and recording verification status in the handoff. [Peer skill workflow](https://github.com/pekral/github-readme-generator#readme)

## Validate

With Python 3, run this check from the skill repository. The script checks local links, assets, and common sensitive-text patterns. Verify product claims, live links, command behavior, and rendering separately.

[Writing and attribution](references/readme-playbook.md) · [Visual design](references/visual-design.md) · [Verification and handoff](references/verification.md)

```bash
python3 scripts/validate_readme.py README.md --repo-root .
```

## References

- **Skillshare** inspired the shared language switcher, prominent task links, and early preview. [Language links in source](https://github.com/runkids/skillshare/blob/main/README.md#L7-L9) · [Project homepage](https://github.com/runkids/skillshare#readme)
- **Bane Sullivan’s README guide** informed the pairing of simple installation with a minimal usage example. [Original guide](https://github.com/banesullivan/README)
- **GitHub’s formatting documentation** specifies section links and relative image paths. [Official documentation](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax#section-links)
- **uv** pairs short capability descriptions with deeper documentation in Highlights. Here, workflow details likewise live in the playbook. [uv Highlights](https://github.com/astral-sh/uv#highlights)
