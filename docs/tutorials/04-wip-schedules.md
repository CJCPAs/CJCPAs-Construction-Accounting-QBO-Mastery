# WIP Schedules & Percentage-of-Completion Accounting

*Educational only, provided "as is." Not professional advice. See the [full disclaimer](../../README.md#%EF%B8%8F-important-disclaimer).*

## Overview

Work-in-Progress (WIP) schedules are the heartbeat of construction financial management. They tell you how much revenue you've actually earned (regardless of billing), whether you're over or under-billed, and provide the data your bonding company needs.

This chapter covers WIP accounting, percentage-of-completion logic, and over/under billing mechanics.

> **QBO menus (December 2026):** the old **+ New** button is now **+ Create**, and Chart of Accounts, Projects, Expenses and Sales sit under **All apps**. Layouts vary by account; if a path below does not match your screen, use the search bar.

> **Plan note (December 2026):** QBO **Advanced** now includes a WIP over/under-billing report ([Intuit, August 2026](https://www.firmofthefuture.com/product-update/quickbooks-online-advanced-august-2026-updates/)). Simple Start, Essentials and Plus do not. Even with the report, you still supply the cost-to-complete estimate and should check that the journal entry was made.

---

## The Critical Question WIP Answers

> **"How much have I actually EARNED on each job?"**

This seems simple, but it's not:
- You might have billed $200,000 but only earned $150,000 (over-billed)
- You might have billed $100,000 but earned $150,000 (under-billed)
- Your bank balance doesn't tell you either

WIP schedules provide the true answer.

---

## Understanding Percentage of Completion (POC)

### The GAAP Foundation

> **ASC 606-10-25-27 (paraphrased)**: Revenue is recognized over time if the customer receives the benefit as the work is done, or the work creates or enhances an asset the customer controls, or the work creates an asset with no alternative use to the contractor who also has an enforceable right to payment for work done to date. Meeting any one of the three is enough.

**Translation for Contractors**: If you're building something for a customer and they're obligated to pay you as you go, you recognize revenue as you perform the work—not when you bill and not when you receive cash.

### The Two Methods of POC

#### Method 1: Cost-to-Cost (Most Common)

```
% Complete = Costs Incurred to Date ÷ Total Estimated Costs
```

**Example:**
- Total Estimated Cost: $800,000
- Costs Incurred to Date: $320,000
- **% Complete: $320,000 ÷ $800,000 = 40%**

**WHY Cost-to-Cost?**
- Costs are objective and measurable
- Auditable with invoices and time records
- Most accepted by sureties and CPAs

#### Method 2: Units of Work (Alternative)

```
% Complete = Units Completed ÷ Total Units
```

**Example (Road Construction):**
- Total Linear Feet: 10,000
- Feet Completed: 4,000
- **% Complete: 4,000 ÷ 10,000 = 40%**

**WHY Use Units of Work?**
- Some projects have measurable units (miles, linear feet, apartments)
- Can be more accurate for repetitive work
- May differ from cost % (if some units cost more than others)

> **Pick one measure per performance obligation** and apply it consistently. ASC 606 asks for the measure that best shows progress; it is not a free choice each month.

> **Uninstalled materials caution:** large third-party materials delivered but not yet installed can overstate cost-to-cost progress. When the ASC 606-10-55-21(b) conditions are met, take that cost out of the % complete calculation and recognize revenue on it equal to cost only. If the customer does not yet control the material, it is your inventory, not job cost.

### Calculating Earned Revenue

```
Earned Revenue = Contract Price × % Complete
```

**Full Example:**
```
Contract Price:        $1,000,000
Total Estimated Cost:    $800,000
Costs Incurred:          $320,000
Billings to Date:        $380,000

% Complete = $320,000 ÷ $800,000 = 40%
Earned Revenue = $1,000,000 × 40% = $400,000
Gross Profit Earned = $400,000 - $320,000 = $80,000
```

---

## Over/Under Billing: The Heart of WIP

### What is Over-Billing?

> **Over-Billing**: When you've billed more than you've earned based on percentage of completion.

**Calculation:**
```
Billings to Date > Earned Revenue = OVER-BILLED

Over-Billing Amount = Billings to Date - Earned Revenue
```

**Example:**
```
Earned Revenue:        $400,000
Billings to Date:      $450,000
Over-Billing:          $50,000 ← You've billed $50K more than you've earned
```

**WHY This Matters:**

1. **It's a Liability**: You owe the customer $50,000 worth of work
2. **Balance Sheet Impact**: Shows as "Billings in Excess of Costs" (liability)
3. **Cash Flow Positive**: You have the customer's money before doing the work
4. **Bonding Concern**: Heavy over-billing can indicate front-loading or cash problems

### What is Under-Billing?

> **Under-Billing**: When you've earned more than you've billed based on percentage of completion.

**Calculation:**
```
Earned Revenue > Billings to Date = UNDER-BILLED

Under-Billing Amount = Earned Revenue - Billings to Date
```

**Example:**
```
Earned Revenue:        $400,000
Billings to Date:      $350,000
Under-Billing:         $50,000 ← You've earned $50K more than you've billed
```

**WHY This Matters:**

1. **It's an Asset**: You have earned $50,000 not yet billed. It is worth that only if it can be billed and collected; an "underbilling" can also be a cost overrun or an unapproved change order in disguise
2. **Balance Sheet Impact**: Shows as "Costs in Excess of Billings" (asset)
3. **Cash Flow Negative**: You're financing the customer's project
4. **Collection Risk**: If you don't bill it, you may never collect it

### The Over/Under Billing Spectrum

```
                           Under-Billed                    Over-Billed
                                │                              │
    ────────────────────────────┼──────────────────────────────┼────────────────────────
                                │                              │
    ASSET (Good for net worth)  │                              │  LIABILITY
    BAD for cash flow           │   PERFECTLY BILLED           │  GOOD for cash flow
    Financing customer's job    │   (Rare!)                    │  Customer financing you
    Risk: May not collect       │                              │  Risk: Cash spent before the
    or may be hidden cost fade  │                              │  work it paid for is done
                                │                              │
```

### Balance Sheet Presentation

**Correct GAAP Presentation:**

```
BALANCE SHEET (Construction Company)

CURRENT ASSETS
  Cash                                    $xxx,xxx
  Accounts Receivable                     $xxx,xxx
  Costs in Excess of Billings            $xxx,xxx  ← Under-Billing
    (on uncompleted contracts)
  
CURRENT LIABILITIES
  Accounts Payable                        $xxx,xxx
  Billings in Excess of Costs            $xxx,xxx  ← Over-Billing
    (on uncompleted contracts)
```

**WHY Separate Lines?**
- Can't net over and under-billing from different jobs
- Each project's status must be analyzed separately
- Some jobs over-billed, some under-billed—both show on B/S

**ASC 606 labels and retainage:** Under-billings are part of **contract assets** and over-billings are **contract liabilities**; the traditional captions above are still allowed. Within *one* contract, everything nets to a single contract asset or liability, and that includes retainage that is still conditional on completion or acceptance. Retainage is a receivable only when nothing but the passage of time remains. See the [FASB staff paper on retainage (April 2025)](https://storage.fasb.org/FASB%20Staff%20Educational%20Paper%E2%80%94Topic%20606%E2%80%94Presentation%20and%20Disclosure%20of%20Retainage%20for%20Construction%20Contractors.pdf).

---

## Building a WIP Schedule: Step-by-Step

### WIP Schedule Components

Every WIP schedule contains these columns:

| Column | Source | Purpose |
|--------|--------|---------|
| **Contract Price** | Original contract + approved COs | Total revenue potential |
| **Est. Cost to Complete** | Fresh PM estimate of remaining work, **not** budget minus costs to date | Remaining cost forecast |
| **Total Est. Cost** | Costs to Date + Est. to Complete | Full project cost forecast |
| **Est. Gross Profit** | Contract - Total Est. Cost | Expected total profit |
| **Costs to Date** | QBO job cost reports | Actual costs incurred |
| **% Complete** | Costs to Date ÷ Total Est. Cost | Progress measure |
| **Earned Revenue** | Contract × % Complete | GAAP revenue |
| **Billings to Date** | Sum of invoices **before** retention is deducted (not the open customer balance) | Amounts invoiced |
| **Over/(Under) Billing** | Billings - Earned Revenue | Billing position |

> **Why "budget minus costs to date" is dangerous:** it forces total estimated cost to equal the original budget every month, so an overrun never shows until the money is gone.

### Step 1: Gather Data from QBO

**HOW to Extract Job Cost Data:**

1. Go to **Reports** → "Profit and Loss by Customer"
2. Set date range: From project start to current date
3. Filter to specific project
4. Export to Excel

**Data You Need:**
- Billings to Date: total of the project's invoices, before retention
- Total Cost of Goods Sold (Costs to Date), on the **accrual** basis

⚠️ Do not use Total Income as "billings" once you post WIP journal entries to Contract Revenue. Income then equals *earned* revenue, and the over/under billing would always come out near zero. Post WIP entries to a separate sub-account (for example, 40900 WIP Revenue Adjustment), or run an invoice-only report.

**HOW to Get Contract Values:**

Since QBO below Advanced doesn't have native contract tracking:
- Option A: Maintain contract register in Excel
- Option B: Create custom field in QBO for contract value
- Option C: Use Estimates as contracts (partial solution)
- Option D: On Advanced, use the project's budget and change order tools

### Step 2: Build the WIP Schedule in Excel

**HOW to Create a WIP Template:**

Create a spreadsheet with these columns (download template in Templates section):

```
┌──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│                                            WIP SCHEDULE - [DATE]                                                          │
├───────┬───────────────┬──────────┬─────────────┬──────────────┬───────────┬──────────┬─────────┬─────────┬────────────────┤
│ Job # │ Contract      │ Est Cost │ Total Est   │ Est Gross    │ Costs to  │ %        │ Earned  │ Billings│ Over/(Under)   │
│       │ Price         │ Complete │ Cost        │ Profit       │ Date      │ Complete │ Revenue │ to Date │ Billing        │
├───────┼───────────────┼──────────┼─────────────┼──────────────┼───────────┼──────────┼─────────┼─────────┼────────────────┤
│ A     │ $1,000,000    │ $480,000 │ $800,000    │ $200,000     │ $320,000  │ 40%      │ $400,000│ $380,000│ ($20,000)      │
│ B     │ $500,000      │ $200,000 │ $400,000    │ $100,000     │ $200,000  │ 50%      │ $250,000│ $280,000│ $30,000        │
│ C     │ $750,000      │ $450,000 │ $600,000    │ $150,000     │ $150,000  │ 25%      │ $187,500│ $150,000│ ($37,500)      │
├───────┼───────────────┼──────────┼─────────────┼──────────────┼───────────┼──────────┼─────────┼─────────┼────────────────┤
│ TOTAL │ $2,250,000    │$1,130,000│ $1,800,000  │ $450,000     │ $670,000  │ --       │ $837,500│ $810,000│ ($27,500)      │
└───────┴───────────────┴──────────┴─────────────┴──────────────┴───────────┴──────────┴─────────┴─────────┴────────────────┘

Summary:
  Total Under-Billing (Asset):     $57,500  [Jobs A + C]
  Total Over-Billing (Liability):  $30,000  [Job B]
  Net Under-Billing (Asset):       $27,500
```

### Step 3: Key Formulas

```excel
# Percentage Complete
=Costs_to_Date / Total_Est_Cost

# Earned Revenue
=Contract_Price * Percent_Complete

# Over/(Under) Billing
=Billings_to_Date - Earned_Revenue
  Positive = Over-Billed (liability)
  Negative = Under-Billed (asset)

# Estimated Gross Profit
=Contract_Price - Total_Est_Cost

# Gross Profit Earned
=Earned_Revenue - Costs_to_Date

# Provision for loss (only when Total_Est_Cost > Contract_Price)
=(Total_Est_Cost - Contract_Price) * (1 - Percent_Complete)
```

### When a Job Is Going to Lose Money

If total estimated cost exceeds the contract price, GAAP requires the **entire** expected loss to be recognized as soon as it is evident (ASC 605-35-25-45 to -47), not spread over the remaining work.

```
Contract price $500,000, total estimated cost $540,000, costs to date $324,000

% complete          = $324,000 ÷ $540,000            = 60%
Earned revenue      = $500,000 × 60%                 = $300,000
Loss already in P&L = $324,000 - $300,000            = $24,000
Total expected loss = $540,000 - $500,000            = $40,000
Provision needed    = $40,000 × (1 - 60%)            = $16,000

Dr  55950 Contract Loss Provision (COGS)     $16,000
  Cr  24600 Provision for Losses on Contracts          $16,000
```

Accrue only the $16,000 that has not already run through the income statement. Accruing the full $40,000 on top of the $24,000 would count it twice. Re-measure the provision every month and reduce it as the job finishes.

### Step 4: Reconcile to QBO

**CRITICAL**: Your WIP schedule must reconcile to QBO

**Reconciliation Checklist:**
- [ ] Total Costs to Date = Total COGS per QBO for active projects, from job start (leave out 55950 Contract Loss Provision)
- [ ] Total Billings to Date = Total AR + Retention Receivable + Collections for active projects
- [ ] Any differences are explained and documented

---

## Setting Up WIP Tracking in QBO

### Creating WIP Balance Sheet Accounts

**HOW:**

Go to **Settings ⚙️** → **Chart of Accounts** → **New**

| Account # | Name | Type | Detail Type | Description |
|-----------|------|------|-------------|-------------|
| 12500 | Costs in Excess of Billings | Other Current Assets | Other Current Assets | Under-billing on contracts |
| 24500 | Billings in Excess of Costs | Other Current Liabilities | Other Current Liabilities | Over-billing on contracts |
| 24600 | Provision for Losses on Contracts | Other Current Liabilities | Other Current Liabilities | Remaining expected loss on losing jobs |
| 40900 | WIP Revenue Adjustment | Income | Service/Fee Income | WIP entries only, so invoice revenue stays separate |
| 55950 | Contract Loss Provision | Cost of Goods Sold | Other Costs of Services - COS | Cost side of the loss provision |

Tag each journal line with the **project** instead of making a sub-account for each job; Plus is limited to 250 accounts.

### Monthly WIP Adjustment Journal Entry

At month-end, after completing your WIP schedule, you'll make an adjusting entry. Adjust the asset and the liability **separately**, each to its gross balance on the schedule. For the three-job schedule above, the ending balances are $57,500 in Costs in Excess and $30,000 in Billings in Excess, not one net $27,500.

The simplest reliable method: book the full gross balances at month-end dated the last day, then reverse that entry on the first day of the next month. The two scenarios below show the alternative, booking only the change.

**Scenario: Your WIP shows under-billing (the asset) increased from $20,000 to $27,500**

```
Date: [Month End]
Memo: WIP Adjustment per WIP Schedule dated [date]

Account                           Debit        Credit
─────────────────────────────────────────────────────
Costs in Excess of Billings      $7,500
  Contract Revenue                            $7,500
─────────────────────────────────────────────────────
To recognize revenue earned in excess of billings
```

**Scenario: Your WIP shows over-billing (the liability) increased from $10,000 to $30,000**

```
Date: [Month End]
Memo: WIP Adjustment per WIP Schedule dated [date]

Account                           Debit        Credit
─────────────────────────────────────────────────────
Contract Revenue                 $20,000
  Billings in Excess of Costs                $20,000
─────────────────────────────────────────────────────
To defer revenue billed but not yet earned
```

---

## The WHY Behind WIP: GAAP Deep Dive

### Revenue Recognition Principles

> **ASC 606-10-25-23 (paraphrased)**: Revenue is recognized when, or as, a performance obligation is satisfied, which happens when the customer obtains control of the promised good or service.

**For Construction:**
- The "asset" is the building/structure being constructed
- "Transfer" occurs as work is performed (on customer's property)
- Revenue is therefore usually recognized "over time" not "at a point in time." Work on property the customer does not control (for example, a spec home) usually fails the over-time tests

### Why Percentage-of-Completion, Not Completed Contract?

**Completed Contract Method:**
- Recognize ALL revenue and costs when project is 100% complete
- Results in extreme swings in reported income
- Not a method under ASC 606. A contract that fails the over-time tests is recognized at a point in time, which can look similar
- May still be available on the **tax** return for contractors that qualify (see below)

**Percentage-of-Completion Method:**
- Recognize revenue proportionally as work is performed
- Reports income as it is earned, as long as the estimates are good
- Required by GAAP when any of the over-time tests is met (ASC 606 calls it measuring progress)

**Visual Comparison:**

```
Project: $1,000,000 contract, $800,000 cost, 2-year duration

COMPLETED CONTRACT:
Year 1: Revenue $0, Cost $0, Profit $0
Year 2: Revenue $1M, Cost $800K, Profit $200K
(Wildly distorts year-over-year performance)

PERCENTAGE OF COMPLETION:
Year 1 (50% complete): Revenue $500K, Cost $400K, Profit $100K
Year 2 (100% complete): Revenue $500K, Cost $400K, Profit $100K
(Accurately reflects work performed each year)
```

### The Matching Principle in Action

> **GAAP Matching Principle**: Expenses should be recognized in the same period as the revenues they help generate.

**WIP ensures matching:**
- Revenue recognized = Work performed
- Costs recognized = Costs of work performed
- Over/under billing adjustment maintains proper matching

---

## WIP Reports for Bonding Companies

### Why Sureties Want WIP Schedules

Your bonding company provides payment and performance bonds. They're guaranteeing your work.

**They Need to Know:**
1. **Are jobs profitable?** (Est. Gross Profit column)
2. **Are cost estimates reliable?** (Actual vs. Estimated)
3. **Is cash flow healthy?** (Over/under billing pattern)
4. **Any trouble jobs?** (Negative gross profit jobs)

### Standard Surety WIP Format

Most bonding companies want this format:

```
┌─────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│                                    SCHEDULE OF CONTRACTS IN PROGRESS                                                            │
│                                        As of [Date]                                                                             │
├─────────┬──────────┬──────────────────┬─────────────┬──────────────┬─────────────┬───────────┬──────────┬─────────┬────────────┤
│ Job     │ Contract │ Original         │ Approved    │ Revised      │ Total       │ Est. Cost │ Total    │ Billings│ Over/(Under)│
│ Name    │ Date     │ Contract         │ Change      │ Contract     │ Est.        │ to        │ Est.     │ to      │ Billing     │
│         │          │ Amount           │ Orders      │ Amount       │ Cost        │ Complete  │ G.P.     │ Date    │             │
├─────────┼──────────┼──────────────────┼─────────────┼──────────────┼─────────────┼───────────┼──────────┼─────────┼────────────┤
│Smith    │ 1/15/24  │ $950,000         │ $50,000     │ $1,000,000   │ $800,000    │ $480,000  │ $200,000 │ $380,000│ ($20,000)   │
│ABC Corp │ 2/1/24   │ $500,000         │ $0          │ $500,000     │ $400,000    │ $200,000  │ $100,000 │ $280,000│ $30,000     │
│Johnson  │ 3/10/24  │ $750,000         │ $0          │ $750,000     │ $600,000    │ $450,000  │ $150,000 │ $150,000│ ($37,500)   │
├─────────┴──────────┴──────────────────┴─────────────┴──────────────┴─────────────┴───────────┴──────────┴─────────┴────────────┤
│ TOTALS              $2,200,000         $50,000       $2,250,000    $1,800,000   $1,130,000   $450,000  $810,000   ($27,500)    │
└─────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┘

FADE SCHEDULE (Jobs completed in past 12 months):
┌─────────┬──────────┬──────────────────┬──────────────┬────────────┐
│ Job     │ Contract │ Original Est.    │ Actual       │ Variance   │
│ Name    │ Date     │ Gross Profit     │ Gross Profit │            │
├─────────┼──────────┼──────────────────┼──────────────┼────────────┤
│ Prior 1 │ 6/15/23  │ $80,000          │ $75,000      │ ($5,000)   │
│ Prior 2 │ 8/1/23   │ $45,000          │ $52,000      │ $7,000     │
└─────────┴──────────┴──────────────────┴──────────────┴────────────┘
```

**WHY the Fade Schedule:**
Sureties want to know if your estimates are reliable. The fade schedule shows how your actual profits compared to estimates on completed jobs.

### Red Flags Sureties Watch For

| Red Flag | What It Means | Your Action |
|----------|---------------|-------------|
| Heavy over-billing across all jobs | Cash flow problems, front-loading | Investigate billing timing |
| Negative gross profit on any job | Losing money, poor estimating | Explain circumstances |
| Costs exceeding estimates frequently | Estimating problems | Review estimating process |
| Large under-billing | Financing customers, collection issues | Bill more frequently |
| Incomplete data | Poor financial systems | Clean up records |

---

## Practical WIP Workflow

### Monthly WIP Process

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                      MONTHLY WIP PROCESS                                     │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Week 1: Data Gathering                                                      │
│  ┌────────────────────────────────────────────────────────────────────────┐ │
│  │ 1. Close books for prior month (complete AP/AR entry)                  │ │
│  │ 2. Run P&L by Customer report from QBO                                 │ │
│  │ 3. Update contract values in WIP spreadsheet                           │ │
│  │ 4. Meet with PMs to update cost-to-complete estimates                  │ │
│  └────────────────────────────────────────────────────────────────────────┘ │
│                          │                                                   │
│                          ▼                                                   │
│  Week 2: WIP Preparation                                                     │
│  ┌────────────────────────────────────────────────────────────────────────┐ │
│  │ 5. Populate WIP schedule with current data                             │ │
│  │ 6. Calculate % complete for each job                                   │ │
│  │ 7. Calculate earned revenue per job                                    │ │
│  │ 8. Determine over/under billing per job                                │ │
│  └────────────────────────────────────────────────────────────────────────┘ │
│                          │                                                   │
│                          ▼                                                   │
│  Week 2: Analysis & Adjustment                                               │
│  ┌────────────────────────────────────────────────────────────────────────┐ │
│  │ 9. Review for reasonableness                                           │ │
│  │ 10. Calculate WIP adjustment needed                                    │ │
│  │ 11. Post WIP journal entry in QBO                                      │ │
│  │ 12. Verify B/S shows correct CIE/BIE balances                          │ │
│  └────────────────────────────────────────────────────────────────────────┘ │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### The Cost-to-Complete Meeting

**WHY This Meeting Is Critical:**

Your WIP is only as good as your cost-to-complete estimate. If PMs don't update estimates:
- Percentage complete will be wrong
- Earned revenue will be wrong
- Over/under billing will be wrong
- Financial statements will be misleading

**Meeting Agenda:**

1. **For each active project:**
   - Review costs incurred to date
   - Discuss remaining work scope
   - Update estimated cost to complete
   - Identify any problem areas
   - Document change orders pending approval

2. **Questions to ask:**
   - "What's left to do on this job?"
   - "Any surprises we haven't captured in costs?"
   - "Is the original estimate still valid?"
   - "Any change orders we need to account for?"

---

## Common WIP Mistakes

### Mistake 1: Stale Estimates

**Problem**: Cost-to-complete not updated monthly
**Impact**: % complete is wrong, earned revenue is wrong
**Solution**: Monthly PM review meetings (non-negotiable)

### Mistake 2: Ignoring Change Orders

**Problem**: Contract price not updated for approved COs
**Impact**: Earned revenue understated
**Solution**: Add approved COs to contract price, and their cost to total estimated cost, immediately. For unapproved or unpriced changes, see [Change Orders](./08-change-orders.md)

### Mistake 3: Including Completed Jobs

**Problem**: Finished jobs on WIP schedule
**Impact**: Distorts over/under billing totals
**Solution**: Move completed jobs to Fade schedule

### Mistake 4: Not Reconciling to QBO

**Problem**: WIP costs don't match QBO
**Impact**: Two sets of books, audit nightmare
**Solution**: Monthly reconciliation process

### Mistake 5: One-Sided WIP Entries

**Problem**: Adjusting CIE without affecting revenue (or vice versa)
**Impact**: Out-of-balance entries, incorrect financials
**Solution**: Every WIP entry has two sides

---

## WIP and Taxes: Important Note

### Book vs. Tax Treatment

Your WIP represents **GAAP (book) accounting**. Tax treatment may differ:

| Method | GAAP | Tax (Small Contractor) | Tax (Large Contractor) |
|--------|------|------------------------|------------------------|
| Revenue Recognition | % Completion | Completed Contract OK | % Completion Required |
| Who qualifies (tax years beginning in 2026) | All contracts | Average receipts of $32M or less **and** contract expected to finish within 2 years | Average receipts above $32M, unless a home or residential construction exception applies |
| Over-billing | Deferred (liability) | Depends on method | Deferred |
| Under-billing | Accrued (asset) | Depends on method | Accrued |

The receipts test averages the **three tax years before** the current year, with related entities combined. The limit is $31M for 2025, **$32M for 2026** ([Rev. Proc. 2025-32](https://www.irs.gov/pub/irs-drop/rp-25-32.pdf)) and $33M for 2027 ([Rev. Proc. 2026-35](https://www.irs.gov/pub/irs-drop/rp-26-35.pdf)). Home construction contracts, and residential construction contracts entered into in tax years beginning after July 4, 2025, are not required to use percentage of completion at any size; for those residential contracts the small-contractor window is 3 years rather than 2 ([IRC §460](https://www.law.cornell.edu/uscode/text/26/460), [Rev. Proc. 2026-32](https://www.irs.gov/pub/irs-drop/rp-26-32.pdf)). Changing methods needs IRS consent, so talk to your CPA first.

**WHY This Matters:**
- You may have two sets of revenue numbers (book vs. tax)
- Your CPA handles the tax reconciliation
- Your WIP schedule is still needed for GAAP statements

---

## See It on One Job

The [worked example](./12-worked-example.md) follows a single job through three month-ends: every invoice, bill, WIP entry and balance, tied out. The [WIP calculator](../../templates/wip-schedule-calculator.csv) has these formulas already built.

---

## Next Steps

Now that you understand WIP and earned revenue, the next logical step is **billing** that earned revenue. In [Progress Billing & Applications for Payment](./05-progress-billing.md), you'll learn:
- Creating progress billing invoices
- AIA G702/G703 forms
- Schedule of Values
- Billing to match earned revenue

---

*[← Previous: Job Costing Setup](./03-job-costing-setup.md) | [Next: Progress Billing →](./05-progress-billing.md)*
