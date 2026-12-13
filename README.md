# 1CISPFICCO

Website for 1CISP · FICCO, hosted free on GitHub Pages.

- `index.html` — home page (About, Tools, Services, Contact)
- `remittance-checker.html` — Monthly Remittance Checker (reads the branch's Excel reports in the browser; files are never uploaded)
- `logo.png` — 1CISP logo

## Revision history

Newest first. Dates are Manila time.

### 2026-12-14 — Remittance Checker, revision 8
- Result buttons are coloured: red for **Needs fixing**, amber for **To review**, green for **passed** checks.

### 2026-12-14 — Remittance Checker, revision 7
- Results are shown as a row of buttons (Needs fixing / To review / passed). Clicking a button opens its list of items.

### 2026-12-14 — Remittance Checker, revision 6
- Needs fixing, To review and passed checks are collapsible, and closed by default.

### 2026-12-14 — Remittance Checker, revision 5
- Added a **Clear** button to reset the loaded files and results.
- Results grouped into **Needs fixing**, **To review** and **passed**.
- LPPI in the plan breakdown = Premium Paid − FICA.

### 2026-12-14 — Remittance Checker, revision 4
- LPPI premium now read from the LPP sheets' **Premium Paid** column (which already includes FICA); FICA read from **Total Due FICA**.
- LPPI computation box: FINAL TOTAL = premium − FICA; OVERALL TOTAL = final total + FICA.
- Plan breakdown row **LPPI** = Premium Paid − FICA; **LPPI FICA** = Total Due FICA.
- Comparison with the BREAKDOWN sheet's LPP net now adds FICA back (BREAKDOWN's LPP net is LPPI + FICA).

### 2026-12-14 — Remittance Checker, revision 3b
- Added the **LPPI computation** box: one row per LPP sheet (LPPI SINGLE / LPPI JOINT), then COMBINED TOTAL, FINAL TOTAL and OVERALL TOTAL, with FICA shown on a red line under each premium. Colours follow the monitoring sheet (green single, blue joint, bright green totals).

### 2026-12-11 — Remittance Checker, revision 3
- Plan breakdown is now counted from the member rows of each plan sheet (gender, sum insured, premium, status, FICA columns found by their labels), instead of reading typed totals.
- Sheet names matched by pattern, so older and newer plan names both work (e.g. PLAN 100/150, PLAN 365/460, FORTITUDE/250, FAITH/350).
- Flags members that have a name and premium but no gender, and members marked "Others".
- Accepts both SUBTOTAL and TOTAL rows; reads the branch name, the Summary sheet's remittance items, and the Total Amount of Deposit when no deposit is typed.
- Accepts "GENDER (M/F)" as the gender header.

### 2026-12-11 — Remittance Checker, revision 2
- Page widened (1040 → 1280 px) for the bigger table.
- Added an **Analyst** field (default JLJS).
- **Plan breakdown** rebuilt in the Plan Summary layout (male / female counts, sum insured, premium, adjustments, new, renewal, reinstated), styled like the Excel sheet, with a total row.
- Added a **Copy for Excel** button for the plan breakdown.
- Each plan row is compared with the BREAKDOWN sheet's net premium.

### 2026-12-11 — Remittance Checker added (revision 1)
- New page `remittance-checker.html`: load the 1CISP Life report and the LPPI & SII report, optionally type the amount deposited, then **Check remittance**.
- Checks: gross − fee − MSCF = net on every plan row; LPP and SII rows match the LPPI & SII Summary; typed insured counts vs member count; Plan Summary premiums vs Summary sheet; no "Others" genders; SUMMARY BREAKDOWN total vs BREAKDOWN; deposit vs net remittance; all sheets for the same month; typed numbers in the GRAND TOTAL block.
- Home page: added a **Tools** section and nav link with a card for the Monthly Remittance Checker.

### 2026-12-10 — Website created
- Repository created; first home page `index.html` with the 1CISP logo, Welcome, About, Services (three cards) and Contact sections.
