# Work in Progress (WIP) Schedule Template

## Instructions

**Ready-made version:** [wip-schedule-calculator.csv](./wip-schedule-calculator.csv) opens in Excel or Google Sheets with the formulas already in place. Rows 2-4 are sample jobs (one under-billed, one over-billed, one losing money); type over them and use the empty rows below. Save it as an .xlsx or Google Sheets file, because a CSV keeps only values once you save it. Row 2 is the October 31 schedule from the [worked example](../docs/tutorials/12-worked-example.md).

To build your own instead, copy the structure below and customize it.

---

## WIP Schedule Header

```
COMPANY NAME: ___________________________________
WIP SCHEDULE
As of: [DATE]
Prepared by: _________________ Date: _________
Reviewed by: _________________ Date: _________
```

---

## WIP Schedule - Main Table

| # | Job Name | Contract Value | Approved COs | Revised Contract | Est. Cost | Cost to Date | % Complete | Earned Revenue | Billed to Date | Over/(Under) |
|---|----------|---------------|--------------|------------------|-----------|--------------|------------|----------------|----------------|--------------|
| 1 |          | $             | $            | $                | $         | $            |     %      | $              | $              | $            |
| 2 |          | $             | $            | $                | $         | $            |     %      | $              | $              | $            |
| 3 |          | $             | $            | $                | $         | $            |     %      | $              | $              | $            |
| 4 |          | $             | $            | $                | $         | $            |     %      | $              | $              | $            |
| 5 |          | $             | $            | $                | $         | $            |     %      | $              | $              | $            |
|   | **TOTALS** | $           | $            | $                | $         | $            |            | $              | $              | $            |

---

## Column Definitions

### Contract Value
Original contract amount from signed agreement

### Approved COs
Total of all approved change orders to date

### Revised Contract
Contract Value + Approved COs = Total Current Contract

### Est. Cost (Estimated Total Cost)
Current estimate of TOTAL cost when the job is finished (cost to date + cost to complete)
- Original estimate adjusted for:
  - Change orders
  - Scope changes
  - Cost overruns/savings
  - Updated from Project Manager

### Cost to Date
Actual costs incurred through the reporting date
- Pull from QBO Project profitability or P&L by Customer (use P&L by Class only if each job is a class)
- Include: Labor, Materials, Subs, Equipment (at cost, no markup), Other Direct
- Leave out: materials the customer does not control yet, and unusual waste or theft

### % Complete
**Formula: Cost to Date ÷ Estimated Total Cost**

Example:
- Cost to Date: $400,000
- Est. Total Cost: $1,000,000
- % Complete: 40%

### Earned Revenue
**Formula: Revised Contract × % Complete**

Large uninstalled materials may need a different calculation. See [Work in Progress Materials](../docs/workflows/04-equipment-capitalization.md#work-in-progress-materials). Loss jobs also need a provision (see Loss Jobs below).

Example:
- Revised Contract: $1,200,000
- % Complete: 40%
- Earned Revenue: $480,000

### Billed to Date
Total amount invoiced to customer through reporting date, **before** retention is taken out
- Pull from QBO invoice history for the project. Do not use the open customer balance; it leaves out paid invoices and retention
- Include all progress billings

### Over/(Under) Billing
**Formula: Billed to Date - Earned Revenue**

- **Positive (Over)**: Billed more than earned = Liability
- **Negative (Under)**: Earned more than billed = Asset

### Loss Jobs
If estimated total cost is more than the revised contract, record the **whole** expected loss now (ASC 605-35-25-45). Part of it is already in the books through % complete, so:

**Formula: Loss Provision = Total Expected Loss × (1 - % Complete)**

Example:
- Revised Contract $1,000,000, Est. Cost $1,100,000: expected loss $100,000
- 60% complete: cost to date $660,000, earned revenue $600,000, loss already recorded $60,000
- Provision needed: $100,000 × 40% = $40,000 (Dr 55950 Contract Loss Provision, Cr 24600 Provision for Losses on Contracts)

---

## Summary Section

```
WIP SUMMARY
═══════════════════════════════════════════════════════════════

Total Revised Contracts:                    $______________
Total Estimated Costs:                      $______________
Total Estimated Gross Profit:               $______________
Estimated Overall Margin:                   _____________%

Total Costs to Date:                        $______________
Total Earned Revenue:                       $______________
Total Billed to Date:                       $______________

NET OVER/(UNDER) BILLING:                   $______________

Jobs Over-billed (Liability):               $______________
Jobs Under-billed (Asset):                  $______________
Net Position:                               $______________

═══════════════════════════════════════════════════════════════
```

---

## Reconciliation to Balance Sheet

```
BALANCE SHEET RECONCILIATION
═══════════════════════════════════════════════════════════════

Per WIP Schedule:
  Total Under-billing (Asset):              $______________
  Total Over-billing (Liability):           $______________

Per Balance Sheet:
  Costs in Excess of Billings:              $______________
  Billings in Excess of Costs:              $______________

Retention: on GAAP statements, net conditional retention into the same job's
balance. If you keep it in its own account during the year, list it as a
reconciling item here.

Differences:
  Under-billing Difference:                 $______________ (should be $0)
  Over-billing Difference:                  $______________ (should be $0)

If differences exist, investigate and reconcile before finalizing.

═══════════════════════════════════════════════════════════════
```

---

## Extended WIP with Profitability Analysis

| Job | Revised Contract | Est. Cost | Est. Profit | Est. Margin | Cost to Date | Earned Revenue | Earned Profit | Status |
|-----|-----------------|-----------|-------------|-------------|--------------|----------------|---------------|--------|
|     | $               | $         | $           |     %       | $            | $              | $             |        |
|     | $               | $         | $           |     %       | $            | $              | $             |        |
|     | $               | $         | $           |     %       | $            | $              | $             |        |

### Status Codes:
- **G** = Green (On budget, profitable)
- **Y** = Yellow (Watch - margin below target)
- **R** = Red (Problem - at or below breakeven)

---

## Job Detail Worksheet (One per Job)

```
JOB DETAIL - WIP SUPPORT
═══════════════════════════════════════════════════════════════

Job Name: _______________________________________
Job Number: ____________________________________
Customer: ______________________________________
Start Date: _____________ Est. Completion: _____________

CONTRACT INFORMATION:
────────────────────────────────────────────────────────────────
Original Contract:                          $______________
Change Order #1: ________________           $______________
Change Order #2: ________________           $______________
Change Order #3: ________________           $______________
────────────────────────────────────────────────────────────────
Revised Contract Value:                     $______________

COST ANALYSIS:
────────────────────────────────────────────────────────────────
                        Original    Revised     Cost to     Remaining
                        Budget      Estimate    Date        to Complete
────────────────────────────────────────────────────────────────
Labor                   $________   $________   $________   $________
Materials               $________   $________   $________   $________
Subcontractors          $________   $________   $________   $________
Equipment               $________   $________   $________   $________
Other Direct            $________   $________   $________   $________
────────────────────────────────────────────────────────────────
TOTAL                   $________   $________   $________   $________

PROFITABILITY:
────────────────────────────────────────────────────────────────
Original Estimated Profit:                  $______________
Current Estimated Profit:                   $______________
Profit Fade/(Gain) (Original - Current):    $______________
If Current is a LOSS, provision needed:     $______________
Reason for Variance: _________________________________________

BILLING STATUS:
────────────────────────────────────────────────────────────────
Billed to Date:                             $______________
Retention Held (_____%):                    $______________
Net of Retention:                           $______________
Earned Revenue:                             $______________
Over/(Under) (Billed to Date - Earned):     $______________

NOTES/ISSUES:
────────────────────────────────────────────────────────────────
______________________________________________________________
______________________________________________________________
______________________________________________________________

Prepared by: _________________ Date: _________
PM Review: _________________ Date: _________
═══════════════════════════════════════════════════════════════
```

---

## WIP Adjusting Journal Entry

```
WIP ADJUSTING ENTRY CALCULATION
═══════════════════════════════════════════════════════════════

PRIOR MONTH BALANCES:
  Costs in Excess (CIE):                    $______________
  Billings in Excess (BIE):                 $______________

CURRENT MONTH REQUIRED (per WIP):
  Costs in Excess (CIE):                    $______________
  Billings in Excess (BIE):                 $______________

ADJUSTMENTS NEEDED:
  CIE Increase/(Decrease):                  $______________
  BIE Increase/(Decrease):                  $______________

JOURNAL ENTRY:
────────────────────────────────────────────────────────────────
Date: ______________
Memo: WIP adjustment - [Month Year]

If CIE increased (more under-billing):
  Dr. Costs in Excess of Billings          $______________
    Cr. Contract Revenue                                  $______________

If CIE decreased (less under-billing):
  Dr. Contract Revenue                     $______________
    Cr. Costs in Excess of Billings                      $______________

If BIE increased (more over-billing):
  Dr. Contract Revenue                     $______________
    Cr. Billings in Excess of Costs                      $______________

If BIE decreased (less over-billing):
  Dr. Billings in Excess of Costs          $______________
    Cr. Contract Revenue                                  $______________

Prepared by: _________________ Approved by: _________________
═══════════════════════════════════════════════════════════════
```

---

## Tips for Using This Template

1. **Update Monthly** - WIP should be prepared at minimum monthly
2. **Get PM Input** - Project managers must provide cost-to-complete estimates
   - QBO Advanced added a WIP over/under-billing report in 2026. It still needs accurate estimates; check it against this schedule
3. **Reconcile to GL** - WIP totals must tie to balance sheet accounts
4. **Document Changes** - Note significant estimate changes
5. **Review for Reasonableness** - Jobs over 100% complete, or underbilled with no explanation, indicate problems
6. **Watch for Profit Fade** - Declining margins need investigation
7. **Consider Backlog** - Include jobs not yet started but contracted

---

*Template from CJCPAs Construction Accounting QBO Mastery Guide*

---

*Template only, provided "as is." It is not professional or legal advice and may not meet the rules that apply to you. Adapt it and have a qualified professional review it. See the [full disclaimer](../README.md#%EF%B8%8F-important-disclaimer). Remove this line from your own copy.*
