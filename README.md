# 1CISPFICCO

Website for 1CISP · FICCO, hosted free on GitHub Pages.

- `index.html` — home page (Tools, Contact)
- `remittance-checker.html` — Monthly Remittance Checker (reads the branch's Excel reports in the browser; files are never uploaded)
- `logo.png` — 1CISP logo

## Revision history

Live site: https://jakelowieseguerra-arch.github.io/1CISPFICCO/

Newest first. Dates are Manila time. **Open this version** shows the page exactly as it was after that revision (via the free raw.githack viewer — click **Open the page** on its "One more step" screen); **See the changes** shows what was edited on GitHub.

### 2026-12-17 — Remittance Checker tables restyled (revision 26)
[Open this version](https://raw.githack.com/jakelowieseguerra-arch/1CISPFICCO/f98e661df650dc33f270bd5d0399304fcde7f79e/remittance-checker.html) · [See the changes](https://github.com/jakelowieseguerra-arch/1CISPFICCO/commit/f98e661df650dc33f270bd5d0399304fcde7f79e)

- Plan breakdown and LPPI computation tables now match the site: rounded cards, the site's font, 1CISP stripe in place of the yellow band, deep-blue totals row, row highlight on hover, greyed-out empty plans.
- LPPI rows use soft tints (Single green, Joint blue, totals bold green, FICA red); Overall total has a blue rule above it.
- Both tables now follow dark mode. Numbers, columns and Copy Values are unchanged.

### 2026-12-17 — Remittance Checker redesign (revision 25)
[Open this version](https://raw.githack.com/jakelowieseguerra-arch/1CISPFICCO/c5b7a8222efd9ec96a5f88a1a0140ec54ff2e013/remittance-checker.html) · [See the changes](https://github.com/jakelowieseguerra-arch/1CISPFICCO/commit/c5b7a8222efd9ec96a5f88a1a0140ec54ff2e013)

- New look matching the home page: shrinking sticky header, blue banner with an "All tools" back button, and the upload area in one card.
- Motion: banner fades in, the drop box lifts when a file is dragged over it, results and total boxes fade in one after another, buttons and cards lift on hover. Turned off for devices set to reduce motion.
- How the checker works is unchanged.

### 2026-12-17 — Home page redesign (revision 24)
[Open this version](https://raw.githack.com/jakelowieseguerra-arch/1CISPFICCO/7589bf11d366afa16d7646f41b6644b844bdd54f/index.html) · [See the changes](https://github.com/jakelowieseguerra-arch/1CISPFICCO/commit/7589bf11d366afa16d7646f41b6644b844bdd54f)

- New full-width blue banner with the headline "Work faster. Serve better." and buttons to open the checker or jump to Contact.
- Removed the placeholder Services section; About moved into the footer. Menu now shows Tools and Contact.
- Motion: banner entrance, sections slide in on scroll, header shrinks on scroll, active menu link underlined, cards and buttons lift on hover.
- More spacing between sections and inside cards; contact details laid out with icons and a tap-to-call phone number.

### 2026-12-16 — Remittance Checker, revision 23
[Open this version](https://raw.githack.com/jakelowieseguerra-arch/1CISPFICCO/f58e268e5b22ccbec11cead83d35625bf74405e1/remittance-checker.html) · [See the changes](https://github.com/jakelowieseguerra-arch/1CISPFICCO/commits/main)

- More workbooks are recognised: a Life report may name its summary sheet "BREAKDOWN (2)", "BREAKDOWN NOV" and the like, or have a SUMMARY BREAKDOWN sheet or at least two plan sheets.
- An LPPI & SII report whose summary sheet is named "Breakdown" (Balingoan) is now read as an LPPI & SII report, not a Life report. Its plain "SII" and "SII / Preferred" headers are read as SII regular and SII Preferred.
- A file that is still not recognised now shows its sheet names and what the checker looks for.

### 2026-12-15 — Remittance Checker, revision 22
[Open this version](https://raw.githack.com/jakelowieseguerra-arch/1CISPFICCO/dc6d7c2205de2bcf1ac485a020c37f99ec95038e/remittance-checker.html) · [See the changes](https://github.com/jakelowieseguerra-arch/1CISPFICCO/commit/dc6d7c2205de2bcf1ac485a020c37f99ec95038e)

- Gender standardization works again on sheets that keep the whole name in the Last Name column ("LAST, First Middle") and leave First Name empty (Surigao LPPI & SII). Revision 21's "needs both a last and a first name" rule now applies only when the sheet really fills in both columns. The first name is taken from after the comma for guessing.
- All 41 "Others" genders in the Surigao LPPI & SII report are now corrected (22 Female, 19 Male) and SII, SII Preferred and SII LAB are recomputed.
- A name must contain letters to count; empty template rows showing only ", " are no longer counted as members (Gingoog LPP GC).

### 2026-12-15 — Remittance Checker, revision 21
[Open this version](https://raw.githack.com/jakelowieseguerra-arch/1CISPFICCO/65df203a8ccf628aa2ecaed1c98aa42fffeda0dc/remittance-checker.html) · [See the changes](https://github.com/jakelowieseguerra-arch/1CISPFICCO/compare/a66a5c0d05a726b73f4caacdd50274582c3e16f8~1...65df203a8ccf628aa2ecaed1c98aa42fffeda0dc)

- A row counts as a member only when it has both a Last Name and a First Name (when the sheet has both columns), in the missing-gender check and in gender standardization. Total and note lines such as Surigao's "PLAN 460" and "TRINITY" lines are no longer counted, and MAF II no longer double-counts its subtotal rows (Surigao MAF II now ₱102,999.60, from both the Surigao and Siargao blocks).
- The LPPI & SII Summary is read from its first product header block only. Surigao's Summary repeats "LPP" in its GL columns to the right, which had made LPP and LPP GC read as ₱0.00.

### 2026-12-15 — Remittance Checker, revision 20
[Open this version](https://raw.githack.com/jakelowieseguerra-arch/1CISPFICCO/eefcc4579cd3080199128fe45475ce05711f1810/remittance-checker.html) · [See the changes](https://github.com/jakelowieseguerra-arch/1CISPFICCO/commit/eefcc4579cd3080199128fe45475ce05711f1810)

- Each plan with its own member sheet is computed on its own. When the summary sheet combines plans into one column (e.g. Surigao's single "MSCF" column), the combined figure is not used: the plan's Adjustment is computed against its own net on BREAKDOWN instead. Surigao MSCF 150: ₱12,075.00 − ₱17,745.00 = −₱5,670.00.

### 2026-12-15 — Remittance Checker, revision 19
[Open this version](https://raw.githack.com/jakelowieseguerra-arch/1CISPFICCO/71ae5c12bda44df1d6f35364a2cc4aca74046084/remittance-checker.html) · [See the changes](https://github.com/jakelowieseguerra-arch/1CISPFICCO/commit/71ae5c12bda44df1d6f35364a2cc4aca74046084)

- The automatic gender step no longer treats a row as a member when its Gender cell holds a name or a sentence. In Surigao's PLAN 150, row 1890 is a note line ("SHOULD BE", a typed ₱48,335.75, and a signatory's name in the Gender column); it was guessed as Female and added ₱48,335.75 to MSCF 150.

### 2026-12-14 — Remittance Checker, revision 18
[Open this version](https://raw.githack.com/jakelowieseguerra-arch/1CISPFICCO/3526b2487bd09e83bf20496a768287abc5fe316c/remittance-checker.html) · [See the changes](https://github.com/jakelowieseguerra-arch/1CISPFICCO/commit/3526b2487bd09e83bf20496a768287abc5fe316c)

- **Gender standardization is part of Check remittance.** One click reads the workbooks, sets every member's gender to Male or Female (M/F written in full; blank or other values guessed from the first name) and computes all results from the corrected genders. Nothing is downloaded and there is no pop-up; the loaded file itself is not changed.
- The Gender standardization panel now reports what was standardized and keeps the review list of guessed names. **Download corrected file** is optional, for when a corrected copy of the workbook is needed.
- A "To review" item says how many genders were filled in from first names.

### 2026-12-14 — Remittance Checker, revision 17
[Open this version](https://raw.githack.com/jakelowieseguerra-arch/1CISPFICCO/83e84b4d50536b0e5142aa113ff34b706e7c9a7c/remittance-checker.html) · [See the changes](https://github.com/jakelowieseguerra-arch/1CISPFICCO/commit/83e84b4d50536b0e5142aa113ff34b706e7c9a7c)

- **LPPI GC sheets named "LPPI GC"** are counted under LPPI GC. Before, the extra "I" made them match LPPI, so LPPI GC was blank and LPPI too high. "LPPI PCL" spellings are recognised the same way.
- **Hidden sheets:** only hidden **member** sheets are skipped. Hidden summary sheets — BREAKDOWN, SUMMARY BREAKDOWN, Summary, REMITTANCE SUMMARY, DEPOSIT SLIP, Plan Summary — are still read, and the file list says which hidden sheets were skipped and which were still read.
- The breakdown sheet is the one that actually has the PLAN table (BREAKDOWN, BREAKDOWN1…, or REMITTANCE SUMMARY), visible ones first. Kalilangan's visible BREAKDOWN1 is almost empty, so its hidden BREAKDOWN is used.

### 2026-12-14 — Remittance Checker, revision 16
[Open this version](https://raw.githack.com/jakelowieseguerra-arch/1CISPFICCO/4ae9ad575912d533534a791fe1e7db84c27f4e21/remittance-checker.html) · [See the changes](https://github.com/jakelowieseguerra-arch/1CISPFICCO/commit/4ae9ad575912d533534a791fe1e7db84c27f4e21)

- **Hidden sheets are skipped.** Sheets hidden in Excel (including "very hidden") are not read, counted, compared or gender-corrected — only visible sheets are computed. The file list shows how many hidden sheets were skipped and their names. Unhide a sheet in Excel if it should be included.

### 2026-12-14 — Remittance Checker, revision 15
[Open this version](https://raw.githack.com/jakelowieseguerra-arch/1CISPFICCO/ee1a4b7304fb81df8c4bddb34f94d4f129aff4f9/remittance-checker.html) · [See the changes](https://github.com/jakelowieseguerra-arch/1CISPFICCO/commit/ee1a4b7304fb81df8c4bddb34f94d4f129aff4f9)

- **Combined workbooks** (Quezon Bukidnon format) are supported: one file with a **REMITTANCE SUMMARY** sheet (read as BREAKDOWN), a **SUMMARY** sheet (read as SUMMARY BREAKDOWN) and the Life, LPP and SII member sheets together. It is labelled "Life + LPPI & SII report" and needs no separate LPPI & SII file. This fixes "Could not find the TOTAL PREMIUM row or product headers on Summary."
- Plan names are matched by pattern, so more spellings are recognised: FUNERAL 800/250, MSCF PLAN 800, MCSF 460, LPP (NEW)/(RENEW), LPP - GGCL, SPP REG./SII (reg), SPP PREF./SII(pref), SPP/SII COOP. LAB, SII- INFA.
- The net premium is read from a **CISP** column when a sheet has one (Quezon's Premium Due is the gross). Column labels one row above GENDER are found too.
- When the summary sheet has no LPP GC column, its LPP figure includes LPP GC; the LPPI adjustment now takes LPP GC (from the breakdown) off first.
- Plans whose members only lack a gender are no longer listed as "remitted with no member sheet".

### 2026-12-14 — Remittance Checker, revision 14
[Open this version](https://raw.githack.com/jakelowieseguerra-arch/1CISPFICCO/30b676c989786ef9eb52338c232da4480933a5ae/remittance-checker.html) · [See the changes](https://github.com/jakelowieseguerra-arch/1CISPFICCO/commit/30b676c989786ef9eb52338c232da4480933a5ae)

- Plan sheets named **MSCF 150**, **MSCF 460**, **MSCF 250**, **MSCF 350** and **MSCF 800** are now recognised (as well as the older PLAN 100/150, PLAN 365/460, FORTITUDE, FAITH and PLAN 800 names). Langihan's report uses the MSCF names, so its MSCF 150 and MSCF 460 rows were blank before.

### 2026-12-14 — Remittance Checker, revision 13
[Open this version](https://raw.githack.com/jakelowieseguerra-arch/1CISPFICCO/6ebb7bbe40e9d24a46fc4fce94511857adf72720/remittance-checker.html) · [See the changes](https://github.com/jakelowieseguerra-arch/1CISPFICCO/commit/6ebb7bbe40e9d24a46fc4fce94511857adf72720)

- **Adjustment computation:** for each plan, Adjustment = net on the summary sheet − premium counted from the member rows. Life plans use SUMMARY BREAKDOWN; LPP and SII use the LPPI & SII Summary (LPPI is compared with FICA included). Any difference goes in the plan breakdown's ADJUSTMENTS column and in **Copy Values**; no difference leaves it blank. A "To review" item lists each adjustment.
- **Gender standardization:** a new panel counts every member's Gender cell that isn't exactly Male or Female. M/F become Male/Female; blank or other values are guessed from the first name (same first name elsewhere in the files, then a list of common Filipino names, then the name's ending, then the more common gender). **Standardize genders & download** writes a corrected copy of each workbook — only the Gender cells change; formatting, formulas and other sheets stay as they are, and Excel recalculates on opening. A pop-up then asks whether to run the checker again with the corrected files. Guessed names are listed for review.

### 2026-12-14 — Home page text and footer (revision 12)
[Open this version](https://raw.githack.com/jakelowieseguerra-arch/1CISPFICCO/ea7661437f6177b962a3852e740041f55ef98e99/index.html) · [See the changes](https://github.com/jakelowieseguerra-arch/1CISPFICCO/commit/ea7661437f6177b962a3852e740041f55ef98e99)

- **Welcome:** "This page was created to improve the efficiency of our work and to help the cooperative give excellent service to its members."
- **About:** "This website was developed by JLJS." / "© 2026 JLJS. All rights reserved."
- Footer on the home page and the Remittance Checker now reads "© 2026 JLJS. All rights reserved."

### 2026-12-14 — Remittance Checker, revision 11
[Open this version](https://raw.githack.com/jakelowieseguerra-arch/1CISPFICCO/65212e9fa84aca894c596aed0cab542ea7b601c3/remittance-checker.html) · [See the changes](https://github.com/jakelowieseguerra-arch/1CISPFICCO/commit/65212e9fa84aca894c596aed0cab542ea7b601c3)

- Removed the **Copy for Excel** button.
- Renamed **Copy figures for GSheet** to **Copy Values** (same 8 columns, one line per plan).

### 2026-12-14 — Remittance Checker, revision 10
[Open this version](https://raw.githack.com/jakelowieseguerra-arch/1CISPFICCO/8a2a6625aa8bd3671c35e6a0cb8cc2559df97586/remittance-checker.html) · [See the changes](https://github.com/jakelowieseguerra-arch/1CISPFICCO/commit/8a2a6625aa8bd3671c35e6a0cb8cc2559df97586)

- Added **Copy figures for GSheet** beside the plan breakdown. It copies only the monitoring sheet's 8 columns — no. insured male, sum assured, premium, no. insured female, sum assured, premium, adjustments, new — one line per plan (MSCF 150 to ICARD), no headers, blanks for zero. Paste it into the MSCF 150 row's NO OF INSURED – MALE cell.

### 2026-12-14 — Remittance Checker, revision 9
[Open this version](https://raw.githack.com/jakelowieseguerra-arch/1CISPFICCO/c30e23dd1df117817b2789ee7332618c26580c5b/remittance-checker.html) · [See the changes](https://github.com/jakelowieseguerra-arch/1CISPFICCO/commit/c30e23dd1df117817b2789ee7332618c26580c5b)

- The two upload boxes are merged into one **Remittance workbooks** box. Drop or choose one or both files; each is recognised by its sheets (BREAKDOWN → 1CISP Life Report; Summary + LPP/SII sheets → LPPI & SII Report) and labelled. Files that are neither are listed as "Not recognised".
- The check runs with only one report: Life report only skips the LPPI & SII checks and LPPI rows; LPPI & SII only skips the BREAKDOWN, SUMMARY BREAKDOWN and deposit checks. A note on the results says what was skipped.
- Note lines under a member list (premium copied from another row) are no longer flagged as members with no gender.

### 2026-12-14 — Remittance Checker, revision 8
[Open this version](https://raw.githack.com/jakelowieseguerra-arch/1CISPFICCO/2f05f52d1e3b8877758abc5bcdba5218055a56f7/remittance-checker.html) · [See the changes](https://github.com/jakelowieseguerra-arch/1CISPFICCO/commit/2f05f52d1e3b8877758abc5bcdba5218055a56f7)

- Result buttons are coloured: red for **Needs fixing**, amber for **To review**, green for **passed** checks.

### 2026-12-14 — Remittance Checker, revision 7
[Open this version](https://raw.githack.com/jakelowieseguerra-arch/1CISPFICCO/7347a362e87d0326be6fb11e28f9066a06b7d1c5/remittance-checker.html) · [See the changes](https://github.com/jakelowieseguerra-arch/1CISPFICCO/commit/7347a362e87d0326be6fb11e28f9066a06b7d1c5)

- Results are shown as a row of buttons (Needs fixing / To review / passed). Clicking a button opens its list of items.

### 2026-12-14 — Remittance Checker, revision 6
[Open this version](https://raw.githack.com/jakelowieseguerra-arch/1CISPFICCO/0a3c6fab968dc050e8413a9f5be42b3f47063889/remittance-checker.html) · [See the changes](https://github.com/jakelowieseguerra-arch/1CISPFICCO/commit/0a3c6fab968dc050e8413a9f5be42b3f47063889)

- Needs fixing, To review and passed checks are collapsible, and closed by default.

### 2026-12-14 — Remittance Checker, revision 5
[Open this version](https://raw.githack.com/jakelowieseguerra-arch/1CISPFICCO/ea6fbffd08ed78d610f456d48f7bcd472cc85e5e/remittance-checker.html) · [See the changes](https://github.com/jakelowieseguerra-arch/1CISPFICCO/commit/ea6fbffd08ed78d610f456d48f7bcd472cc85e5e)

- Added a **Clear** button to reset the loaded files and results.
- Results grouped into **Needs fixing**, **To review** and **passed**.
- LPPI in the plan breakdown = Premium Paid − FICA.

### 2026-12-14 — Remittance Checker, revision 4
[Open this version](https://raw.githack.com/jakelowieseguerra-arch/1CISPFICCO/99f67d2bb44b16b7ce4cf0182c9063b2d2884d56/remittance-checker.html) · [See the changes](https://github.com/jakelowieseguerra-arch/1CISPFICCO/commit/99f67d2bb44b16b7ce4cf0182c9063b2d2884d56)

- LPPI premium now read from the LPP sheets' **Premium Paid** column (which already includes FICA); FICA read from **Total Due FICA**.
- LPPI computation box: FINAL TOTAL = premium − FICA; OVERALL TOTAL = final total + FICA.
- Plan breakdown row **LPPI** = Premium Paid − FICA; **LPPI FICA** = Total Due FICA.
- Comparison with the BREAKDOWN sheet's LPP net now adds FICA back (BREAKDOWN's LPP net is LPPI + FICA).

### 2026-12-14 — Remittance Checker, revision 3b
[Open this version](https://raw.githack.com/jakelowieseguerra-arch/1CISPFICCO/ea871198787590a5d3ccf1d61017c7ee5d500c22/remittance-checker.html) · [See the changes](https://github.com/jakelowieseguerra-arch/1CISPFICCO/commit/ea871198787590a5d3ccf1d61017c7ee5d500c22)

- Added the **LPPI computation** box: one row per LPP sheet (LPPI SINGLE / LPPI JOINT), then COMBINED TOTAL, FINAL TOTAL and OVERALL TOTAL, with FICA shown on a red line under each premium. Colours follow the monitoring sheet (green single, blue joint, bright green totals).

### 2026-12-11 — Remittance Checker, revision 3
[Open this version](https://raw.githack.com/jakelowieseguerra-arch/1CISPFICCO/a6c1f8909dde602565ae01b8821f327ecca37cf5/remittance-checker.html) · [See the changes](https://github.com/jakelowieseguerra-arch/1CISPFICCO/commit/a6c1f8909dde602565ae01b8821f327ecca37cf5)

- Plan breakdown is now counted from the member rows of each plan sheet (gender, sum insured, premium, status, FICA columns found by their labels), instead of reading typed totals.
- Sheet names matched by pattern, so older and newer plan names both work (e.g. PLAN 100/150, PLAN 365/460, FORTITUDE/250, FAITH/350).
- Flags members that have a name and premium but no gender, and members marked "Others".
- Accepts both SUBTOTAL and TOTAL rows; reads the branch name, the Summary sheet's remittance items, and the Total Amount of Deposit when no deposit is typed.
- Accepts "GENDER (M/F)" as the gender header.

### 2026-12-11 — Remittance Checker, revision 2
[Open this version](https://raw.githack.com/jakelowieseguerra-arch/1CISPFICCO/e822ee01df0131d69bf8914a1ac3a2e2907802ac/remittance-checker.html) · [See the changes](https://github.com/jakelowieseguerra-arch/1CISPFICCO/commit/e822ee01df0131d69bf8914a1ac3a2e2907802ac)

- Page widened (1040 → 1280 px) for the bigger table.
- Added an **Analyst** field (default JLJS).
- **Plan breakdown** rebuilt in the Plan Summary layout (male / female counts, sum insured, premium, adjustments, new, renewal, reinstated), styled like the Excel sheet, with a total row.
- Added a **Copy for Excel** button for the plan breakdown.
- Each plan row is compared with the BREAKDOWN sheet's net premium.

### 2026-12-11 — Remittance Checker added (revision 1)
[Open this version](https://raw.githack.com/jakelowieseguerra-arch/1CISPFICCO/93c9c8e7cf0f367cdca1669e52b813737f062db0/remittance-checker.html) · [See the changes](https://github.com/jakelowieseguerra-arch/1CISPFICCO/commit/93c9c8e7cf0f367cdca1669e52b813737f062db0)

- New page `remittance-checker.html`: load the 1CISP Life report and the LPPI & SII report, optionally type the amount deposited, then **Check remittance**.
- Checks: gross − fee − MSCF = net on every plan row; LPP and SII rows match the LPPI & SII Summary; typed insured counts vs member count; Plan Summary premiums vs Summary sheet; no "Others" genders; SUMMARY BREAKDOWN total vs BREAKDOWN; deposit vs net remittance; all sheets for the same month; typed numbers in the GRAND TOTAL block.
- Home page: added a **Tools** section and nav link with a card for the Monthly Remittance Checker.

### 2026-12-10 — Website created
[Open this version](https://raw.githack.com/jakelowieseguerra-arch/1CISPFICCO/1681d4b9a3214c35f6c6f45720754d1bff9390ff/index.html) · [See the changes](https://github.com/jakelowieseguerra-arch/1CISPFICCO/commit/1681d4b9a3214c35f6c6f45720754d1bff9390ff)

- Repository created; first home page `index.html` with the 1CISP logo, Welcome, About, Services (three cards) and Contact sections.
