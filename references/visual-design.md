# GitHub README visual design

Read for creation, redesign, or visual polish. Choose a layout for the product,
not a universal template. Preserve existing branding and useful project detail.

## Choose a direction

| Direction | Fits | Above-the-fold composition |
|---|---|---|
| Product showcase | Apps, dashboards, visual tools | Name and value → primary action → real result preview |
| Developer utility | Libraries, CLIs, infrastructure | Name and value → quick start or copyable input/output example |
| Research or report | Papers, datasets, analytical tools | Name and scope → result figure with caption → reproduce or explore → sources |

For an internal or configuration repository, emphasize setup and operational
clarity; do not force a marketing hero. A small CLI can look excellent with a
clear text example and no banner. These compositions are starting points, not
mandatory heading orders.

## Compose a coherent page

For a redesign with reference projects, read their rendered README and source.
Identify the concrete layout decision that helps the intended reader. Adapt
that decision to the project and link to its verified source. For a narrow
layout, use a single column for the core reading path and keep long demos or
secondary details near their relevant section. Check the rendered hierarchy
and readability at desktop and narrow widths.

- Start with the project name, the result it delivers, and the action readers
  are most likely to take. Use the first useful preview close to that opening
  when it helps readers evaluate the result. Keep a logo compact if it pushes
  the value statement or action down.
- For a long page, use a compact row of links to distinct reader tasks such as
  Install, See the demo, or Read the docs. Keep status badges secondary and
  space for the primary action even when badges or language links wrap. Use
  descriptive action labels and check anchors after renaming or translating headings.
- A centered header can work for a branded project. Use minimal GitHub-supported
  HTML for alignment, image sizing, or theme variants where it improves the view.
  Keep body sections easy to scan with headings, paragraphs, and whitespace.
  GitHub sanitizes HTML. Check the actual rendered behavior instead of relying on
  inline styles or a standalone web preview.
- Use tables when readers need to compare like fields. A pair of related,
  labeled screenshots can work in two columns if both are understandable at
  narrow widths. Stack them when UI text, labels, or the subject become too small.

## Select and produce evidence

| Need | Preferred asset | Check |
|---|---|---|
| Show application output | Real screenshot with sanitized data | Result and meaningful text remain legible at README width |
| Explain an interaction | Short, focused GIF plus static fallback or caption | No distracting endless motion; file size is reasonable |
| Show CLI behavior | Copyable input/output, optionally a terminal capture | Commands match a real run; captured text is readable |
| Explain structure | Small diagram | Labels remain readable in light and dark themes |
| Establish identity | Existing logo or restrained illustration | Decorative image is distinct from product evidence |

Use one primary preview for the main workflow. Add secondary screenshots only
when each shows a distinct result or answers a different question. Label the
state or outcome visible in each image and give it accurate alt text. When
reviewing a GIF, check that the opening frame or adjacent caption makes sense
on its own, the focal content stays readable, and the loop has time to show
the outcome. A static screenshot or a short text example is often enough.

For a documentation tool, capture the rendered deliverable or an excerpt from
the real example. Link the image to the readable source or result, and keep
any copyable commands or requests available as Markdown text. Refresh the image
if its underlying example changes. Use a workflow diagram when the process
itself is what the reader needs to understand.

If the README itself demonstrates the result, use the live page as the example.
Add a separate preview when it shows an outcome readers cannot see there.

Capture an existing runnable product when feasible. Crop irrelevant browser
chrome and private details while retaining enough context to understand the
result. Inspect generated assets after creation. Do not invent performance
charts, customer logos, features, or screenshots of a nonexistent implementation.
If an illustrative mockup is useful, label it visibly as illustrative.

Store assets in the target repository with descriptive filenames and alt text.
Link a screenshot to a verified richer demo when one exists. Avoid screenshots
containing installation instructions that users need to copy.

## Theme and width compatibility

Use an intentional background on screenshots; transparent dark text may disappear
in dark mode. For logos or diagrams that require separate theme variants, use a
`<picture>` with `prefers-color-scheme` sources and an `<img>` fallback, and verify
the referenced assets. Prefer a single theme-safe image when possible.

Inspect a rendered page at desktop and narrow widths (approximately 390 px).
Check whether readers can spot the primary action after links wrap. Check
clipping, image and caption legibility, wide command blocks, and screenshot pairs.
Check light and dark backgrounds when the renderer supports them. Fix issues
within the requested scope.

Prefer a GitHub rendering surface when available. A local Markdown preview is
useful but may differ from GitHub; disclose that distinction. If no renderer is
available, inspect Markdown and each asset and report visual review as incomplete.

## Acceptance criteria

A visitor can identify the product, see useful evidence, and find the next step
without scrolling through decoration. Assets are readable, links are real,
headings are coherent, and setup is copyable. State the checks performed; avoid
unsupported claims that the README is beautiful, accessible, or conversion-proven.
