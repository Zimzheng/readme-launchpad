<div align="center">

# README Launchpad

</div>

<p align="center"><strong>Give AI agents a workflow for clear, usable GitHub READMEs</strong></p>

<p align="center">Verify the repository, organize the page, show real results, and maintain language variants.</p>

<p align="center"><a href="README.md">简体中文</a> · <a href="README.en.md">English</a> · <a href="README.zh-TW.md">繁體中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.es.md">Español</a></p>

<p align="center"><a href="#install-and-try">Install and try</a> · <a href="#use-cases">Use cases</a> · <a href="SKILL.md">Skill instructions</a></p>

<p align="center">
  <a href="#try-a-readme-review">
    <img src="assets/readme-preview.en.png" alt="Rendered English README preview with a copyable review prompt and its expected result. Opens the quick start." width="840">
  </a>
</p>

## Install and try

README Launchpad is an [Agent Skill](https://agentskills.io/specification). Place the complete skill directory where your assistant loads skills, then invoke it using that assistant’s conventions. Review requires repository access. Editing, command execution, and publishing depend on the host’s capabilities and the permissions available for the task.

### Installation example · Codex

With Git installed, run this in a compatible shell on macOS, Linux, or another environment to clone into the [Codex user skills directory](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills):

```bash
mkdir -p "$HOME/.agents/skills"
git clone https://github.com/Zimzheng/readme-launchpad.git \
  "$HOME/.agents/skills/readme-launchpad"
```

For an existing Git clone, run `git pull --ff-only` in its original directory.

### Try a README review

```text
Use readme-launchpad to review this repository’s README.
Prioritize issues that affect installation or first use.
Verify the evidence and suggest fixes before editing.
```

**Expected result.** A prioritized list of issues with the affected section, repository evidence, and a suggested fix.

## Use cases

- **Create or rewrite** · Verify features against code and examples, then organize the opening, demo, installation, and first use.
- **Edit a section** · Revise the requested portion and update its links, examples, or translations as needed.
- **Review or prepare to publish** · Find confusing steps, broken first-use paths, or unsupported claims. Review what will be published and trace borrowed elements to their sources.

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
