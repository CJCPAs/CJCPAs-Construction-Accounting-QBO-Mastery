# Essential Reports for Construction Contractors

## Overview

Reports transform your QuickBooks Online data into actionable insights. This guide covers the main reports for construction contractors, including standard reports, custom configurations, and construction-specific metrics. The sample reports below use one fictional company and tie to each other. Report names and menus change; if you do not see one, use the search box on the Reports page.

> ⚠️ **Disclaimer**: This guide is for informational purposes only. Consult with a qualified CPA before making business decisions based on reports. See full [disclaimer](../../README.md#%EF%B8%8F-important-disclaimer).

---

## Table of Contents

1. [Report Categories Overview](#report-categories-overview)
2. [Job Profitability Reports](#job-profitability-reports)
3. [Financial Statements](#financial-statements)
4. [Accounts Receivable Reports](#accounts-receivable-reports)
5. [Accounts Payable Reports](#accounts-payable-reports)
6. [Work in Progress (WIP) Reports](#work-in-progress-wip-reports)
7. [Cash Flow Reports](#cash-flow-reports)
8. [Trial Balance and General Ledger](#trial-balance-and-general-ledger)
9. [Custom Reports and KPIs](#custom-reports-and-kpis)
10. [Report Schedule and Distribution](#report-schedule-and-distribution)

---

## Report Categories Overview

### QBO Report Navigation

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    QBO REPORT CATEGORIES                                     │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Navigation: Left Menu → Reports                                            │
│                                                                              │
│  FAVORITES (Customizable)                                                    │
│  └── Your most-used reports                                                  │
│                                                                              │
│  BUSINESS OVERVIEW                                                           │
│  ├── Profit and Loss                                                        │
│  ├── Balance Sheet                                                           │
│  ├── Statement of Cash Flows                                                │
│  └── Company Snapshot                                                        │
│                                                                              │
│  WHO OWES YOU (Receivables)                                                  │
│  ├── Accounts Receivable Aging Summary/Detail                               │
│  ├── Collections Report                                                      │
│  └── Unbilled Charges                                                        │
│                                                                              │
│  WHAT YOU OWE (Payables)                                                     │
│  ├── Accounts Payable Aging Summary/Detail                                  │
│  ├── Unpaid Bills                                                            │
│  └── 1099 Contractor Balance                                                │
│                                                                              │
│  SALES AND CUSTOMERS                                                         │
│  ├── Sales by Customer Summary/Detail                                       │
│  ├── Customer Balance Summary/Detail                                        │
│  └── Estimates by Customer                                                   │
│                                                                              │
│  EXPENSES AND VENDORS                                                        │
│  ├── Expenses by Vendor Summary/Detail                                      │
│  ├── Purchases by Vendor Detail                                             │
│  └── Open Purchase Orders                                                   │
│                                                                              │
│  FOR MY ACCOUNTANT                                                           │
│  ├── Trial Balance                                                           │
│  ├── General Ledger                                                          │
│  ├── Journal                                                                 │
│  └── Audit Log                                                               │
│                                                                              │
│  PAYROLL                                                                     │
│  └── Various payroll reports (if using QBO Payroll)                         │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Construction-Essential Reports Matrix

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    ESSENTIAL REPORTS BY FREQUENCY                            │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  DAILY:                                                                      │
│  • Bank balances (Dashboard or banking app)                                 │
│  • Deposits to be made                                                       │
│                                                                              │
│  WEEKLY:                                                                     │
│  • A/R Aging Summary                                                         │
│  • A/P Aging Summary                                                         │
│  • Open Purchase Orders                                                      │
│  • Cash position (checking + pending)                                       │
│                                                                              │
│  BI-WEEKLY/MONTHLY:                                                          │
│  • Profit & Loss by Class (Job Profitability)                               │
│  • Job Cost Detail                                                           │
│  • Balance Sheet                                                             │
│  • Statement of Cash Flows                                                   │
│  • WIP Schedule                                                              │
│  • Bank Reconciliation                                                       │
│                                                                              │
│  QUARTERLY:                                                                  │
│  • Comparative P&L (vs prior year/quarter)                                  │
│  • Budget vs Actual                                                          │
│  • Backlog Report                                                            │
│  • KPI Dashboard                                                             │
│                                                                              │
│  ANNUALLY:                                                                   │
│  • Year-over-year comparison                                                │
│  • Tax summary reports                                                       │
│  • 1099 Summary                                                              │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Job Profitability Reports

### Profit and Loss by Class

**The most important report for construction contractors.** If you track jobs with Projects (recommended, since QBO Plus allows only 40 classes and locations combined), use Profit and Loss by Customer or the project's own reports the same way.

This sample is dated after the month-end WIP entry, so revenue equals earned revenue, not billings.

```
Navigation: Reports → Profit and Loss by Class (or search "profit loss class")

┌─────────────────────────────────────────────────────────────────────────────┐
│                    PROFIT AND LOSS BY CLASS                                  │
│                    January 1 - March 31, 2026                                │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│                       Smith     Johnson   Martinez   OVERHEAD    TOTAL      │
│                       Res.      Remodel   Custom                            │
│  ────────────────────────────────────────────────────────────────────────── │
│  Revenue                                                                     │
│   Contract Revenue   $175,000   $95,000   $45,000        -     $315,000    │
│   Change Orders        5,000     8,500         -         -       13,500    │
│  ────────────────────────────────────────────────────────────────────────── │
│  Total Revenue       $180,000  $103,500   $45,000        -     $328,500    │
│                                                                              │
│  Cost of Revenue                                                             │
│   Materials           52,500    28,500    13,500         -       94,500    │
│   Subcontractors      35,000    22,000     9,000         -       66,000    │
│   Direct Labor        38,500    24,700    11,200         -       74,400    │
│   Equipment            5,000     3,800     1,300         -       10,100    │
│   Other Direct         2,000     1,500       500         -        4,000    │
│  ────────────────────────────────────────────────────────────────────────── │
│  Total COGS          $133,000   $80,500   $35,500        -     $249,000    │
│                                                                              │
│  GROSS PROFIT         $47,000   $23,000    $9,500        -      $79,500    │
│  GROSS MARGIN %         26.1%     22.2%     21.1%        -        24.2%    │
│                                                                              │
│  Operating Expenses                                                          │
│   (Not shown by job - all in OVERHEAD column)                               │
│   Office Salaries          -         -         -    $18,000     $18,000    │
│   Rent                     -         -         -      4,500       4,500    │
│   Insurance                -         -         -      6,000       6,000    │
│   Other Overhead           -         -         -      9,000       9,000     │
│  ────────────────────────────────────────────────────────────────────────── │
│  Total Operating Exp       -         -         -    $37,500     $37,500     │
│                                                                             │
│  Other Income (interest)   -         -         -        500         500     │
│                                                                             │
│  NET PROFIT           $47,000   $23,000    $9,500  ($37,000)    $42,500     │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

**How to Customize:**

```
Click: Customize (upper right)

General:
• Report period: This Year (or custom dates)
• Accounting method: Accrual
• Number format: Divide by 1000 (optional for large numbers)

Rows/Columns:
• Columns: Classes
• Show non-zero or active rows only: ✓
• Show % of Row: ✓ (adds percentage columns)

Filter:
• Classes: Select specific jobs or "All"
• Active classes only: ✓ (hides completed jobs)

Header/Footer:
• Show logo: As desired
• Report title: Customize if needed

Click: Run Report

To save as favorite: Save customization → Name it → Add to favorites
```

### Job Cost Detail Report

**Drill down into specific job costs:**

```
Navigation: Reports → Transaction Detail by Account (customize) or 
            Reports → Profit and Loss Detail by Class

For a specific job, filter to show:
• All transactions
• Account detail
• Date, memo, vendor/customer

Use to answer:
• What specific costs hit this job?
• Who did we pay for this job?
• When were costs incurred?
```

### Project Profitability Summary (QBO Plus/Advanced)

```
Navigation: Reports → Project Profitability Summary

Shows by project:
• Income
• Costs (split by category)
• Hours worked
• Profit and profit margin

More visual than P&L by Class but less customizable
```

---

## Financial Statements

### Balance Sheet

```
Navigation: Reports → Balance Sheet

┌─────────────────────────────────────────────────────────────────────────────┐
│                    BALANCE SHEET                                             │
│                    As of March 31, 2026                                      │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ASSETS                                                                      │
│  ─────                                                                       │
│  Current Assets                                                              │
│    Checking - Operating           $125,000                                  │
│    Savings - Reserve               50,000                                   │
│    Accounts Receivable            285,000                                   │
│    Retainage Receivable            45,000                                   │
│    Costs in Excess (Underbilling)  32,000                                   │
│  ──────────────────────────────────────────                                 │
│  Total Current Assets             $537,000                                  │
│                                                                              │
│  Fixed Assets                                                                │
│    Equipment                      $185,000                                  │
│    Accumulated Depreciation       (65,000)                                  │
│    Vehicles                         95,000                                  │
│    Accumulated Depreciation       (35,000)                                  │
│  ──────────────────────────────────────────                                 │
│  Total Fixed Assets               $180,000                                  │
│                                                                              │
│  TOTAL ASSETS                     $717,000                                  │
│                                                                              │
│  LIABILITIES                                                                 │
│  ───────────                                                                 │
│  Current Liabilities                                                         │
│    Accounts Payable               $145,000                                  │
│    Retainage Payable (to subs)     28,000                                   │
│    Billings in Excess (Overbill)   55,000                                   │
│    Credit Cards                     8,500                                   │
│    Line of Credit                       -                                   │
│    Payroll Liabilities              12,000                                  │
│    Current Portion LT Debt          24,000                                  │
│  ──────────────────────────────────────────                                 │
│  Total Current Liabilities        $272,500                                  │
│                                                                              │
│  Long-Term Liabilities                                                       │
│    Equipment Loans                 $85,000                                  │
│  ──────────────────────────────────────────                                 │
│  Total Long-Term Liabilities       $85,000                                  │
│                                                                              │
│  TOTAL LIABILITIES                $357,500                                  │
│                                                                              │
│  EQUITY                                                                      │
│  ──────                                                                      │
│    Owner's Equity/Capital         $250,000                                  │
│    Retained Earnings               67,000                                   │
│    Net Income (YTD)                42,500                                   │
│  ──────────────────────────────────────────                                 │
│  TOTAL EQUITY                     $359,500                                  │
│                                                                              │
│  TOTAL LIABILITIES & EQUITY       $717,000                                  │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

**Key Construction-Specific Lines:**

```
WATCH THESE ACCOUNTS:

ASSETS:
• Retainage Receivable - Money customers are holding back until release.
  If release still depends on more work or acceptance, GAAP puts it in the
  net contract asset or liability, not in receivables
• Costs in Excess (Underbilling) - You've earned more than billed (WIP asset)

LIABILITIES:
• Retainage Payable - Money you are holding back from subs until release
• Billings in Excess (Overbilling) - You've billed more than earned (WIP liability)

The difference between over and underbilling shows if you're:
• Net underbilled: Financing customers' projects (need more working capital)
• Net overbilled: Customers financing your operations (better cash position)
```

### Profit and Loss Statement

```
Navigation: Reports → Profit and Loss

Standard income statement. For construction, use P&L by Class instead 
for job-level detail.

For company-wide summary:
┌─────────────────────────────────────────────────────────────────────────────┐
│                    PROFIT AND LOSS                                           │
│                    January 1 - March 31, 2026                                │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Revenue                                                                     │
│    Contract Revenue                          $315,000                        │
│    Change Order Revenue                        13,500                        │
│  ──────────────────────────────────────────────────────                     │
│  Total Revenue                               $328,500                        │
│                                                                              │
│  Cost of Goods Sold                                                          │
│    Materials                                  $94,500                        │
│    Subcontractors                              66,000                        │
│    Direct Labor                                74,400                        │
│    Equipment                                   10,100                        │
│    Other Direct Costs                           4,000                        │
│  ──────────────────────────────────────────────────────                     │
│  Total COGS                                  $249,000                        │
│                                                                              │
│  GROSS PROFIT                                 $79,500                        │
│  GROSS MARGIN                                   24.2%                        │
│                                                                              │
│  Operating Expenses                                                          │
│    Salaries - Office                          $18,000                        │
│    Rent                                         4,500                        │
│    Insurance                                    6,000                        │
│    Depreciation                                 3,500                        │
│    Office Supplies                              1,200                        │
│    Professional Fees                            1,500                        │
│    Marketing                                    1,000                        │
│    Utilities & Phone                            1,300                        │
│    Other                                          500                        │
│  ──────────────────────────────────────────────────────                     │
│  Total Operating Expenses                     $37,500                        │
│                                                                              │
│  NET OPERATING INCOME                         $42,000                        │
│                                                                              │
│  Other Income/Expense                                                        │
│    Interest Income                               $500                        │
│    Interest Expense                               (0)                        │
│  ──────────────────────────────────────────────────────                     │
│  NET INCOME                                   $42,500                        │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Statement of Cash Flows

```
Navigation: Reports → Statement of Cash Flows

Shows cash movement by category - critical for contractors who are 
profitable on paper but struggle with cash.

┌─────────────────────────────────────────────────────────────────────────────┐
│                    STATEMENT OF CASH FLOWS                                   │
│                    January 1 - March 31, 2026                                │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  OPERATING ACTIVITIES                                                        │
│    Net Income                                       $42,500                  │
│                                                                              │
│    Adjustments to reconcile Net Income:                                      │
│      Depreciation                                    3,500                   │
│      (Increase) in Accounts Receivable             (45,000)                  │
│      (Increase) in Retainage Receivable            (12,000)                  │
│      Increase in Accounts Payable                   25,000                   │
│      Increase in Retainage Payable                   5,000                   │
│      Increase in Overbilling                        18,000                   │
│  ──────────────────────────────────────────────────────────                 │
│  Net cash from Operating Activities                 $37,000                  │
│                                                                              │
│  INVESTING ACTIVITIES                                                        │
│    Purchase of Equipment                           ($15,000)                 │
│  ──────────────────────────────────────────────────────────                 │
│  Net cash from Investing Activities                ($15,000)                 │
│                                                                              │
│  FINANCING ACTIVITIES                                                        │
│    Owner Distributions                             ($10,000)                 │
│    Equipment Loan Payments                          (6,000)                  │
│  ──────────────────────────────────────────────────────────                 │
│  Net cash from Financing Activities                ($16,000)                 │
│                                                                              │
│  NET CHANGE IN CASH                                  $6,000                  │
│                                                                              │
│  Cash at Beginning of Period                       $169,000                  │
│  Cash at End of Period                             $175,000                  │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Accounts Receivable Reports

### A/R Aging Summary

```
Navigation: Reports → Accounts Receivable Aging Summary

┌─────────────────────────────────────────────────────────────────────────────┐
│                    A/R AGING SUMMARY                                         │
│                    As of March 31, 2026                                      │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Customer         │ Current │ 1-30  │ 31-60 │ 61-90 │ 91+   │ TOTAL        │
│  ─────────────────┼─────────┼───────┼───────┼───────┼───────┼──────────────│
│  Smith Family     │ $45,000 │     - │     - │     - │     - │ $45,000      │
│  Johnson LLC      │  38,000 │ 8,500 │     - │     - │     - │  46,500      │
│  Martinez Home    │  28,500 │     - │     - │     - │     - │  28,500      │
│  ABC Corp         │  90,000 │35,000 │12,000 │     - │     - │ 137,000       │
│  City of Dallas   │  15,000 │     - │ 8,000 │ 5,000 │     - │  28,000      │
│  ─────────────────┼─────────┼───────┼───────┼───────┼───────┼──────────────│
│  TOTAL            │$216,500 │$43,500│$20,000│ $5,000│     - │$285,000       │
│                                                                             │
│  % of Total:      │  76.0%  │ 15.3% │  7.0% │  1.8% │  0%   │   100%*       │
│                                                                             │
│  * Percentages may not add to 100 because of rounding.                      │
│  Tie-out: total equals Accounts Receivable on the balance sheet.            │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘

INTERPRETATION:
• 76.0% current - healthy
• Watch 31-60 and 61-90 categories
• Investigate anything 60+ days
• Government (City of Dallas) often pays slower
```

### A/R by Job (Custom Report)

To see receivables by specific job:

```
Method 1: A/R Aging Detail
Navigation: Reports → Accounts Receivable Aging Detail → Filter by
Customer/Project
(If each job is a project, the project appears as its own customer line)

Method 2: Customer Balance Detail
Navigation: Reports → Customer Balance Detail
Filter by customer or project
Shows invoices making up the balance
```

### Collections Report

```
Navigation: Reports → Collections Report

Shows:
• Customers with past due balances
• Days past due
• Contact information
• Last payment date

Use for: Weekly collection calls
```

### Retainage Receivable Report

```
No QBO plan has built-in retainage reports (a beta exists in Intuit
Enterprise Suite as of December 2026).

Create custom report:
1. Reports → Transaction Detail by Account → Customize
2. Dates: All Dates. Filter: Retainage Receivable account only
3. Group by Customer/Project to see retainage by job
4. Tie the total to Retainage Receivable on the balance sheet

Do the same with the Retainage Payable account, grouped by Vendor.
```

---

## Accounts Payable Reports

### A/P Aging Summary

```
Navigation: Reports → Accounts Payable Aging Summary

┌─────────────────────────────────────────────────────────────────────────────┐
│                    A/P AGING SUMMARY                                         │
│                    As of March 31, 2026                                      │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Vendor            │ Current │ 1-30  │ 31-60 │ 61-90 │ 91+   │ TOTAL       │
│  ──────────────────┼─────────┼───────┼───────┼───────┼───────┼─────────────│
│  ABC Lumber        │ $25,000 │ 8,000 │     - │     - │     - │ $33,000     │
│  XYZ Electric Sub  │  18,500 │     - │     - │     - │     - │  18,500     │
│  Best Plumbing     │  12,000 │ 5,500 │     - │     - │     - │  17,500     │
│  Concrete Supply   │  49,500 │15,000 │ 8,000 │     - │     - │  72,500      │
│  Tool Rental       │   3,500 │     - │     - │     - │     - │   3,500     │
│  ──────────────────┼─────────┼───────┼───────┼───────┼───────┼─────────────│
│  TOTAL             │$108,500 │$28,500│ $8,000│     - │     - │$145,000      │
│                                                                             │
│  % of Total:       │  74.8%  │ 19.7% │  5.5% │   0%  │   0%  │   100%       │
│                                                                             │
│  Tie-out: total equals Accounts Payable on the balance sheet.               │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘

USE FOR:
• Cash planning - what's due when
• Taking early payment discounts
• Identifying past-due (potential lien risk from subs!)
```

### Unpaid Bills Report

```
Navigation: Reports → Unpaid Bills

Shows:
• All open bills
• Due dates
• Aging status
• Amounts

Use for: Weekly AP payment selection
```

### 1099 Summary/Detail

```
Navigation: Reports → 1099 Transaction Summary (or Detail)

Shows payments to 1099 vendors
Use for: Year-end 1099 preparation
Reporting threshold: $2,000 for 2026 payments, $2,100 for 2027
(it was $600 through 2025). See IRS Publication 15.
```

### Open Purchase Orders

```
Navigation: Reports → Open Purchase Order List (or Open Purchase Orders Detail)

Shows:
• All open POs
• Vendor
• Amount
• Status

Use for: 
• Following up on deliveries
• Identifying stale POs
• Budget committed but not yet billed
```

---

## Work in Progress (WIP) Reports

### WIP Schedule (Manual/Spreadsheet)

**QBO Advanced** has included a WIP over/under-billing report since August/September 2026 ([Intuit update](https://www.firmofthefuture.com/product-update/quickbooks-online-advanced-august-2026-updates/)). Its answer is only as good as your estimates and contract values, so check it the same way. **Plus and lower plans** do not generate WIP schedules. You'll need to compile data:

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    WIP SCHEDULE                                              │
│                    As of March 31, 2026                                      │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Job        │Contract│ Est    │Costs   │% Comp│Earned  │Billed  │Over/Under│
│             │ Value  │ Cost   │to Date │      │Revenue │to Date │          │
│  ───────────┼────────┼────────┼────────┼──────┼────────┼────────┼──────────│
│  Smith Res  │$450,000│$332,500│$133,000│ 40.0%│$180,000│$225,000│($45,000)  │
│  Johnson    │$288,000│$224,000│ $80,500│ 35.9%│$103,500│ $71,500│  $32,000  │
│  Martinez   │$324,000│$255,600│ $35,500│ 13.9%│ $45,000│ $55,000│($10,000)  │
│  ───────────┼────────┼────────┼────────┼──────┼────────┼────────┼────────── │
│  TOTAL      │$1,062K │$812,100│$249,000│      │$328,500│$351,500│($23,000)  │
│                                                                              │
│  Legend:                                                                     │
│  • Over = Overbilled (negative) = Billed more than earned = Liability       │
│  • Under = Underbilled (positive) = Earned more than billed = Asset        │
│                                                                              │
│  Net Position: ($23,000) Overbilled                                         │
│  This means company has billed $23,000 more than earned                     │
│                                                                             │
│  TIE-OUT (all three jobs started this year):                                │
│  • Costs to date $249,000 = Total COGS on the P&L                           │
│  • Earned revenue $328,500 = Total Revenue on the P&L                       │
│  • Underbilled jobs $32,000 = Costs in Excess on the balance sheet          │
│  • Overbilled jobs $45,000 + $10,000 = $55,000 = Billings in Excess         │
│  Do not net jobs against each other on the balance sheet.                   │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘

STEPS TO CREATE:
1. Get contract value (with approved change orders) and estimated total cost
   from signed contracts and PM estimates. QBO's P&L does not have them
2. Pull costs to date by job: All Dates, accrual basis
3. Pull gross billed to date from invoices, including retention withheld
4. Calculate % complete: Costs to Date / Estimated Total Cost
5. Calculate Earned Revenue: Contract Value × % Complete (do not round the
   percentage first)
6. Calculate Over/Under: Earned - Billed (negative = overbilled)
7. If a job shows an expected loss, accrue the rest of the loss now:
   total expected loss × (1 - % complete)
```

### Profit and Loss by Class for WIP Data

```
Use P&L by Class (or Project) to get:
• Revenue billed by job, before WIP entries. For jobs that began in a prior
  year, use All Dates, not This Year
• Costs incurred by job

Compare to:
• Original contract/estimate
• Budget

Calculate:
• Percentage complete
• Estimated cost at completion
• Projected profit
```

---

## Cash Flow Reports

### Cash Flow Forecast

```
QBO has a Cash Flow Planner (limited availability):
Navigation: Dashboard → Cash Flow (if available)

For manual forecast:

┌─────────────────────────────────────────────────────────────────────────────┐
│                    CASH FLOW FORECAST                                        │
│                    April 2026                                                │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Beginning Cash Balance (April 1)                          $175,000         │
│                                                                              │
│  EXPECTED CASH INFLOWS:                                                      │
│  ─────────────────────                                                       │
│  Customer Collections (from AR aging):                                       │
│    Current (assume 80% collected)                          $173,200         │
│    1-30 days (assume 60% collected)                          26,100         │
│    31-60 days (assume 40% collected)                          8,000         │
│  Progress billings expected:                                  85,000         │
│  Other deposits:                                               5,000         │
│  ─────────────────────────────────────────────────                          │
│  Total Expected Inflows:                                   $297,300         │
│                                                                              │
│  EXPECTED CASH OUTFLOWS:                                                     │
│  ──────────────────────                                                      │
│  Accounts Payable (all open bills, incl. past due)         $145,000         │
│  Payroll (bi-weekly × 2)                                     45,000         │
│  Payroll taxes                                               12,000         │
│  Rent                                                         4,500         │
│  Insurance                                                    2,000         │
│  Equipment payments                                           6,000         │
│  Other operating                                              8,000         │
│  ─────────────────────────────────────────────────                          │
│  Total Expected Outflows:                                  $222,500         │
│                                                                             │
│  NET CASH FLOW:                                             $74,800         │
│                                                                             │
│  Ending Cash Balance (April 30)                            $249,800         │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Bank Register/Reconciliation

```
Navigation: All apps → Accounting → Chart of Accounts → View register

For reconciliation:
Navigation: ⚙️ → Reconcile (or All apps → Accounting → Reconcile)

Monthly reconciliation ensures:
• All transactions recorded
• Bank balance matches books
• No errors or fraud
```

---

## Trial Balance and General Ledger

### Trial Balance

Account numbers follow [Chart of Accounts Template 1](../templates/09-chart-of-accounts.md); retainage and retention mean the same thing.

```
Navigation: Reports → Trial Balance

┌─────────────────────────────────────────────────────────────────────────────┐
│                    TRIAL BALANCE                                             │
│                    As of March 31, 2026                                      │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Account                              │    Debit    │   Credit   │          │
│  ─────────────────────────────────────┼─────────────┼────────────┤          │
│  10000 Checking - Operating           │  $125,000   │            │          │
│  10200 Savings - Reserve              │    50,000   │            │          │
│  11000 Accounts Receivable            │   285,000   │            │          │
│  11200 Retainage Receivable           │    45,000   │            │          │
│  12500 Costs in Excess                │    32,000   │            │          │
│  15300 Vehicles                       │    95,000   │            │          │
│  15350 Accum Depr - Vehicles          │             │    35,000  │          │
│  15400 Construction Equipment         │   185,000   │            │          │
│  15450 Accum Depr - Equipment         │             │   $65,000  │          │
│  20000 Accounts Payable               │             │   145,000  │          │
│  20200 Retainage Payable              │             │    28,000  │          │
│  21000 Credit Cards                   │             │     8,500  │          │
│  23000 Payroll Liabilities            │             │    12,000  │          │
│  24500 Billings in Excess             │             │    55,000  │          │
│  25000 Current LT Debt                │             │    24,000  │          │
│  27400 Equipment Loans                │             │    85,000  │          │
│  30000 Owner's Equity                 │             │   250,000  │          │
│  32000 Retained Earnings              │             │    67,000  │          │
│  40000 Contract Revenue               │             │   328,500  │          │
│  50000 Direct Labor                   │    74,400   │            │          │
│  51000 Materials                      │    94,500   │            │          │
│  52000 Subcontractors                 │    66,000   │            │          │
│  54000 Equipment Costs                │    10,100   │            │          │
│  55000 Other Direct                   │     4,000   │            │          │
│  60xxx Operating Expenses             │    37,500   │            │          │
│  70xxx Other Income                   │             │       500  │          │
│  ─────────────────────────────────────┼─────────────┼────────────┤          │
│  TOTAL                                │ $1,103,500  │ $1,103,500 │ ✓        │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘

USE FOR:
• Month-end close verification (debits = credits)
• Accountant review
• Finding posting errors
```

### General Ledger

```
Navigation: Reports → General Ledger

Shows all transactions for all accounts

Customize to:
• Specific date range
• Specific accounts
• With or without details

USE FOR:
• Audit support
• Detailed account investigation
• Full transaction history
```

### Account QuickReport

```
For specific account detail:
1. Go to Chart of Accounts
2. Click on account
3. Click "Run Report" or "Account QuickReport"

Shows all transactions in that account
```

---

## Custom Reports and KPIs

### Building Custom Reports

```
CUSTOMIZATION OPTIONS:

1. ROWS/COLUMNS
   • Change grouping (by account, class, customer, etc.)
   • Add/remove columns
   • Change date comparison periods

2. FILTERS
   • Date range
   • Specific accounts
   • Specific customers/vendors
   • Specific classes (jobs)

3. COMPARE
   • Prior period
   • Prior year
   • Budget

4. HEADER/FOOTER
   • Logo
   • Report title
   • Date/time
```

### Key Performance Indicators (KPIs)

Targets below are general rules of thumb, not published standards. Margins vary widely by trade and by how you classify costs.

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    CONSTRUCTION KPIs                                         │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  PROFITABILITY:                                                              │
│  ───────────────                                                             │
│  Gross Margin by Job = (Revenue - Direct Costs) / Revenue                   │
│  Target: 20-30% for most contractors                                        │
│                                                                              │
│  Net Profit Margin = Net Income / Revenue                                   │
│  Target: 5-10% for healthy contractor                                       │
│                                                                              │
│  LIQUIDITY:                                                                  │
│  ───────────                                                                 │
│  Current Ratio = Current Assets / Current Liabilities                       │
│  Target: 1.25 or higher                                                      │
│                                                                              │
│  Quick Ratio = (Cash + AR) / Current Liabilities                            │
│  Target: 1.0 or higher                                                       │
│                                                                              │
│  WORKING CAPITAL:                                                            │
│  ────────────────                                                            │
│  Working Capital = Current Assets - Current Liabilities                     │
│  Target: Positive and growing                                                │
│                                                                              │
│  EFFICIENCY:                                                                 │
│  ───────────                                                                 │
│  AR Days = (AR / Annual Revenue) × 365 (part year: annualize revenue)       │
│  Target: Under 45 days                                                       │
│                                                                              │
│  AP Days = (AP / Annual COGS) × 365                                         │
│  Target: Match payment terms (30-45 days)                                   │
│                                                                              │
│  BACKLOG:                                                                    │
│  ────────                                                                    │
│  Backlog = Contract Value - Earned Revenue to Date (active jobs)            │
│  Backlog Months = Backlog / Average Monthly Revenue                         │
│  Target: 6-12 months of backlog                                              │
│                                                                              │
│  OVERBILLING/UNDERBILLING:                                                   │
│  ──────────────────────────                                                  │
│  Net Under/Over = Costs in Excess - Billings in Excess                      │
│  Target: Slight overbilling (positive cash flow)                            │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### KPI Dashboard (Spreadsheet)

Create a monthly KPI dashboard by exporting report data:

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    MONTHLY KPI DASHBOARD                                     │
│                    March 2026                                                │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Metric                  │ Mar 26  │ Feb 26  │ YTD     │ Target  │ Status  │
│  ────────────────────────┼─────────┼─────────┼─────────┼─────────┼─────────│
│  Revenue                 │ $115K   │ $108K   │ $329K   │ $100K   │ ✅      │
│  Gross Margin %          │ 24.2%   │ 23.8%   │ 24.2%   │ 25%     │ ⚠️      │
│  Net Margin %            │ 13.0%   │ 11.5%   │ 12.9%   │ 8%      │ ✅      │
│  Current Ratio           │ 1.97    │ 1.85    │ N/A     │ 1.25    │ ✅      │
│  AR Days                 │ 79      │ 81      │ N/A     │ 45      │ ❌        │
│  Backlog                 │ $734K   │ $680K   │ N/A     │ $600K   │ ✅        │
│  Net Over/(Under)billing │ $23.0K  │ $8.5K   │ N/A     │ $0-50K  │ ✅        │
│                                                                              │
│  Legend: ✅ On target  ⚠️ Watch  ❌ Below target                            │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

How the March figures tie to the reports above: AR days = $285,000 ÷ ($328,500 × 4) × 365 = 79. Backlog = $1,062,000 - $328,500 = $733,500. Current ratio = $537,000 ÷ $272,500 = 1.97. Here overbilling is shown as a positive number; the WIP schedule above shows it as a negative.

---

## Report Schedule and Distribution

### Report Calendar

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    REPORT CALENDAR                                           │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  DAILY (Each Morning)                                                        │
│  ─────────────────────                                                       │
│  □ Check bank balances (Dashboard)                                          │
│  □ Review deposits to make                                                   │
│  Audience: Owner, Controller                                                 │
│                                                                              │
│  WEEKLY (Monday)                                                             │
│  ────────────────                                                            │
│  □ A/R Aging Summary                                                         │
│  □ A/P Aging Summary                                                         │
│  □ Open PO List                                                              │
│  □ Cash position summary                                                     │
│  Audience: Owner, Controller, Office Manager                                │
│                                                                              │
│  BI-WEEKLY (With Payroll)                                                    │
│  ──────────────────────                                                      │
│  □ Payroll summary                                                           │
│  □ Time by job report                                                        │
│  Audience: Controller, Payroll processor                                    │
│                                                                              │
│  MONTHLY (By 15th of following month)                                        │
│  ────────────────────────────────────                                        │
│  □ P&L by Class (Job Profitability)                                         │
│  □ Balance Sheet                                                             │
│  □ Statement of Cash Flows                                                   │
│  □ WIP Schedule                                                              │
│  □ Bank Reconciliations                                                      │
│  □ KPI Dashboard                                                             │
│  Audience: Owner, Partners, CPA, Bonding agent (as needed)                  │
│                                                                              │
│  QUARTERLY                                                                   │
│  ─────────                                                                   │
│  □ Comparative P&L (vs prior year)                                          │
│  □ Budget vs Actual                                                          │
│  □ Backlog Report                                                            │
│  □ Equipment depreciation schedule                                          │
│  Audience: Owner, CPA, Bank (if required)                                   │
│                                                                              │
│  ANNUALLY                                                                    │
│  ────────                                                                    │
│  □ Year-end financial statements                                            │
│  □ 1099 Summary                                                              │
│  □ Depreciation schedules                                                    │
│  □ Tax workpapers                                                            │
│  Audience: CPA, Tax preparer, Bonding company                               │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Exporting and Sharing Reports

```
FROM QBO REPORT:

1. EMAIL
   Click: Email → Enter recipients → Send
   
2. EXPORT TO EXCEL
   Click: Export → Export to Excel
   
3. EXPORT TO PDF
   Click: Export → Export to PDF (or Print → Save as PDF)

4. SCHEDULED REPORTS (QBO Advanced)
   Navigate: Reports → Custom Reports → Scheduled
   Set: Frequency, recipients, format
   
FOR BONDING/BANKING:
• Export full financial package as PDF
• Include: P&L, Balance Sheet, Statement of Cash Flows
• Often require aged A/R and A/P
• May require WIP schedule (prepare in Excel)
```

---

## Quick Reference

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    ESSENTIAL REPORTS QUICK REFERENCE                         │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  JOB PROFITABILITY:     Reports → Profit and Loss by Class                  │
│  BALANCE SHEET:         Reports → Balance Sheet                              │
│  CASH FLOW:             Reports → Statement of Cash Flows                   │
│  AR AGING:              Reports → A/R Aging Summary                          │
│  AP AGING:              Reports → A/P Aging Summary                          │
│  TRIAL BALANCE:         Reports → Trial Balance                              │
│  GENERAL LEDGER:        Reports → General Ledger                            │
│  OPEN POs:              Reports → Open Purchase Orders                      │
│  1099 SUMMARY:          Reports → 1099 Transaction Summary                  │
│                                                                              │
│  KEY METRICS TO WATCH:                                                       │
│  • Gross Margin by Job: Target 20-30%                                       │
│  • Net Profit Margin: Target 5-10%                                          │
│  • Current Ratio: Target 1.25+                                              │
│  • AR Days: Target under 45                                                  │
│  • Backlog: Target 6-12 months revenue                                      │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Next Steps

With reporting mastered:
- [WIP Schedules](../tutorials/04-wip-schedules.md) - Detailed WIP analysis
- [Month-End Close](../checklists/11-month-end-close.md) - Monthly reporting process
- [KPI Dashboard Template](../../templates/kpi-dashboard-template.md) - Building your dashboard

---

*[Back to Main Guide](../../README.md)*
