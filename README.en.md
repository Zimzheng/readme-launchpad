# README Launchpad

[简体中文](README.md) · [English](README.en.md)

**Help Codex turn repository facts into a GitHub README readers can understand and use.**

Verify features and commands, then organize the landing page, previews and language variants. Ask for a full rewrite, one section, or a review first.

[Install and try](#install-and-try) · [See the redesign](#see-the-redesign) · [Read the skill](SKILL.md)

## Install and try

A fresh installation requires Git. Clone the skill into the [Codex user skills directory](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills):

```bash
mkdir -p "$HOME/.agents/skills"
git clone https://github.com/Zimzheng/readme-launchpad.git "$HOME/.agents/skills/readme-launchpad"
```

Open Codex in the target repository and send the prompt below. The first review gives you a prioritized list of issues with the affected section and a suggested fix for each.

```text
Use $readme-launchpad to review this repository's README and suggest changes first.
Prioritize problems that affect first use, verify the install commands, and name the section for each finding.
Use Simplified Chinese as the primary language and review the existing English version too.
```

When you are ready to edit, ask for a rewrite based on the review and a matching English version, or scope it to one section such as installation.

To update an existing Git clone, run `git pull --ff-only` in its original directory. Other agents that read `SKILL.md` can load the complete skill directory using their host configuration. The bundled validator requires Python 3.

## See the redesign

**This README is a worked example.** [View the previous version](https://github.com/Zimzheng/readme-launchpad/blob/68c1473d439ff1f0574f8fd12b083fa2de5496ca/README.en.md)

- **Shorter path to a first result.** Installation and a copyable review request appear before the workflow explanation, with the expected result stated up front.
- **A real example on the page.** The opening links directly to the redesign. The workflow diagram sits with the explanation for readers who want the details.
- **Credits tied to specific choices.** Each credit explains the practice adopted and links to the page that documents or demonstrates it.

## How it works

[![README Launchpad workflow showing language choice, repository verification, writing and publishing checks.](assets/readme-launchpad-workflow.en.svg)](SKILL.md)

The agent checks claims and commands against code, configuration and examples, then organizes first use and previews around reader needs. It updates existing language variants together and reports the checks it performed, such as running the install steps or reviewing a rendered page.

Run the bundled mechanical check from the skill repository:

```bash
python3 scripts/validate_readme.py README.md --repo-root . --variants README.en.md
```

The validator checks local links, assets, language switches and common sensitive-text patterns. Verify commands, external destinations and visual readability separately.

[Writing and attribution](references/readme-playbook.md) · [Visual design](references/visual-design.md) · [Verification and handoff](references/verification.md)

## References

- **Skillshare** inspired the opening navigation to installation and the example. Its team scenario informed the decision to show one practical first task. [Opening navigation](https://github.com/runkids/skillshare#readme) · [Team scenario](https://github.com/runkids/skillshare#why-skillshare)
- **Bane Sullivan's README guide** recommends minimal usage examples and simple installation, reflected here in the adjacent install commands and first review prompt. [Original guide](https://github.com/banesullivan/README)
- **GitHub's formatting documentation** specifies the syntax for section jumps and relative image paths. [Section links and relative paths](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax#section-links)
