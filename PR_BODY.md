# Editorial consistency pass and preliminary-pages refresh — BIRD 2026–2035 report

**Branch:** `editorial-consistency-prelims-refresh` · **Base:** `main` · **Commits:** `241c0d2` (editorial pass, 15 files, +325/−329) + `b36b07a` (Vercel CI setup, 4 files) — 19 files changed in total.

This pass brings the entire BIRD 2026–2035 report suite to publication-ready consistency: one data authority (`docs/DATA_REGISTER.md`), one voice, one design system, one date standard, British English throughout, and preliminary pages rebuilt from the official preliminaries PDF. The compiled `public/report/integrated-report.html` was regenerated with `scripts/report/compile.py` (`--check` passes); source parts were edited, never the compiled file.

## Preliminary pages (`public/report/integrated.html`) — rebuilt from the preliminaries PDF

- **License and Disclaimer**: CC BY-NC-SA 4.0 licence, author attribution (Alvin M. Silva, MDM), publisher block (Bureau of Investments, MTIT, BARMM, October 2026 edition), verbatim licence/copyright/disclaimer paragraphs, BOI contact details, and an APA suggested citation.
- **Acknowledgements**: rewritten to the PDF text — five structured workshops early 2026, validation survey 3–20 August 2026 (76 responses, consent under the Data Privacy Act of 2012), Alvin M. Silva (lead) and Engr. Addie T. Unsi (facilitator), non-endorsement note retained.
- **Messages**: all four replaced with the PDF texts and correct signatories — Chief Minister Abdulraof "Sammy Gambar" Macacua (draft-status note removed), **ATTY. FAISAL L. PADATE** (replacing "Farsernina A. Mohammad"), Minister of Trade, Investments and Tourism; DG Rosslaini Alonto-Sinarimbo; Bureau Director Shameera Abobakar (correct title).
- Fixed typo "Annual Anvestment Plan" → "Annual Investment Plan" and a malformed `<div class="toc-grid>` (unclosed quote).

## Data consistency (per `docs/DATA_REGISTER.md`)

- **Poverty**: Chapter 1 now qualifies the pairing — "fell from 55.9 percent in the first semester of 2018 to 34.8 percent in the first semester of 2023 (PSA, 2023)" — the register forbids pairing the first-semester 2023 figure with an unqualified full-year 2018 figure.
- **Investment approvals**: "Q1 2026" framing removed; caption now reads "₱5.1 billion was approved in January–April 2026".
- **Governance**: Chapters 2 and 7 updated to the actual election outcome — no party won a majority; Abdulraof "Sammy Gambar" Macacua elected Chief Minister on 30 October 2026 (Reuters, 2026), with the coalition-cohesion caveat.
- **Chapter 6, Figure 6-5**: duplicated Supabase-hosted `30-Phases.png` swapped to the local `../assets/Implementation_Roadmap.webp` with corrected alt text.

## Figures — 15 slide graphics added as APA-captioned figures

`public/assets/slides/` does not exist; the figure library is the 57 slide graphics directly in `public/assets/`. Inserted with the house figure markup (`<figcaption data-label="Figure X-Y">`, APA "Figure X-Y. Title. Source:" style) and **position-based renumbering** so every chapter runs sequentially:

| Chapter | Added figures |
|---|---|
| Ch 1 | BIRD-Vision, BIRD_Guiding_Principles, Investment_Rosdmapping (→ Figures 1-2, 1-5, 1-7 of 9) |
| Ch 2 | BEIE_OS, Feedback_Dynamics, 2035_Figures with dual-basis note (→ 2-5, 2-20, 2-23 of 23) |
| Ch 3 | SO_Formulation, IEDS_score, Territorial_Specialization, Territorial_Orchestration, Synchronized_Investment_Engine_Strategic (→ 3-4, 3-7, 3-9, 3-10, 3-12 of 12) |
| Ch 5 | BSC_Causal_Chain, Facilitation (→ 5-6, 5-8; existing captions shifted to 5-7, 5-9, 5-10) |
| Ch 6 | 3-Phase_Capital_Sequencing (→ 6-4, "Reproduced from Figure 1-1 for ease of reference") |
| Ch 7 | Core_Policy_Recommendations (→ Figure 7-3); dot-style "Figure 7.1/7.2" unified to dash convention |

**Deliberately excluded** (baked-in superseded data): `5 historic peace dividends.png`, `Total_Capital_Deployment-3 Phases.webp`, `Phase3.webp`, `Strategic_Options_Ranking.webp`.

## Language, style, dates

- `lang="en-GB"` on all report pages; British spellings applied to visible text only (script/style/tags protected): -ise/-isation family, programme, centre, mobilisation, synchronisation, optimisation, colour-coded, labour-intensive, etc. Official titles preserved verbatim (Organization of Islamic Banks, CREATE MORE, learning organization, CARD, MOLE, Annual Investment Program, SPDA).
- Date standardised to **October 2026** (covers, Word-export footers, dashboard edition line); footer branding aligned to "Bureau of Investments, Ministry of Trade, Investments and Tourism (MTIT), BARMM".

## Housekeeping

- **Duplicate removed**: `public/report/integrated-report-updated.html` (redirect stub). References cleaned in `scripts/site-chrome/apply.py` and `public/sitemap.xml`. `integrated.html` and `executive-summary.html` verified as complementary, not duplicates — both retained.
- **strategic-dashboard.html**: H1 aligned to "Executive Strategic Dashboard" (matching `<title>`), edition/data-source line added.
- **Indexes.html**: next-document link now points to `integrated.html` (Prelims); British fixes incl. "Programmes, Activities and Projects".
- Chapter 4's four raw `====================` divider lines wrapped in HTML comments.
- All 15 new figures render-verified headless; final variant grep clean (no "Q1 2026", no "2033–2035", no ₱385/₱440, no $40M, no invalid poverty pairing).

## Vercel CI setup (`b36b07a`) — per `npx skills use vercel/ci@setup`

- **Minimal Turborepo addition** (setup-owned same-PR mode): `turbo` devDependency `^2.11.14` (meets the ≥2.11.7 Vercel CI minimum), root `turbo.json`, `.turbo/` in `.gitignore`. Lockfile updated via `npm install --package-lock-only` — not hand-edited.
- **Tasks opted in** with the `"ci"` tag: `build` (outputs `dist/**`), `lint`, `typecheck`.
- **Validation**: `npx turbo run lint build` passes; `typecheck` fails only on a pre-existing `TS2367` in `src/components/strategic/MELDashboard.tsx:1767,1770` — that file is byte-identical to `main`, so the failure pre-dates this PR. Task kept and flagged per the setup skill's rules.
- **Enablement pending**: `vercel ci enable` requires Vercel authentication for the linked project; until it runs, GitHub CI remains the gating check and the Vercel CI run will start once enabled and this branch is pushed.

## Pre-existing issues intentionally left untouched

Verified identical on `origin/main` and out of scope for an editorial pass: a stray `/table` token in Chapter 4, an unclosed div/p in Chapter 5, and a harmless JS-string artefact (`'<style>' + css + '</style>'`) in the Chapter 1 Word-export script.
