# GitHub README playbook

Use this reference after the user has supplied or confirmed the README languages and the
repository has been inspected.

## 1. Information architecture

A README is a landing page and an operational starting point. Choose sections
based on evidence in the repository instead of mechanically filling a template.

| Reader question | Suitable README element |
|---|---|
| What is this? | Name and concrete one-sentence description |
| What can it do? | Concrete capabilities, the inputs they use, and the results they deliver |
| When would I choose it? | A use case plus a substantiated reason to choose it among the reader's options, when relevant |
| What does it look like? | Screenshot, GIF, terminal recording, diagram, or labeled mockup |
| Can I try it now? | Shortest verified install and run commands |
| How does it fit my work? | Brief usage example, architecture note, or linked demo |
| Where do I go next? | Documentation, examples, issue tracker, contribution and license links |

Give both the reader evaluating the project and the reader ready to try it a
clear entry point when they are common audiences. A visual product can open
with the result and link directly to setup. A small CLI or library can show a
runnable example early. Use brief jump links when useful sections sit far apart.

In a longer README, let each section answer a distinct question. Use the
opening for positioning, a short scenario for who benefits and when, and
examples for what readers can do. Pair each selected capability with a
representative command, visible result, or guide. When an explanation spans
several components, a compact input-to-output diagram can show the relationship
at a glance. Put exhaustive command lists and implementation detail in linked
reference docs.

Map capability coverage before deciding how much space each item gets. Group
related capabilities by workflow stage or reader goal. Give each group an
observable output. Emphasize a capability with an example or link when it
changes how a reader would choose or adopt the project. Merge duplicate
use-case and feature lists when both sections answer the same question.

Use a GitHub alert for guidance readers could miss and act on, such as an
installation prerequisite or a decision that affects setup. Keep alerts
sparse so the main action stays easy to find.

## 2. Visual demo patterns

### Static product or report preview

Store a stable asset under `assets/`, `docs/assets/`, or `screenshots/`. Use
descriptive alt text and a relative path:

```md
[![Report preview](assets/report-preview.svg)](https://example.github.io/project/demo.html)
```

The image is clickable; the destination should be a live demo, a verified HTML
preview, or a source-file page clearly labeled as such. GitHub Markdown does
not safely embed arbitrary interactive HTML, so do not promise inline
interactivity inside a README.

### Interaction explanation

Use a secondary diagram or caption to explain a behavior a static screenshot
cannot show: anchors, filtering, responsive layout, print rules, or an
authorization flow. Keep it subordinate to the primary product preview.

### Example safety

Prefer a synthetic scenario. Mark it “示例”, “演示”, or “fictional” wherever a
reader could interpret it as a real customer, metric, source, or deployment.

## 3. Installation and usage

Give the shortest suitable working route first and link it from the opening
when other installation routes appear before it. Group commands that must run
in sequence into a copyable block and include path creation when needed:

```bash
mkdir -p ~/.example/skills
git clone https://github.com/owner/project.git ~/.example/skills/project
```

Do not use `<repository-url>`, invented versions, or generic placeholders when
the user wants copyable installation instructions. Group alternatives by the
actual decision the reader makes, such as OS or package manager. Use a small
table when readers need to compare options and headings when they can recognize
their route directly. Keep user installation separate from contributor setup.
Give the first-use sequence an observable outcome, such as a created file, a
successful sync, or a page that opens.

## 4. Language variants

Ask only if the task lacks an explicit choice; reuse confirmed preferences during follow-up edits. Use the requested primary language in `README.md`.
When optional variants are requested, make each a maintained peer document:

```md
[简体中文](README.md) | [English](README.en.md)
```

Do not create an unrequested translation or add a language switcher that points
to nonexistent files.

For several languages, show each language in its own name and keep the same
switcher on every version. Check the paths in both directions and check local
section anchors after translation. When a central preview contains instructional
text, render it from each locale's example or use a language-neutral visual.

## 5. Release checklist

- Claims, commands, links, package names, and asset paths match the repository.
- Previews have useful alt text and their links have a verified destination.
- Sample content has no customer data, local paths, account identifiers, tokens,
  private research, or screenshots with sensitive text.
- The README separates facts, examples, and future plans.
- The staging diff contains only intended documentation and asset files.
- Remote publishing, hosted demos, repository creation, and Pages settings have
  direct user authorization.

## 6. Language assets and generalization

Treat each requested language version as a complete reading experience: body,
editable preview, caption, alt text and linked example instructions. Use separate
localized illustrations when their embedded text is meaningful. Label mockups as
illustrations. Do not translate an authentic screenshot into a purported real UI.

Audit a reusable project's positioning for inherited client assumptions: named
customers, domain jargon, value claims, fixed steps, default duration, chapter
counts and oddly specific exclusions. Replace accidental assumptions with the
project's actual supported scope. Keep useful examples, marked as examples;
generalization does not require deleting the project's intentional specialty.

## 7. Capability and installation evidence

Separate model-generated work, deterministic scripts, host features and user
judgment. For supported hosts, document native discovery location, invocation,
prerequisites and applicable local/project/cloud scope. For hosts without a native
mechanism, describe manual instruction loading without claiming installation.
Use official documentation for changing conventions and record when checked.

Do not collapse these evidence levels:

| Evidence | What it establishes |
|---|---|
| Files copied to destination | Installer behavior, not host discovery |
| Script tests passed | Tested executable behavior, not model writing quality |
| Host recognized skill | Discovery, not a complete successful invocation |
| End-to-end invocation | The tested host and scenario only |
| Published page inspected | Observed rendering and navigation only |

## 8. Attribution and release acceptance

For each element adopted from another source, identify what was taken or adapted
and locate the original README section, asset, code, or specification that supplies
it. Inspect the reference's credits, file history, or fork relationship when
those can establish provenance. For a fork or collection, follow the link to
the upstream file or featured project's own example. Cite the intermediary only
for a distinct contribution actually used or when discovery itself is relevant.
If an earlier origin cannot be verified, describe the checked page as the observed
reference and avoid claiming it originated the technique.

Make the relationship clear in each requested README. Use concise element-level
credits near the end of the page, except where placement is required by the license
or where credit beside the element is clearer. Inspect licenses for reused code,
assets or text and preserve required notices through the entire upstream chain.
Document runtime dependencies with setup and cite official documentation for
syntax or host requirements. Verify source links and keep credits equivalent
across requested translations.

Sources for this skill's guidance:

- [runkids/skillshare](https://github.com/runkids/skillshare#why-skillshare)
  illustrates early action links, a representative scenario and deeper examples.
- [banesullivan/README](https://github.com/banesullivan/README) recommends
  showing minimal examples and making installation easy to find and understand.
- [GitHub's formatting reference](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)
  documents section anchors and relative links.
- [matiassingers/awesome-readme](https://github.com/matiassingers/awesome-readme#examples)
  is the upstream index behind the previously cited `usman-idris/readme-examples`
  fork. Follow the individual project links when adapting a particular example.

Reuse explicit authorization for the same publishing destination and scope.
Prepare reviewable files before seeking any new authorization. After publishing,
check the actual default branch, localized images, language switches, demo
landing pages and intended remote contents. Synchronize promised archives and
local copies. Record what could not be tested without claiming success.

The validator accepts multiple README variants and an explicit release file list:

```sh
python3 scripts/validate_readme.py README.md --repo-root . --variants README.en.md
python3 scripts/validate_readme.py README.md --repo-root . --publish-files SKILL.md references/readme-playbook.md
```

Relative links resolve from each document's directory; root-relative links resolve
from the repository root. URL-encoded paths and angle-bracket paths with spaces
are supported. The scanner skips fenced examples and inline code when resolving
links, but scans the complete text for common credential and local-path patterns.
External URL availability, anchor validity, factual claims, locale correctness and
binary privacy require separate review. It does not execute installation commands.

## 9. Whole-page maintenance and editorial compression

For a general README refresh:

1. Establish the current product contract from source and working entry points.
2. Audit the whole existing page: positioning, examples, defaults, installation, usage, capabilities,
   limitations, attribution and language variants. Identify outdated claims and repeated explanations.
3. Rewrite the existing narrative around current use. Preserve unique operational details and
   required legal notices. If the project maintains a release callout or the user requests one,
   keep its summary brief, link to release notes, and update any requested translations together.
4. Prefer actual output previews over legacy style samples when they better demonstrate the result.
   Keep contextual labels and links to editable sources; do not invent demos to fill a section.
5. Compress upstream history into accurate attribution plus a notice link. Keep a comparison only
   when it helps readers choose the product, and move detailed provenance to maintained references.
6. Verify that a first-time reader can identify the product, result and next action without knowing
   previous releases. Check translations for equivalent claims, not necessarily identical wording.

Example: replace "v1.2 changes and limits" with current capability and limits descriptions; update
old "always ask for a style" wording when the product now chooses autonomously. This example is an
editorial pattern, not a requirement that every project supports autonomous selection.

Acceptance checks (editorial judgment, not keyword bans):

- No update-only section is the sole explanation of a current capability.
- No old default or upstream description contradicts the new overview.
- Attribution remains accurate without dominating the primary reader journey.
- Installation requirements and material limitations survive compression.
- Version numbers remain where functionally needed, including compatibility instructions.
- A targeted installation fix does not trigger an unsolicited whole-page rewrite.
- Release history remains appropriate when explicitly requested or central to the repository.

Do not add brittle tests that reject version headings or enforce one section order. Mechanical
validation checks links and common publishing risks; it cannot determine editorial clarity.

## 10. Position the project among alternatives

For a new README, a whole-page revision, or a full audit, identify the reader's
job and the options they might actually choose. Those can include a direct
competitor, a general-purpose tool, an existing dependency, or a manual workflow.
An internal repository can have a meaningful choice between team workflows.
A repository with one prescribed use may only need to explain its purpose.

1. **Decide whether the choice matters.** If readers have a plausible substitute
   and the project has a relevant difference or trade-off, surface that decision
   near the overview. If the choice is immaterial, keep the page focused on
   purpose, capabilities, and first use. In a full audit, flag a missing reason
   when it would help readers decide.
2. **Check each side at the same level.** Establish what the project actually
   does from its code, configuration, working examples, or documented workflow.
   Start with the closest substitute, including alternatives that already do
   much of the same work. Check its current usage docs, capability guide or
   workflow instructions for the exact claims being compared. If a claim
   depends on an integration, version, or mode, record that scope. Acknowledge
   supported overlaps. Separate documented, observed, and unconfirmed behavior.
   A source that does not mention a feature cannot establish that the
   alternative lacks it.
3. **Write the choice as a practical situation.** State who benefits, when the
   distinction matters, and the outcome or trade-off it changes. One paragraph
   or a few decision-focused bullets can be enough. Link the exact supporting
   sources and reserve a table for choices readers genuinely need to compare.
   Keep the feature overview independent of the comparison. When capabilities
   overlap, describe a demonstrated emphasis or combination of steps and when
   it matters. Reserve claims of unique capability for differences verified on
   both sides. Keep alternative descriptions as specific as the project
   description.
4. **Stay within the evidence.** If a named comparison cannot be checked, use
   the demonstrated fit and state any open comparison questions in the handoff.
   Claims about performance, adoption, cost savings, exclusivity, or superiority
   require evidence for that claim and its scope. Keep the publication language
   equivalent across translations.

For example, a local migration utility can explain why a team with an
offline approval requirement would choose a workflow that exports reviewable
migration plans, if the repository actually provides it. A repo containing a
team's required configuration may simply describe its role and how to apply it.
