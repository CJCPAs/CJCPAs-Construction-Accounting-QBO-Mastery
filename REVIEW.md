# Deep Review: CJCPAs Construction Accounting QBO Mastery

## Repository Overview

**54 files** (53 Markdown + 1 CSV) totaling ~1.8 MB, organized across 13 directories. This is a community-driven, open-source educational guide for construction accounting in QuickBooks Online, targeting contractors, bookkeepers, and CPAs.

---

## 1. ACCOUNTING ACCURACY

**Overall: Substantially correct.** The content demonstrates strong construction accounting knowledge with issues ranging from imprecise to potentially misleading.

### Critical Issues

**A. Completed Contract Method presented as a current GAAP option** (`docs/01-introduction.md:56-61`)
The revenue recognition methods table presents Completed Contract, POC, and Cost-to-Cost as co-equal alternatives. Under ASC 606 (effective 2018 public / 2019 private), the completed contract method is not available for GAAP when over-time criteria are met. It remains available only for tax purposes under IRC 460 for qualifying small contractors.

**B. WIP definition is inaccurate** (`docs/01-introduction.md:124`)
WIP is defined as "Value of work completed but not yet billed." WIP schedules encompass both over-billed and under-billed positions.

### Technical Imprecisions

- ASC 606 effective date (`docs/reference/12-gaap-principles.md:17`): States "2018" without distinguishing public vs. private entity adoption.
- Over-time recognition criteria (`docs/reference/12-gaap-principles.md:101-106`): Three criteria presented as cumulative when only one needs to be met under ASC 606-10-25-27.
- Incorrect ASC citation (`docs/tutorials/04-wip-schedules.md:28`): References ASC 340-10 for over-time revenue recognition; should be ASC 606-10-25-27.
- $26M small contractor threshold (multiple files): Stated as fixed without noting it's inflation-adjusted annually.
- Internal equipment charge entry (`docs/tutorials/03-job-costing-setup.md:367-377`): Credits Accumulated Depreciation directly from COGS, which is unconventional.

### What's Done Well
- Over/under billing calculations are correct throughout
- Prohibition on netting over/under billing across contracts properly emphasized
- Loss contract treatment (immediate full recognition) is accurate
- Retention accounting has correct journal entries on both AR and AP sides
- Contract types tutorial is comprehensive with sound risk allocation framework

---

## 2. COMPLIANCE & REGULATORY CONTENT

### Critical Issue

**State prevailing wage list is inaccurate** (`docs/workflows/05-prevailing-wage-certified-payroll.md:164-174`)
- Indiana: Repealed prevailing wage law in 2015
- Kentucky: Repealed prevailing wage law in 2017
- Arkansas: Does not have a prevailing wage law
- Wyoming: Does not have a prevailing wage law
- Texas: No standalone state law (follows Davis-Bacon for federal projects only)

### High Priority Issues

- Statutory lien waiver forms not mentioned (`docs/workflows/02-subcontractor-1099-lien-waivers.md`): Several states mandate specific statutory forms; others are void.
- 2023 Davis-Bacon final rule not referenced (most significant regulatory change in decades)
- 1099 penalty amounts may be outdated (intentional disregard now $630+)

### Moderate Issues

- Texas sales tax exemptions oversimplified
- No economic nexus discussion for multi-state contractors
- Misclassification penalty "35%" doesn't align with IRC Section 3509 tiered rates

---

## 3. TEMPLATES & CHART OF ACCOUNTS

**Overall collection: 8.7/10**

### Defects Found

| Template | Rating | Key Issue |
|----------|--------|-----------|
| COA CSV | 8/10 | All COGS accounts use `Supplies & Materials - COGS` detail type, even for labor and subcontractor accounts |
| Equipment Rate Calculator | 7.5/10 | Arithmetic error: $12,246 annual ownership cost doesn't match component sum ($11,646) |
| Change Order Log | 7.5/10 | Type Analysis percentages wrong (shows 83.7%, 24.4%, 51.7%; correct: 52.3%, 15.3%, 32.4%) |
| Retention Tracker | 9/10 | Account numbers (12100/22100) differ from CSV (11200/20200) |
| Job Cost Budget | 9/10 | Maps to parent account numbers that don't exist in the CSV |

### Strong Templates
- WIP Schedule (9.5/10): Correct POC methodology with balance sheet reconciliation
- KPI Dashboard (9.5/10): All benchmarks verified against industry standards
- Subcontractor Compliance (9.5/10): Comprehensive and accurate

---

## 4. DOCUMENTATION STRUCTURE & NAVIGATION

### Issues

- **Broken link**: `docs/workflows/08-electronic-documents.md:546` links to non-existent `./README.md`
- **Number collision**: Both `tutorials/11-budget-vs-actual.md` and `checklists/11-month-end-close.md` use prefix "11"
- **Disconnected learning paths**: Setup, Basics, and Workflows sections are not reachable through Previous/Next navigation
- **Plain-text chapter references** in `docs/reference/10-common-mistakes.md` should be hyperlinks
- **Glossary never linked** from any document except README
- **Content overlap** between Getting Started, Company Settings, and Classes/Locations without cross-references
- **"Screenshots" claimed** in README but only ASCII diagrams exist
- **Inconsistent disclaimers**: Some files have them, tutorials and reference files do not

---

## 5. WORKFLOWS, ADVANCED TOPICS & INTEGRATIONS

### Key Gaps

- **Multi-entity**: Missing IRC Section 482 citation, corporate veil piercing caveat, workers' comp implications
- **Insurance**: Missing Pollution/Environmental, Inland Marine, Installation Floater, SDI, Cyber Liability
- **Reporting**: Missing fade analysis, committed cost tracking, equipment utilization, safety metrics (EMR)
- **Integrations**: Missing Sage/Viewpoint, Spectrum, PlanGrid/Autodesk Build, Bluebeam

### Cross-Section Conflicts

- CSI Division numbering uses old 16-division format (current is 50-division MasterFormat since 2004)
- G703 data inconsistency acknowledged but not corrected in AIA companion
- Labor burden rates in time tracking not reconciled with WIP template cost basis
- Tax figures (Section 179, bonus depreciation) are 2024 values with no update mechanism

---

## PRIORITY RECOMMENDATIONS

### Must Fix

| # | Issue | File |
|---|-------|------|
| 1 | Correct state prevailing wage list | `workflows/05-prevailing-wage-certified-payroll.md` |
| 2 | Fix completed contract method as GAAP option | `docs/01-introduction.md` |
| 3 | Fix WIP definition | `docs/01-introduction.md` |
| 4 | Add statutory lien waiver form warning | `workflows/02-subcontractor-1099-lien-waivers.md` |
| 5 | Fix equipment rate calculator arithmetic | `templates/equipment-rate-calculator-template.md` |
| 6 | Fix change order log percentages | `templates/change-order-log-template.md` |

### Should Fix

| # | Issue | File(s) |
|---|-------|---------|
| 7 | Harmonize account numbers across templates | Multiple |
| 8 | Fix broken link to non-existent `./README.md` | `workflows/08-electronic-documents.md` |
| 9 | Use correct COGS detail types in CSV | `templates/construction-coa-general-contractor.csv` |
| 10 | Fix ASC 340-10 citation | `tutorials/04-wip-schedules.md` |
| 11 | Clarify ASC 606 over-time criteria as alternative, not cumulative | `reference/12-gaap-principles.md` |
| 12 | Add date stamps to inflation-adjusted figures | Multiple |
| 13 | Convert "see Chapter X" to hyperlinks | `reference/10-common-mistakes.md` |
| 14 | Cross-reference Getting Started to Migration Tips and Setup guides | `docs/02-getting-started.md` |

### Nice to Fix

| # | Issue |
|---|-------|
| 15 | Add fade analysis to reporting/KPI coverage |
| 16 | Add missing glossary terms (ASC 606, GMP, Three-Way Matching, etc.) |
| 17 | Update CSI divisions to current 50-division MasterFormat |
| 18 | Add IRC Section 482 reference to multi-entity guide |
| 19 | Add corporate veil piercing caveat to multi-entity guide |
| 20 | Add missing insurance types (Inland Marine, Pollution, Installation Floater) |
| 21 | Add economic nexus discussion to sales tax guide |
| 22 | Reference 2023 Davis-Bacon final rule changes |
| 23 | Add navigation links to disconnected sections |
| 24 | Link glossary from tutorial and reference files |
