# Digital Division

The profile takes its cues from Tokyo streetwear lookbooks and industrial signage. The hero pairs an oversized off-white wordmark with a pink sun and an angular RS monogram. Halftone, grid lines, and barcode markings carry through to the project labels and footer. The Japanese lettering in the artwork uses vector outlines from Noto Sans CJK JP.

## Visual system

![RS monogram](../assets/branding/rs-monogram.svg)

| Role | Color |
| --- | --- |
| Main surface | Jet Black `#0A0A0A` |
| Panels and grid | Graphite `#202024` |
| Monogram and primary accent | Tokyo Pink `#E84A83` |
| Secondary labels and lines | Dusty Rose `#C27B94` |
| Main lettering | Off White `#F2F0ED` |

The palette is intentionally dark with pink accents and off-white display lettering. Monospace labels provide a smaller secondary type scale. The SVGs use system fonts or outlines, and have no network dependencies. The hero stays static. The contribution snake is the only animated element.

Sections follow the sequence of an editorial portfolio, from introduction and stack to projects, activity, and contact. The project images are linked title strips. The stack, descriptions, and authorship follow in native Markdown so the content reflows and stays readable at phone widths. The branded artwork uses an opaque surface with consistent contrast in either theme. GitHub's supported `picture` markup selects the activity variant, with the light image as the default.

## Evidence and maintenance

- The profile and public repository list were checked on December 12, 2026. Java is the primary language GitHub reports for the featured coursework. HOPE ERP's README lists Ricky as a developer. Its manifests and source substantiate the team stack, and the project entry links to authored changes.
- The bundled SVGs in `assets/activity/` start as a dated snapshot of the [public contribution calendar](https://github.com/users/rickysanglay/contributions). The active-day and longest-streak figures count nonzero days and consecutive nonzero days within the displayed date range. The README links to GitHub for current activity.
- The snake workflow runs when its definition lands on `main`, on a daily schedule, or via manual dispatch from the default branch. Its only write scope is repository contents, which it uses to update the two SVGs in place. If GitHub rejects the bot push or generation fails, the existing SVGs remain visible. The workflow requires the default branch rules to permit those asset commits. Dispatch it again if a concurrent change causes a non-fast-forward push.
- Edit the small SVGs directly to adjust the artwork. When renaming assets, update the relative paths in README and the workflow. Keep project descriptions and evidence links in Markdown for accessibility and easy review.
