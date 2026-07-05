# Buying Your First Apartment in Warsaw: A Practical Step-by-Step Guide

> A modular, publication-ready knowledge base and book that guides a first-time buyer through the entire process of purchasing an apartment in Warsaw, Poland.

**Language note:** The repository structure, file names, internal links, and technical documentation are written in **English**. The actual book content (everything inside the chapters, checklists, templates, worksheets, and resources) is written in **Polish**, because the book is intended for Polish-speaking readers buying property in Warsaw.

---

## Table of Contents

- [Project Description](#project-description)
- [Who This Book Is For](#who-this-book-is-for)
- [Book Goals](#book-goals)
- [Repository Structure](#repository-structure)
- [Book Architecture](#book-architecture)
- [How to Read the Book](#how-to-read-the-book)
- [How to Use With MkDocs](#how-to-use-with-mkdocs)
- [How to Export to PDF / eBook](#how-to-export-to-pdf--ebook)
- [Contribution Guidelines](#contribution-guidelines)
- [Future Expansion Strategy](#future-expansion-strategy)
- [License](#license)

---

## Project Description

This repository contains a complete, practical, step-by-step guide for buying a **first apartment in Warsaw**. It is written for a reader with no prior experience in the real estate market, and it is designed to:

- explain the entire apartment buying process from first thought to keys in hand;
- help the reader avoid expensive and irreversible mistakes;
- provide printable checklists, reusable templates, and decision-making worksheets;
- teach repeatable decision-making frameworks that reduce emotional, impulsive choices;
- increase the buyer's confidence and negotiating power.

The content is deliberately structured as a **modular knowledge base** rather than a single linear text, so it can grow over time into a family of related products (see [Future Expansion Strategy](#future-expansion-strategy)).

## Who This Book Is For

The **primary persona** for this edition is:

- a woman aged 40+;
- buying her **first** apartment, for her own use (not as an investment);
- with **no previous experience** on the real estate market;
- searching in **Warsaw**.

Her main priorities, which shape the whole book, are:

- **good public transport access** — metro, tram, and bus;
- a **balcony**;
- a **storage unit / basement** (Polish: *komórka lokatorska / piwnica*);
- a **parking space**.

Additional buyer personas (family, single, investor, senior) are documented in [future-expansion/buyer-personas.md](future-expansion/buyer-personas.md) so the book can later be re-targeted without rewriting the core.

## Book Goals

The book is written to achieve six concrete outcomes for the reader:

1. **Understand** the full process and vocabulary of buying an apartment.
2. **Avoid** the most common and most expensive mistakes.
3. **Act** using ready-made checklists and templates instead of starting from scratch.
4. **Decide** using objective scoring and decision frameworks.
5. **Negotiate** from a position of knowledge rather than emotion.
6. **Feel confident** at every stage, including the confidence to walk away.

---

## Repository Structure

```text
.
├── README.md                     # This file — project overview and instructions (English)
├── SUMMARY.md                    # Complete table of contents (used by MkDocs/GitBook)
│
├── assets/                       # Media used throughout the book
│   ├── images/                   # Photos, screenshots, illustrations
│   └── diagrams/                 # Flowcharts, process diagrams, decision trees
│
├── chapters/                     # The main book content (26 chapters, Polish)
│   ├── 01-introduction.md
│   ├── 02-getting-started.md
│   ├── 03-finances-and-budget.md
│   ├── 04-mortgage-and-creditworthiness.md
│   ├── 05-location.md
│   ├── 06-finding-properties.md
│   ├── 07-analyzing-listings.md
│   ├── 08-property-viewings.md
│   ├── 09-questions-for-the-seller.md
│   ├── 10-legal-verification.md
│   ├── 11-energy-certificate.md
│   ├── 12-building-assessment.md
│   ├── 13-common-pitfalls.md
│   ├── 14-price-negotiation.md
│   ├── 15-preliminary-agreement.md
│   ├── 16-notary-and-final-purchase.md
│   ├── 17-property-handover.md
│   ├── 18-renovation-and-cost-estimation.md
│   ├── 19-property-scoring-system.md
│   ├── 20-buying-psychology.md
│   ├── 21-when-to-walk-away.md
│   ├── 22-most-common-mistakes.md
│   ├── 23-warsaw-market-specifics.md
│   ├── 24-primary-vs-secondary-market.md
│   ├── 25-spatial-development-plans.md
│   └── 26-conclusion.md
│
├── checklists/                   # Printable checklists (Polish, markdown checkboxes)
│   ├── apartment-viewing-checklist.md
│   ├── legal-documents-checklist.md
│   ├── pre-purchase-checklist.md
│   ├── seller-question-checklist.md
│   └── final-decision-checklist.md
│
├── templates/                    # Reusable fill-in templates (Polish)
│   ├── property-analysis-template.md
│   ├── apartment-comparison-template.md
│   ├── apartment-scoring-template.md
│   ├── viewing-notes-template.md
│   └── seller-interview-template.md
│
├── worksheets/                   # Interactive planning worksheets (Polish)
│   ├── budget-planner.md
│   ├── mortgage-preparation.md
│   ├── renovation-estimator.md
│   └── decision-framework.md
│
├── resources/                    # Reference material (Polish)
│   ├── glossary.md
│   ├── useful-links.md
│   ├── cost-calculators.md
│   └── legal-resources.md
│
└── future-expansion/             # Notes for scaling the product (English + Polish)
    ├── buyer-personas.md
    └── city-adaptation-guide.md
```

### What each folder is for

| Folder | Purpose |
| --- | --- |
| `chapters/` | The linear reading experience. Each file is a complete, self-contained chapter. |
| `checklists/` | Printable, tick-box documents the reader takes to viewings and appointments. |
| `templates/` | Blank, reusable documents to be copied per apartment. |
| `worksheets/` | Guided exercises (budget, mortgage prep, renovation, decisions). |
| `resources/` | Glossary, links, calculators, and legal references. |
| `future-expansion/` | Product-strategy documents for the next editions. |
| `assets/` | All images and diagrams referenced from the content. |

---

## Book Architecture

The book follows the **real chronological journey** of a buyer, grouped into logical stages:

```mermaid
flowchart TD
    A[Stage 1: Mindset & Money<br/>Ch. 1-4] --> B[Stage 2: Search & Location<br/>Ch. 5-7]
    B --> C[Stage 3: Viewing & Verifying<br/>Ch. 8-12]
    C --> D[Stage 4: Decision & Deal<br/>Ch. 13-16]
    D --> E[Stage 5: Handover & After<br/>Ch. 17-18]
    E --> F[Cross-cutting Toolkits<br/>Ch. 19-25]
    F --> G[Conclusion<br/>Ch. 26]
```

- **Stage 1 — Mindset & Money** (Chapters 1–4): motivation, readiness, budgeting, mortgage.
- **Stage 2 — Search & Location** (Chapters 5–7): choosing a location, finding and reading listings.
- **Stage 3 — Viewing & Verifying** (Chapters 8–12): viewings, questions, legal checks, energy certificate, building condition.
- **Stage 4 — Decision & Deal** (Chapters 13–16): pitfalls, negotiation, preliminary agreement, notary.
- **Stage 5 — Handover & After** (Chapters 17–18): handover protocol, renovation planning.
- **Cross-cutting Toolkits** (Chapters 19–25): scoring, psychology, walking away, mistakes, Warsaw specifics, market types, zoning plans.
- **Conclusion** (Chapter 26).

Each chapter uses a **consistent internal structure** so the reader always knows where to find what they need:

1. `## Co musisz wiedzieć` (What You Need To Know)
2. `## Najczęstsze błędy` (Common Mistakes)
3. `## Czerwone flagi` (Red Flags)
4. `## Przykład z życia` (Practical Example)
5. `## Wskazówki eksperta` (Expert Tips)
6. `## Podsumowanie` (Summary)

## How to Read the Book

- **Linear readers**: start at [chapters/01-introduction.md](chapters/01-introduction.md) and follow [SUMMARY.md](SUMMARY.md).
- **Task-driven readers**: jump straight to the relevant checklist, template, or worksheet.
- **Reference readers**: use [resources/glossary.md](resources/glossary.md) and [resources/useful-links.md](resources/useful-links.md).

---

## How to Use With MkDocs

This repository is compatible with [MkDocs](https://www.mkdocs.org/) and the [Material for MkDocs](https://squidfunk.github.io/mkdocs-material/) theme.

1. Install the tooling:

   ```bash
   pip install mkdocs mkdocs-material
   ```

2. Create a `mkdocs.yml` in the repository root (example):

   ```yaml
   site_name: Pierwsze mieszkanie w Warszawie
   theme:
     name: material
     language: pl
     features:
       - navigation.sections
       - navigation.top
       - content.code.copy
   nav:
     - Start: README.md
     - Spis treści: SUMMARY.md
     - Rozdziały:
         - Wprowadzenie: chapters/01-introduction.md
         - Od czego zacząć: chapters/02-getting-started.md
         # ... continue for all chapters
   markdown_extensions:
     - admonition
     - toc:
         permalink: true
     - pymdownx.superfences:
         custom_fences:
           - name: mermaid
             class: mermaid
             format: !!python/name:pymdownx.superfences.fence_code_format
   ```

3. Preview locally:

   ```bash
   mkdocs serve
   ```

4. Build the static site:

   ```bash
   mkdocs build
   ```

> Tip: `SUMMARY.md` also makes this repository compatible with **GitBook** and **Docusaurus** with minimal changes.

## How to Export to PDF / eBook

There are three supported paths.

### Option A — Pandoc (single PDF book)

```bash
# Requires: pandoc + a LaTeX engine (e.g. TeX Live / MiKTeX) with Polish font support
pandoc chapters/*.md \
  -o "pierwsze-mieszkanie-w-warszawie.pdf" \
  --toc \
  --pdf-engine=xelatex \
  -V lang=pl \
  -V mainfont="DejaVu Serif"
```

### Option B — MkDocs + PDF plugin

```bash
pip install mkdocs-with-pdf
# add the plugin under `plugins:` in mkdocs.yml, then:
mkdocs build
```

### Option C — EPUB eBook

```bash
pandoc chapters/*.md \
  -o "pierwsze-mieszkanie-w-warszawie.epub" \
  --toc \
  --metadata title="Pierwsze mieszkanie w Warszawie" \
  --metadata lang=pl
```

> Note on Polish characters: always use a font with full Polish diacritics (ą, ć, ę, ł, ń, ó, ś, ź, ż) and set `lang=pl` so hyphenation is correct.

---

## Contribution Guidelines

Contributions are welcome, whether you are fixing a typo or adding a new city edition.

### Principles

1. **Content in Polish, structure in English.** Keep file names, headings hierarchy tags, and technical docs in English; keep reader-facing prose in natural, professional Polish.
2. **Keep the six-section chapter structure.** Every chapter must contain the six standard sections (see [Book Architecture](#book-architecture)).
3. **Every file must be useful on its own.** No stub files, no "TODO" chapters in the main branch.
4. **No legal, tax, or financial advice as fact.** Always frame regulated topics as general education and advise the reader to consult a licensed professional (notary, mortgage adviser, lawyer, tax adviser).
5. **Cite figures carefully.** Prices, rates, taxes, and programmes change. Mark time-sensitive numbers clearly and avoid hard-coding exact values where a range or "check current rate" is safer.

### Workflow

```bash
# 1. Create a branch
git checkout -b feature/short-description

# 2. Make your changes and keep line length reasonable for diffs

# 3. Commit with a clear message
git commit -m "chapters: expand negotiation examples"

# 4. Open a pull request describing WHAT changed and WHY
```

### Style checklist for a new chapter

- [ ] 1500–3000+ words
- [ ] Clear heading hierarchy
- [ ] Contains all six standard sections
- [ ] At least one real-life scenario
- [ ] At least one actionable recommendation per section
- [ ] Cross-links to relevant checklists/templates/worksheets
- [ ] Beginner-friendly explanations of every technical term (or a glossary link)

---

## Future Expansion Strategy

This edition is **Warsaw + first-time buyer**, but the architecture is intentionally reusable.

```mermaid
flowchart LR
    Core[Universal core content] --> City1[Warsaw edition]
    Core --> City2[Kraków edition]
    Core --> City3[Wrocław edition]
    Core --> City4[Gdańsk edition]
    Core --> P1[First-time buyer]
    Core --> P2[Family]
    Core --> P3[Single]
    Core --> P4[Investor]
    Core --> P5[Senior]
```

Planned evolution paths:

- **Universal guide** — extract city-agnostic content into a shared core; keep Warsaw-specific material in clearly marked chapters (23, 25).
- **City editions** — Kraków, Wrocław, Gdańsk, etc. Each city overrides location, market specifics, and zoning chapters. See [future-expansion/city-adaptation-guide.md](future-expansion/city-adaptation-guide.md).
- **Buyer-profile editions** — swap the persona and re-weight the scoring model. See [future-expansion/buyer-personas.md](future-expansion/buyer-personas.md).
- **Website** — publish with MkDocs or Docusaurus.
- **Printable book / eBook** — export with Pandoc.
- **Training course** — each chapter maps to a lesson; checklists and worksheets become downloadable resources.

---

## License

Content copyright belongs to the author(s). Choose and add a license file (e.g. `LICENSE`) before public distribution. For a commercial ebook, keep "All rights reserved" unless you deliberately choose an open license.
