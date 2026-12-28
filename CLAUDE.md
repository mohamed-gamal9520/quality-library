# Quality Library

Read this file first in every session.

## Goal

A free website that helps civil engineers and anyone interested learn quality control and find references: lessons, checklists, test tables, document guides, quizzes and a glossary.

Owner: Mohamed Gamal, civil QC engineer.

## How it is built

- MkDocs with the Material theme. Content is Markdown in `docs/`. Menu is in `mkdocs.yml` (`nav:`).
- Lessons are in English with an Arabic summary at the end (`<div class="ar" markdown="1">`).
- Preview on the PC: `python -m mkdocs serve`, then open http://127.0.0.1:8000
- Hosting plan: GitHub Pages (free). `.github/workflows/publish.yml` publishes on every push to `main`. Not online yet.

## Content rules

- Every page shows its status at the top: `Pilot · under review` until Mohamed reviews it, then `Reviewed`.
- Project specification and approved ITP always come first. Never state a project-dependent value (layer thickness, compaction %, test frequency, tolerances) as a fixed rule.
- Standards are copyrighted: name and explain them, never copy their text.
- No company documents without written permission.
- Use dummy numbers in examples and say they are examples.

## Status

| Date | Change |
|---|---|
| 2026-12-28 | Pilot built: earthworks and pipeline trench (5 lessons), checklists, test table, RFI guide, quiz, glossary. Waiting for Mohamed's review. |
| 2026-12-28 | Concrete added: 6 lessons, checklists, test table, quiz, glossary terms. Waiting for Mohamed's review. |
| 2026-12-28 | Published structure only (titles, no lesson content) to github.com/mohamed-gamal9520/quality-library, at Mohamed's request. Full content kept offline in `D:\Quality Library - full content backup`. |

## Next topics

Asphalt, reinforcement, NCRs, method statements.
