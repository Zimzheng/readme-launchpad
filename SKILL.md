---
name: readme-launchpad
description: Create, improve, or audit GitHub project READMEs with tailored visual layouts, verified quick starts, clickable demos, and privacy-aware publishing checks. Use for repository landing pages, README design, targeted documentation fixes, and release-readiness reviews.
---

# README Launchpad

Create a README that lets a new visitor understand the project, see a credible
example, install it, and take the next useful action without reading the code.

## Choose the task scope

Route from the user's request; ask only when the intended scope is unclear:

- **Create or redesign:** discover the product, choose a visual direction, and
  draft the page around the primary reader's first successful use.
- **Targeted improvement:** edit the requested sections and dependent links or
  translations only. Preserve the existing identity and unrelated content.
- **Audit:** report prioritized findings with file locations and concrete fixes;
  do not edit unless requested.

Identify the primary reader (evaluator, user, contributor, or operator) and the
project's distribution model. A published package, source-only project, hosted
app, and research artifact need different quick starts. Check publication before
suggesting a package install; distinguish using the product from building it.
For a portable skill, keep the description and main workflow host-neutral.
Put host-specific paths and invocation in labeled examples, and describe only
the integration and permissions the repository or host documentation establishes.

## Keep the README about the current product

A README explains what the project does now, who it serves, and how to use it. For a general
update, reassess the whole page against current behavior. Put release history and migration details
in release notes, a changelog or linked migration guidance. If an existing or requested release
callout serves readers and has a maintenance process, keep it brief and link to the full notes.
Explain lasting capabilities in their relevant sections.

Within the authorized scope, remove or rewrite stale defaults, claims, commands, screenshots,
comparisons and limitations. Consolidate duplicate capability statements. Update existing sections
and requested translations together; adding a correct paragraph does not fix contradictory old text.
For a targeted edit, preserve unrelated material and report broader findings without expanding scope.

Order sections around the primary reader's first decision. A product evaluator may want credible
evidence first, while a user arriving to install may need the shortest working path immediately.
When both groups are common, put the main action near the top and give readers a direct route to
the preview or quick start if it sits further down. Prefer concrete outcomes over feature inventories.
When the project supports distinct workflows, make their main outcomes visible
in the overview. Present the quick start as one representative example.
Show the project's concrete capabilities and their outputs even when the
README already includes use cases. Ground both in the current implementation.
Group the core capabilities by how readers use the product. Give the
evidence-backed capabilities that matter to adoption more space or a clearer
example, while keeping the rest of the workflow visible.

Keep attribution accurate and brief near the end, with links to preserved notices and licenses.
A long upstream comparison or innovation inventory belongs in a linked document unless choosing
between projects is a central reader task or the user asks for it. Never remove required notices.

## Preserve the task context

Use the user's explicitly selected primary and optional languages. Ask only when
that choice is missing; preserve it across follow-up edits in the same task.
Do not infer language from account locale or folder names. Put the primary
language in `README.md` and link only requested, existing variants.

Read [readme-playbook.md](references/readme-playbook.md) when planning or auditing
content structure, or working on language assets, host installation, attribution, or release evidence.

## Discover the product before writing

- Inspect the repository structure, package manifests, executable entry points,
  existing docs, demos, and deployment configuration.
- Identify the audience, the one-sentence value proposition, the shortest
  successful install/run path, and what evidence can demonstrate the result.
- For a whole-page draft, redesign, or audit, assess what the intended reader
  would realistically use instead. If that choice matters and the project has
  a substantiated reason to be chosen, explain it near the overview. Use the
  [positioning procedure](references/readme-playbook.md#10-position-the-project-among-alternatives).
  Inspect the closest alternatives and explicitly acknowledge relevant overlap.
  Keep targeted edits within their requested scope.
- Verify installation commands against the repository's actual files and tools.
  Do not publish placeholder commands, untested package names, or guessed URLs.
- Preserve useful project-specific information. Keep the README as a landing
  page; move exhaustive API or implementation reference to linked documents.

- Identify what the model, executable scripts, host environment and user each do.
  Describe dependencies and prerequisites without assigning one layer's capability
  to another.
- When generalizing a project, inspect claims, terms, examples, defaults and
  exclusions for assumptions inherited from the original client or use case.
  Retain intentional domain scope; do not broaden the product beyond evidence.

## Design the page

For creation, redesign, or visual polish, read
[visual-design.md](references/visual-design.md). Preserve a user-specified style;
otherwise choose a suitable direction and briefly state the choice. Do not block
progress on an optional aesthetic preference.

Deliver the actual Markdown layout and useful visual assets when tools permit.
A title, badge wall, and decorative banner alone do not establish visual quality.
Choose evidence of the product's result; keep setup commands as copyable text.
Use available image/design tools only when they add value. Never make an external
README generator, image skill, API key, or hosted service a required dependency.
If the user requests readme-ai, treat its output as a draft: verify facts and
commands, remove generic sections, and inspect the final GitHub-compatible page.

## Build the README

- Put the project name, a concrete one-sentence description, and the most
  useful action near the top. Use badges only when they convey maintained facts.
- Include a visual demonstration when it helps readers judge the product:
  screenshots, a short GIF, a terminal capture, a diagram, or an explicitly
  labeled illustrative mockup. Never present a mockup as a live result.
- Make preview images clickable when a richer destination exists. Use repository
  relative paths for image assets and internal documentation links.
- When a full HTML report, app, or interactive sample cannot render inside
  GitHub Markdown, link the preview image to a verified public demo page or
  clearly label the source-file destination.
- Localize editable illustrations, captions and alt text alongside each README.
  Authentic screenshots may retain the real UI language; explain any mismatch.
  Preserve equivalent capabilities and limitations across language versions.
- For genuinely supported hosts, state install locations, invocation, prerequisites
  and verification status. Distinguish native skill discovery from manual reading,
  and local installation from cloud availability. Verify changing host conventions
  against official documentation; do not add hosts solely to fill a table.
- Give one complete, copyable path from required prerequisites to a recognizable first result.
  Group supported alternatives by platform or audience when useful. Keep contributor setup separate.
- Use concise sections chosen for the project: overview, demo, features, quick
  start, usage, architecture, configuration, examples, documentation,
  contributing, security, and license. Omit sections that add no value.

## Privacy and publishing

- Use fictional or sanitized examples for public demonstrations unless the user
  explicitly approves real project material. Explain that sample data is
  fictional when readers could mistake it for a finding or customer deployment.
- Before a public commit or push, scan staged content for local paths, tokens,
  credentials, personally identifying material, private research artifacts, and
  accidental output files. Remove only the findings relevant to public release.
- Do not create a repository, enable GitHub Pages, push, or alter a remote until
  the user authorizes that external action. If hosting is needed for a clickable
  HTML demo, prepare the files and configuration first; request authorization
  immediately before enabling or publishing the public site if not already authorized.
- Preserve specific publishing authorization across follow-up edits to the same
  repository. Ask again only when destination, visibility or scope changes.
- For each borrowed element, state what was used and link to the most direct
  verified source. Follow forks, curated lists, and local attributions upstream
  when they point to the origin of that element. Follow the attribution procedure
  in [readme-playbook.md](references/readme-playbook.md) and preserve required notices.

## Verify before handoff

Read [verification.md](references/verification.md) for scoped checks and handoff.
For targeted edits, verify the affected flow rather than rebuilding the project.

Run the skill's `scripts/validate_readme.py` with the target repository paths, e.g.
`python3 /path/to/skill/scripts/validate_readme.py README.md --repo-root . --variants README.en.md`
(adapt the variant list to the task) when Python is
available. Resolve its errors and review warnings. Also render or inspect visual
assets when possible, test the shortest documented install path, and verify that
each clickable demo destination is reachable in the intended public context.

- Use `--publish-files` for the actual text files being released, including assets
  and examples when applicable; inspect binary assets visually. Pattern scanning
  is a limited aid, not proof that private content is absent.
- Report evidence precisely: copy/install tests, executable tests, host discovery,
  full invocation, external links and visual review are separate checks. Mark
  untested claims explicitly; mechanical validation does not prove usability.
- After authorized publishing, inspect the real default-branch README, images,
  language links and demo destinations. Compare intended files with remote content
  and keep local deliverables/archives consistent. Do not enable hosting merely
  to satisfy a demo preference. Stop after the requested result is verified;
  explain a concrete blocker if verification is unavailable.
