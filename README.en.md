<div align="center">

# README Launchpad

</div>

<p align="center"><strong>An agent skill for writing, improving, and reviewing GitHub READMEs</strong></p>

<p align="center">Turn repository evidence into useful docs, demos, verified setup steps, and maintained translations.</p>

<p align="center"><a href="README.md">简体中文</a> · <a href="README.en.md">English</a> · <a href="README.zh-TW.md">繁體中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.es.md">Español</a></p>

<p align="center"><a href="#install-and-try">Install and try</a> · <a href="#example--write-a-readme-from-scratch">Writing example</a> · <a href="#why-readme-launchpad">Why Launchpad</a> · <a href="#features">Features</a> · <a href="SKILL.md">Skill instructions</a></p>

<p align="center">
  <a href="#example--write-a-readme-from-scratch">
    <img src="assets/readme-preview.en.png" alt="English writing example with a request for a first README draft and its expected deliverable." width="840">
  </a>
</p>

## Why README Launchpad?

For a quick Markdown draft, readme.so offers editable sections, and ReadmeAI can generate a draft from a repository. If you already use a host that loads Agent Skills, github-readme-generator also uses code, manifests, and tests to write, refresh, or audit a README. [readme.so](https://github.com/octokatherine/readme.so#readme) · [ReadmeAI](https://github.com/eli64s/readme-ai#readme) · [github-readme-generator](https://github.com/pekral/github-readme-generator#readme)

**Use README Launchpad when the README is a project entry point you plan to maintain.** A release can change the install command, make a demo outdated, and require updates across languages. The skill gives your agent one workflow for repository evidence, positioning, visual presentation, and pre-publish checks. The handoff records what actually ran, what was checked against source, and what still needs verification.

## Features

- **Verify facts and positioning.** Establish current behavior from code, configuration, manifests, and examples. When readers face a real choice, verify the relevant differences and explain who benefits.
- **Write and update the README.** Structure the introduction, features, copyable installation steps, and a first successful example. Draft from scratch, rewrite the page, edit one section, or review without editing.
- **Present visual evidence.** Choose real screenshots, command output, or diagrams and link to the relevant example or demo. Asset creation and rendering depend on the available tools.
- **Keep translations aligned.** Update claims, commands, navigation, and image descriptions across the selected languages, and check the links between versions.
- **Validate and hand off.** The bundled Python script checks local links, assets, language links, and common sensitive-text patterns. The agent checks external destinations, command results, and rendering separately, and reports their verification status.

## Use cases

- **Write from scratch** · Turn code, configuration, and working examples into the first README for a new or undocumented project.
- **Improve existing docs** · Rework the whole page, add a demo, or edit a single section. Update affected commands, links, and translations.
- **Review and recommend** · Prioritize problems with facts, setup, and presentation. Report the evidence and a suggested fix for each.
- **Prepare to publish** · Verify public links and assets, check for common sensitive material, and trace borrowed elements to their sources.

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
