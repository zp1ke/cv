# Content review — 2026-11-22

Scope: the CV content itself — `data/cv-en.json`, `data/cv-es.json`, their LaTeX/LinkedIn/InfoJobs mirrors, the website pages that render them, and the four hosted privacy policies. Structure and sync are good: both languages carry the same sections, ordering, and dates, and the mirrors match the JSON. The findings below are about accuracy and consistency of the claims, not formatting.

## Findings

### 1. MineSweeper bullet claims Google Play Games leaderboards — the app no longer uses them

- **Severity:** high (factual accuracy)
- **Locations:** `data/cv-en.json:109`, `data/cv-es.json:109`, `latex/resume/en/androidapps.tex:34`, `latex/resume/es/androidapps.tex:34`, `infojobs/es/profile.md:100`, website `/` and `/es/` (rendered from JSON). LinkedIn featured shows only the first bullet, but regenerate anyway.
- **Problem:** Verified this session against `~/Documents/github/minesweeper`: leaderboards are Firebase Auth + Cloud Firestore top-ten lists with optional Google sign-in. No Play Games code submits scores, and the manifest metadata is being removed. The CV, the InfoJobs profile, and the privacy policy now contradict each other — the policy explicitly says "This version does not submit scores to Google Play Games."
- **Proposed wording:**
  - EN: "Built global leaderboards with Cloud Firestore and optional Google sign-in, showing the ten best times per board while keeping the game fully playable without an account"
  - ES: "Construí tablas de clasificación globales con Cloud Firestore e inicio de sesión opcional con Google, mostrando los diez mejores tiempos por tablero y manteniendo el juego completamente jugable sin cuenta"
- **Sync:** JSON first, then both `androidapps.tex`, then `generate-linkedin.py` and `generate-infojobs.py`.

### 2. "11+ years" undercounts experience

- **Severity:** medium
- **Locations:** `data/cv-en.json:12`, `data/cv-es.json:12`, both `summary.tex`, `linkedin/{en,es}/about.md`, `infojobs/es/profile.md:17`.
- **Problem:** First role starts Apr. 2014; as of Nov. 2026 that is 12.5 years. "11+" was last correct in early 2026. It undersells and looks unmaintained.
- **Proposed fix:** "12+ years" / "más de 12 años" everywhere. Consider phrasing that ages gracefully ("since 2014") if you want to stop editing this yearly.

### 3. Three different public contact addresses

- **Severity:** medium (consistency; possibly intentional)
- **Locations:** `data/cv-en.json:7` (`matt@sp1ke.dev`) vs `data/cv-es.json:7` (`michel@sp1ke.dev`); privacy pages: `forma/aquapact/teditox.astro` use `miche.atucha@gmail.com`, `minesweeper.astro` uses `matt@sp1ke.dev`.
- **Problem:** Each language pack is internally consistent, but a recruiter comparing the EN and ES PDFs sees different addresses, and the app policies disagree with both. If `matt@` and `michel@` are aliases of one mailbox this is cosmetic; the Gmail address on three policies is the real drift.
- **Proposed fix:** Pick one public address (you chose `matt@sp1ke.dev` for MineSweeper) and use it in both JSONs and all four policies. Needs your confirmation before changing.

### 4. Untranslated month in the Spanish JSON

- **Severity:** low
- **Locations:** `data/cv-es.json:163`, `latex/resume/es/opensource.tex:58` — "Dec. 2021 - Ago. 2022".
- **Problem:** "Dec." is English; Spanish is "Dic.". Every other ES date is translated.
- **Proposed fix:** "Dic. 2021 - Ago. 2022" in both files.

### 5. TuFacturero metric differs between summary and experience

- **Severity:** low
- **Locations:** summary ("thousands of daily active users") vs experience bullet ("5,000+ active businesses processing millions of ... invoices monthly"), both languages.
- **Problem:** Users and businesses are different units; a reader can't tell which is the real scale, and an interviewer will ask. 
- **Proposed fix:** Use the same unit in both places, e.g. summary: "serving thousands of businesses across Ecuador".

### 6. Forma is absent from the apps section

- **Severity:** info (timing decision)
- **Problem:** Forma (`com.sp1ke.forma`) is in open testing with a release roadmap, a privacy policy already hosted, and substantive engineering (local-first SQLite, export/import, quiet-hours scheduling). It is not in `androidapps`.
- **Proposed fix:** Add it once it is publicly listed on Play, with 2–3 bullets (local-first architecture, profile-scoped export/import, exact-alarm reminders with quiet hours). Adding it now with a Play URL that 404s would hurt.

### 7. Volatile star counts in contribution titles

- **Severity:** info
- **Locations:** `opensource` — "Jodit WYSIWYG Editor (5.8k+ stars)", "PayPal Cordova Plugin (1.1k+ stars)", both languages and mirrors.
- **Problem:** Counts go stale silently; PayPal-Cordova-Plugin is also archived, which a reader may discover before you mention it.
- **Proposed fix:** Re-check the counts, or drop them and keep the contribution itself, which is the durable part.

### 8. University name is not the official one

- **Severity:** info
- **Locations:** `education` — ES "Universidad de Ciencias Informáticas", EN "University of Computer Sciences".
- **Problem:** The institution is "Universidad de las Ciencias Informáticas" (UCI); its usual English rendering is "University of Informatics Sciences". Small, but verifiable by any recruiter.
- **Proposed fix:** ES: add "las". EN: use the official rendering or keep the Spanish name with a translation in parentheses.

## Open questions

- Are `matt@sp1ke.dev` and `michel@sp1ke.dev` the same mailbox, and which should be public? (Blocks finding 3.)
- Logistiks (2019–Present), TuFacturero (2017–Present), and Touwolf (2020–Present) are three concurrent "Present" roles. Legitimate, but consider marking Logistiks/TuFacturero as part-time or contract in the title so it reads as deliberate rather than padded.
- eQon appears in the Salert bullet as a production app but nowhere else. Is it your product (fine as-is) or employment that deserves its own entry?

## Summary

The content is well structured and the language packs are in sync; the defects are claims that drifted from reality. Fix 1 (Play Games → Firestore) and 2 (12+ years) are unambiguous and should go through the full JSON → LaTeX → LinkedIn → InfoJobs pipeline. Fix 4 and 5 are small wording edits in the same pass. Fix 3 needs your decision on the public address; 6–8 are optional polish.

## Resolution (applied 2026-11-22)

- **1, 2, 4, 5** applied through the full pipeline: both JSONs, `summary.tex` and `androidapps.tex` (en/es), `es/opensource.tex` ("Dic. 2021"), regenerated LinkedIn (`about.md`, `LIMITS.md`) and InfoJobs. Website build: 0 errors; `/` and `/es/` render the new wording. PDFs could not be built locally (no `xelatex`); CI builds them on push.
- **3** decided: keep the language split (`matt@sp1ke.dev` EN, `michel@sp1ke.dev` ES); all four privacy policies now use `matt@sp1ke.dev` (en/es sections).
- **6** deferred: add Forma once publicly listed on Play.
- **7** resolved: eQon stays mentioned only in the Salert bullet (author's decision; it is the eQon sales/invoicing app for Ecuadorian companies). Logistiks folded into Touwolf as a single project bullet in both JSONs and both `experience.tex` (link kept); standalone entry removed everywhere; LinkedIn and InfoJobs regenerated; website verified. Note: the LinkedIn generator caps roles at 4 bullets, so the Logistiks bullet (6th under Touwolf) appears in the PDFs, website, and InfoJobs but not the LinkedIn pack — same existing behavior as the 60% and Infisical bullets.
- **8** not applied (optional polish, no decision yet).
