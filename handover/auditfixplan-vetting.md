> **Note added 6 Dec 2026:** this vetting was produced 1 Dec 2026 against a pre-27-Nov FACTS.md. The solar, CQI-9 and ARAI positions in it are SUPERSEDED by the owner's 27 Nov 2026 answers (FACTS.md, "Owner answers 27 Nov 2026"): CQI-9 held (no dates), ARAI claimable (no part names), solar = 150 kW Pune rooftop AND 5 MW owned solar-park plant. Nothing else in this file is changed.

# Vetting of AuditFixPlan_27NOV2026_2242.md

Performed 1 Dec 2026 by a Haiku reviewer, against FACTS.md and INTERNATIONAL-PLAN.md. Plan file: `AuditFixPlan_27NOV2026_2242.md` (302 lines, branch ccr-6409486e-3vy613), status AWAITING OWNER GO. Persisted here so no future session re-derives the verdict and no one approves the plan blind.

## Headline verdict

**Not safe to approve as written, but not dangerous.** It reintroduces ZERO rejected claims. Every banned term was grep-checked: weight ranges, machine counts, tolerances, CQI-9, ARAI, PED, AD 2000, EN/UIC/AAR, 100% UT, axle loads, 30+ yr life, 5 MW solar, CIN/MCA, 1988, Pune 2013, BMW/KTM/Corvette, stainless, aerospace, warm/cold/open-die, "35 years", ZLD, China comparisons, freight/MOQ figures. None appear. The problem is staleness, not danger.

## Provenance

Written by a Claude planning session from the 27 Nov Ahrefs export and AI prompt-scan CSV plus pending.md and website.md. It has NO reference to INTERNATIONAL-PLAN.md or the 26 Nov consultant audit, and treats P4b, P7, P8, P11 and P14 as still open.

## Bucket counts

| Bucket | Meaning | Count |
|---|---|---|
| A | Reintroduces a rejected claim | 0 |
| B | Conflicts with work already done | 7 |
| C | Duplicates INTERNATIONAL-PLAN | 7 |
| D | New and safe | ~25 |
| E | Owner decision | 6 |

## B items: STRIKE THESE BEFORE ANY GO

| # | Plan's line | Current true status | Evidence |
|---|---|---|---|
| B1 | "Close P14 (rename tags not rendering)" | P14 CLOSED 26 Nov via Velo SEO override | `src/public/seo-override.js` |
| B2 | "visible dates/byline (P8)" | P8 DONE and verified live 23 Nov | website.md 23 Nov |
| B3 | "H1 Text elements on /product" | P7 decision: keep /product as a gallery page, no Text element needed | P7 decision |
| B4 | "H1 Text on /transmission-and-driveline and /electric-mobility" | Both deliberately noindexed under P7; no content to write | P7 decision |
| B5 | Phase 1.1 "index or hide the 2 noindex pages" | Indexing them undoes the P7 decision | P7 decision |
| B6 | Row 15 / Phase 3.1 "rewrite titles to <=60 chars, P12 included" | P12 closed 26 Nov. **MOST DAMAGING ITEM:** a 60-char cut DROPS "Chh. Sambhajinagar (Aurangabad)" and breaks the FACTS.md city-name rule (owner, 26 Nov) | FACTS.md city-name rule |
| B7 | "legacy FAQ edits P4b + P11" and the claimed "31 Dec legacy FAQ API shutdown" | Both resolved 26 Nov. The legacy-widget diagnosis was proven WRONG (it was unfixed FAQ v2 data). The 31 Dec shutdown date has no source in our records | website.md 26 Nov FAQ v2 re-audit |

## C items: duplicates, cross-reference rather than re-do

| Plan item | Already covered by |
|---|---|
| Orphan pages (row 7 / Phase 1.4) | A7 |
| Related-capabilities block (row 9) | A7 and the live IL/IL2 link blocks |
| http:// footer link (row 12) | A5 (ALREADY FIXED LIVE 27 Nov) |
| JSON-LD template (row 31 / Phase 3.3) | A10 |
| Social icons | pending P9 / A18 |
| GBP and directory profiles | A12, A13 and P13, plus `content-drafts/directory-entity-cleanup-DRAFT.md` |
| /request-a-quote (D3) | A11 |

## E items: owner decisions

D1 site speed; D2 RFQ response time; D3 RFQ page location; D4 orphan-page decisions; D5 Ahrefs as a data source; D6 paid listings over $50.

**D2 warning: the plan defaults to a 24-hour RFQ response promise. FACTS.md says 48 hours for a single drawing or part, owner-confirmed 22 Nov. Halving a commercial commitment is a business decision, not an SEO tweak. Do not publish 24 h without Yash's explicit word.**

## Caveats on otherwise-good D items

"die design in-house" (P3), "ACMA membership listing" (P10) and "India cost advantage" (P9) are not explicit in FACTS.md. Keep them general or get owner confirmation first.

## Recommendation

Approve only a revision with the 7 B items removed, the 7 C items cross-referenced to their INTERNATIONAL-PLAN rows, and D2 defaulted to 48 hours. The ~25 D items (measurement and guardrails) are worth keeping.
