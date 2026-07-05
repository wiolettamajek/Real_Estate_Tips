# City Adaptation Guide

> **Audience:** maintainers / authors extending this book into city-specific editions (Kraków, Wrocław, Gdańsk, Poznań, etc.).
> **Language note:** This is a product-strategy document, so the guidance is in English. Any text that becomes *book content* (chapter bodies, labels) must be written in Polish, matching the rest of `chapters/`.

The Warsaw edition is the reference. Roughly **80% of the book is city-agnostic** (the process: finances, mortgage, viewings, legal verification, negotiation, scoring, psychology). Only a small, well-isolated set of chapters carries Warsaw-specific content. A new city edition **overrides those chapters only** and reuses everything else unchanged.

---

## What is universal vs. city-specific

```mermaid
flowchart LR
    subgraph Universal["Universal core (reuse as-is)"]
        A[Finances & budget]
        B[Mortgage & creditworthiness]
        C[Finding & analyzing listings]
        D[Viewings & questions]
        E[Legal verification]
        F[Negotiation & agreements]
        G[Scoring methodology]
        H[Psychology & mistakes]
    end
    subgraph CitySpecific["City layer (override per edition)"]
        L[Location & districts]
        M[Public transport network]
        N[Local market specifics]
        O[Zoning / MPZP sources]
        P[Local prices & benchmarks]
    end
    Universal --> Edition[City edition]
    CitySpecific --> Edition
```

## Chapters that must be overridden per city

| Chapter | Why it is city-specific | Adaptation action |
| --- | --- | --- |
| [05 — Location](../chapters/05-location.md) | Districts, neighborhoods, "good commute" all differ | Rewrite district guidance and commute logic for the city |
| [23 — Warsaw market specifics](../chapters/23-warsaw-market-specifics.md) | Supply, price levels, demand patterns are local | Replace with the target city's market profile |
| [25 — Spatial development plans](../chapters/25-spatial-development-plans.md) | MPZP portals and planning specifics are municipal | Point to the city's planning/geoportal sources |

## Chapters that need light, localized edits

| Chapter | Localized element |
| --- | --- |
| [06 — Finding properties](../chapters/06-finding-properties.md) | Locally popular portals/agencies emphasis |
| [24 — Primary vs. secondary market](../chapters/24-primary-vs-secondary-market.md) | Local balance of new vs. resale supply |
| [19 — Scoring](../chapters/19-property-scoring-system.md) | The *Komunikacja* criterion definition (metro vs. tram/bus availability differs by city) |

## Transport reality per city (affects the "Komunikacja" criterion)

The book's persona weights public transport heavily. How you *define* a top "Komunikacja" score depends on what the city actually offers:

- **Warsaw** — metro + tram + bus + rail; metro proximity is a strong signal.
- **Kraków** — extensive tram network + bus; no metro, so anchor scoring on tram/rail access.
- **Wrocław** — strong tram + bus network; anchor on tram access.
- **Gdańsk (Tricity)** — tram + bus + SKM/PKM rail; rail access matters across the agglomeration.
- **Poznań** — tram + bus; anchor on tram access.

> Action: in each city edition, rewrite the "what counts as excellent transport" note in Chapter 19 and in [`decision-framework.md`](../worksheets/decision-framework.md) accordingly. Keep the *weight* logic; change the *definition*.

## What stays identical (do not fork)

- The 10 scoring criteria and the 0–5 scale.
- The three-layer budget model and all worksheets.
- Legal verification flow (KW, PCC/VAT, notary, preliminary agreement) — national, not municipal.
- Checklists, templates, glossary, psychology chapters.

> Legal/tax mechanics are national. Do **not** duplicate or diverge them per city; keep a single source of truth in `chapters/`, `resources/legal-resources.md`, and `resources/glossary.md`.

---

## Recommended repository strategy for city editions

Two viable approaches — pick one and document it in the README:

1. **Overlay folders** (recommended): keep the universal core once, and add `editions/<city>/` folders that override only the city-specific chapters. The build (MkDocs/Docusaurus/Pandoc) composes core + overlay per edition.
2. **Branch/edition per city:** one branch or top-level folder per city that reuses the core via includes/symlinks. Simpler mentally, higher maintenance.

### Checklist to spin up a new city edition

- [ ] Duplicate/override the 3 city-specific chapters (05, 23, 25)
- [ ] Localize the light-edit chapters (06, 19, 24)
- [ ] Update the "excellent transport" definition for the city
- [ ] Point zoning/price sources to municipal portals in [`useful-links.md`](../resources/useful-links.md)
- [ ] Keep legal/tax, worksheets, templates, glossary **unchanged**
- [ ] Re-run link check and scoring-consistency validation
- [ ] Update the edition's `SUMMARY.md` and build config

> Design principle: **process is national, place is local.** A city edition swaps the *place* layer and inherits the entire *process* layer untouched.
