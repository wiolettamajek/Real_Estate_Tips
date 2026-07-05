# Buyer Personas

> **Audience:** maintainers / authors extending this book into buyer-profile editions.
> **Language note:** This is a product-strategy document, so the guidance is in English. The re-weighted scoring tables are the part that becomes *book content*, so their criteria labels stay in Polish to match [Chapter 19](../chapters/19-property-scoring-system.md) and [`apartment-scoring-template.md`](../templates/apartment-scoring-template.md).

The core book targets one primary persona (see below). The entire methodology — verification, viewings, scoring, negotiation — stays identical across personas. **Only two things change per persona:** the *hard gates* (must-haves) and the *criterion weights* in the scoring model.

---

## The 10 scoring criteria (fixed)

Every persona uses the same 10 criteria and the same 0–5 scale. Weights must always sum to **100**; the max weighted score is always **500**.

| # | Criterion (Polish label — keep as-is) | English gloss |
| --- | --- | --- |
| 1 | Lokalizacja | Location |
| 2 | Komunikacja / transport | Public transport |
| 3 | Jakość budynku | Building quality |
| 4 | Układ mieszkania | Layout |
| 5 | Balkon | Balcony |
| 6 | Komórka / piwnica | Storage unit |
| 7 | Parking | Parking |
| 8 | Stan prawny | Legal status |
| 9 | Koszty | Costs |
| 10 | Efektywność energetyczna | Energy efficiency |

---

## Persona 0 — First-time buyer, woman 40+, Warsaw (PRIMARY — current book)

- **Profile:** first purchase, no prior experience, buying for herself.
- **Top priorities:** reliable public transport, balcony, storage unit, parking.
- **Hard gates:** komunikacja ≥ 3, balkon ≥ 1, komórka ≥ 1, parking ≥ 3, stan prawny ≥ 3.

| Criterion | Weight |
| --- | :---: |
| Lokalizacja | 15 |
| Komunikacja | 18 |
| Jakość budynku | 10 |
| Układ | 10 |
| Balkon | 8 |
| Komórka | 7 |
| Parking | 8 |
| Stan prawny | 12 |
| Koszty | 8 |
| Energia | 4 |
| **Sum** | **100** |

> This is the reference weighting used throughout the book. All personas below are *deltas* from it.

---

## Persona 1 — Family with children

- **Profile:** couple/family, needs space and child-friendly surroundings.
- **What shifts:** layout, building quality, location (schools, playgrounds, safety) and storage matter more; balcony still valued; parking important.
- **Suggested hard gates:** komunikacja ≥ 2, układ ≥ 3, stan prawny ≥ 3, parking ≥ 3.

| Criterion | Weight |
| --- | :---: |
| Lokalizacja | 16 |
| Komunikacja | 12 |
| Jakość budynku | 12 |
| Układ | 16 |
| Balkon | 7 |
| Komórka | 8 |
| Parking | 9 |
| Stan prawny | 12 |
| Koszty | 5 |
| Energia | 3 |
| **Sum** | **100** |

## Persona 2 — Single professional

- **Profile:** buying solo, values commute, lifestyle and low running costs; smaller unit acceptable.
- **What shifts:** transport and location dominate; layout/storage/parking less critical; costs and energy matter more.
- **Suggested hard gates:** komunikacja ≥ 3, stan prawny ≥ 3.

| Criterion | Weight |
| --- | :---: |
| Lokalizacja | 18 |
| Komunikacja | 20 |
| Jakość budynku | 10 |
| Układ | 8 |
| Balkon | 6 |
| Komórka | 4 |
| Parking | 5 |
| Stan prawny | 12 |
| Koszty | 10 |
| Energia | 7 |
| **Sum** | **100** |

## Persona 3 — Investor (buy-to-let)

- **Profile:** buying to rent out; prioritizes yield, liquidity and low friction over personal taste.
- **What shifts:** cost, transport, location and legal cleanliness dominate; balcony/storage/parking valued only insofar as they raise rent/appeal.
- **Suggested hard gates:** stan prawny ≥ 4, komunikacja ≥ 3, koszty ≥ 3.
- **Note:** add rental-specific analysis (expected rent, void risk, yield) on top of the base scoring.

| Criterion | Weight |
| --- | :---: |
| Lokalizacja | 18 |
| Komunikacja | 16 |
| Jakość budynku | 8 |
| Układ | 8 |
| Balkon | 4 |
| Komórka | 3 |
| Parking | 6 |
| Stan prawny | 15 |
| Koszty | 16 |
| Energia | 6 |
| **Sum** | **100** |

## Persona 4 — Senior

- **Profile:** downsizing / accessibility-focused buyer.
- **What shifts:** accessibility (ground floor or lift), proximity of services and healthcare, low maintenance and low costs, quiet surroundings dominate; parking often less critical.
- **Suggested hard gates:** komunikacja ≥ 2, jakość budynku ≥ 3 (winda/accessibility), stan prawny ≥ 3.
- **Note:** treat "lift / step-free access" explicitly under *Jakość budynku* and *Układ*.

| Criterion | Weight |
| --- | :---: |
| Lokalizacja | 17 |
| Komunikacja | 14 |
| Jakość budynku | 14 |
| Układ | 12 |
| Balkon | 7 |
| Komórka | 6 |
| Parking | 3 |
| Stan prawny | 12 |
| Koszty | 9 |
| Energia | 6 |
| **Sum** | **100** |

---

## How to create a new buyer-profile edition

1. **Copy** the primary weighting table as the baseline.
2. **Redefine hard gates** to reflect the persona's non-negotiables.
3. **Re-weight** the 10 criteria (keep the sum at 100).
4. **Adjust persona-specific prose** in the intro and the location chapter; the rest of the book stays the same.
5. **Update** [`apartment-scoring-template.md`](../templates/apartment-scoring-template.md) with the new weights, or ship a persona-specific copy.
6. **Validate** each weight table sums to 100 and every criterion label matches Chapter 19 exactly.

> Design principle: the methodology is universal; the persona only tunes *gates* and *weights*. Never fork the whole book to change a buyer profile.
