# Worked Example: One Job from Contract to Closeout

*Educational only, provided "as is." Not professional advice. See the [full disclaimer](../../README.md#%EF%B8%8F-important-disclaimer).*

## Overview

The other chapters explain each piece separately. This one follows a single small job through every step (cost, billing, retention, change order, WIP entry, closeout) so you can see how the numbers connect. The company, customer and amounts are made up.

Work through it with a calculator, or load the [WIP calculator](../../templates/wip-schedule-calculator.csv). If you can reproduce every balance here, you can close your own jobs.

> Account numbers follow [Chart of Accounts Template 1](../templates/09-chart-of-accounts.md). Sales tax is left out; see [Sales & Use Tax](../compliance/01-sales-use-tax.md).

---

## The Job

| Term | Detail |
|------|--------|
| Job | 2026-014 Dental Office build-out (one QBO **project**) |
| Contract | $200,000 lump sum |
| Original estimated cost | $160,000 (estimated gross profit $40,000, 20%) |
| Schedule | September to November 2026, closeout in December |
| Retention | 10% held by the owner; you hold 10% from subcontractors. Many states cap the rate, so check yours |
| Change order #1 | Approved in October: +$20,000 price, +$15,000 estimated cost |
| Method | Over time, cost-to-cost, because the work improves space the customer controls |

**Payment pattern used here:** the owner pays each invoice the following month. You pay suppliers and subs the following month. Payroll, permits and other costs are paid in the month incurred. Owned-equipment charges are internal, so no cash moves.

---

## Step 1: Record the Costs

| Cost | Account | September | October | November | Total |
|------|---------|-----------|---------|----------|-------|
| Labor with burden | 50000 | $12,000 | $18,000 | $16,000 | $46,000 |
| Materials | 51000 | $20,000 | $17,000 | $13,000 | $50,000 |
| Subcontractors (full amount) | 52000 | $15,000 | $30,000 | $32,000 | $77,000 |
| Owned equipment | 54100 | $1,000 | $1,500 | $1,500 | $4,000 |
| Permits and other | 55000 | $2,000 | $500 | $500 | $3,000 |
| **Total** | | **$50,000** | **$67,000** | **$63,000** | **$180,000** |

September's subcontractor bill in QBO (**+ Create → Bill**, project on both lines):

```
Dr  52000 Subcontractors           $15,000
  Cr  20200 Retention Payable               $1,500
  Cr  20000 Accounts Payable               $13,500
```

September's equipment charge (**+ Create → Journal entry**, project on the debit line only):

```
Dr  54100 Equipment - Owned Charges         $1,000
  Cr  62900 Equipment Costs Applied to Jobs          $1,000
```

**Check:** job cost uses the full $15,000 sub bill, not the $13,500 you will pay now. Retention delays payment; it does not reduce cost.

---

## Step 2: Bill the Owner

| Invoice date | Base contract (40000) | Change order (40600) | Gross billed | Retention 10% | Invoice total |
|--------------|----------------------|----------------------|--------------|---------------|---------------|
| Sept 30 | $70,000 | - | $70,000 | $7,000 | $63,000 |
| Oct 31 | $53,000 | $12,000 | $65,000 | $6,500 | $58,500 |
| Nov 30 | $77,000 | $8,000 | $85,000 | $8,500 | $76,500 |
| **Total** | **$200,000** | **$20,000** | **$220,000** | **$22,000** | **$198,000** |

September's invoice posts:

```
Dr  11000 Accounts Receivable      $63,000
Dr  11200 Retention Receivable      $7,000
  Cr  40000 Contract Revenue               $70,000
```

At this point QBO shows $70,000 of revenue. That is what you **billed**, not what you earned. The next step fixes it.

---

## Step 3: Calculate the WIP Each Month

In October the change order is approved, **and** the project manager reports that drywall is running $5,000 over. The new estimated total cost is $160,000 + $15,000 + $5,000 = $180,000.

| | Sept 30 | Oct 31 | Nov 30 |
|---|---------|--------|--------|
| A. Contract price, with approved change orders | $200,000 | $220,000 | $220,000 |
| B. Estimated total cost | $160,000 | $180,000 | $180,000 |
| C. Cost to date | $50,000 | $117,000 | $180,000 |
| D. % complete (C ÷ B) | 31.25% | 65.00% | 100.00% |
| E. Earned revenue to date (A × D) | $62,500 | $143,000 | $220,000 |
| F. Gross billed to date | $70,000 | $135,000 | $220,000 |
| G. Over/(under) billing (F - E) | $7,500 over | ($8,000) under | $0 |
| H. Gross profit to date (E - C) | $12,500 | $26,000 | $40,000 |

**Check:** gross profit to date should equal % complete × estimated gross profit. October: 65% × ($220,000 - $180,000) = $26,000.

---

## Step 4: Book the WIP Entry

Book only the **change** in each balance. Post the revenue side to 40900 WIP Revenue Adjustment so your billing totals stay clean.

```
September 30   (over-billing goes from $0 to $7,500)
Dr  40900 WIP Revenue Adjustment            $7,500
  Cr  24500 Billings in Excess of Costs               $7,500

October 31     (over-billing drops to $0; under-billing goes from $0 to $8,000)
Dr  24500 Billings in Excess of Costs       $7,500
Dr  12500 Costs in Excess of Billings       $8,000
  Cr  40900 WIP Revenue Adjustment                   $15,500

November 30    (under-billing drops to $0)
Dr  40900 WIP Revenue Adjustment            $8,000
  Cr  12500 Costs in Excess of Billings               $8,000
```

After the entries, each month's income statement for the job reads:

| | September | October | November | Total |
|---|-----------|---------|----------|-------|
| Billed (40000 + 40600) | $70,000 | $65,000 | $85,000 | $220,000 |
| WIP adjustment (40900) | ($7,500) | $15,500 | ($8,000) | $0 |
| **Earned revenue** | **$62,500** | **$80,500** | **$77,000** | **$220,000** |
| Job cost | $50,000 | $67,000 | $63,000 | $180,000 |
| **Gross profit** | **$12,500** | **$13,500** | **$14,000** | **$40,000** |

Without the WIP entries, October would have shown a $2,000 loss ($65,000 - $67,000) and November a $22,000 profit. The job did neither.

---

## Step 5: Follow the Cash

| | September | October | November | December |
|---|-----------|---------|----------|----------|
| Received from owner | - | $63,000 | $58,500 | $98,500 |
| Suppliers (last month's bills) | - | ($20,000) | ($17,000) | ($13,000) |
| Subs, net of retention | - | ($13,500) | ($27,000) | ($28,800) |
| Sub retention released | - | - | - | ($7,700) |
| Payroll, permits, other | ($14,000) | ($18,500) | ($16,500) | - |
| **Net cash for the month** | **($14,000)** | **$11,000** | **($2,000)** | **$49,000** |
| **Cumulative cash** | **($14,000)** | **($3,000)** | **($5,000)** | **$44,000** |

This job earned a steady profit and was still **cash-negative through November**. That gap is why you need a [cash forecast](./10-cash-flow-forecasting.md) as well as a WIP schedule.

December's $98,500 is the November invoice ($76,500) plus retention ($22,000). Final cash of $44,000 is $4,000 more than the $40,000 profit because the equipment charges used no cash here; the company paid those equipment costs in overhead.

---

## Step 6: Close Out the Job

In December the punch list is complete and the owner accepts the work.

```
Bill the retention
Dr  11000 Accounts Receivable      $22,000
  Cr  11200 Retention Receivable           $22,000

Collect the November invoice and the retention
Dr  10000 Checking                 $98,500
  Cr  11000 Accounts Receivable            $98,500

Move sub retention to accounts payable, then pay it
Dr  20200 Retention Payable         $7,700
  Cr  20000 Accounts Payable                $7,700
Dr  20000 Accounts Payable          $7,700
  Cr  10000 Checking                        $7,700
```

Do not wait for the owner's money if your contract or state law sets an earlier date for paying subs. See [Retention Tracking](./06-retention-tracking.md#releasing-retention-to-subcontractors).

---

## Step 7: Tie It Out

These are the job's own balances in QBO at each month-end. Credits are in parentheses, and every column adds to zero.

| Account | Sept 30 | Oct 31 | Nov 30 | Dec 31 |
|---------|---------|--------|--------|--------|
| 10000 Cash (cumulative, this job) | ($14,000) | ($3,000) | ($5,000) | $44,000 |
| 11000 Accounts Receivable | $63,000 | $58,500 | $76,500 | $0 |
| 11200 Retention Receivable | $7,000 | $13,500 | $22,000 | $0 |
| 12500 Costs in Excess of Billings | $0 | $8,000 | $0 | $0 |
| 20000 Accounts Payable | ($33,500) | ($44,000) | ($41,800) | $0 |
| 20200 Retention Payable | ($1,500) | ($4,500) | ($7,700) | $0 |
| 24500 Billings in Excess of Costs | ($7,500) | $0 | $0 | $0 |
| 62900 Equipment Costs Applied | ($1,000) | ($2,500) | ($4,000) | ($4,000) |
| 40000 + 40600 Billed revenue | ($70,000) | ($135,000) | ($220,000) | ($220,000) |
| 40900 WIP Revenue Adjustment | $7,500 | ($8,000) | $0 | $0 |
| 5XXXX Job costs | $50,000 | $117,000 | $180,000 | $180,000 |
| **Total** | **$0** | **$0** | **$0** | **$0** |

Four checks to run on every real job, every month:

1. **Cost to date** on the WIP = the project's cost in QBO, all dates.
2. **Gross billed to date** on the WIP = invoices before retention. October: cash collected $63,000 + A/R $58,500 + retention $13,500 = $135,000.
3. **Accounts 12500 and 24500** = the total under-billings and over-billings on the WIP, each on its own line. Do not net one job against another.
4. **Retention accounts** = your retention log by project and by sub.

**For GAAP statements:** retention that still depends on finishing the work or having it accepted is part of the job's net contract asset or liability, not a receivable. At September 30, $7,000 of conditional retention and $7,500 of over-billing would be shown as a net contract **liability of $500**. At October 31, $13,500 plus $8,000 would be a net contract **asset of $21,500**. Your CPA normally makes this reclassification. See the [FASB staff paper on retainage](https://storage.fasb.org/FASB%20Staff%20Educational%20Paper%E2%80%94Topic%20606%E2%80%94Presentation%20and%20Disclosure%20of%20Retainage%20for%20Construction%20Contractors.pdf).

---

## What Goes Wrong

The same October data, with one mistake each time:

| Mistake | What the WIP shows | Effect |
|---------|--------------------|--------|
| The $5,000 overrun is not reported (estimated cost left at $175,000) | 66.86% complete, earned revenue $147,086 | Revenue and profit overstated by $4,086, then given back in November. This is **profit fade** |
| Billings entered net of retention ($121,500) | Under-billed $21,500 instead of $8,000 | Asset and revenue overstated by $13,500 |
| Change order left out of the price but its costs and estimate left in | 65% × $200,000 = $130,000 earned | Revenue understated by $13,000, and the job looks over-billed by $5,000 |
| October's sub bill ($30,000) entered in November | $87,000 ÷ $180,000 = 48.33% complete, earned revenue $106,333 | Revenue understated by $36,667, and the job looks over-billed by $28,667 |

The WIP is only as good as the estimate to complete. Get a fresh number from the project manager every month and write down why it changed.

---

## Try It

It is October 31, and the project manager says total cost will be **$230,000**, not $180,000. Cost to date is still $117,000. What do you book?

<details>
<summary>Answer</summary>

```
% complete             = $117,000 ÷ $230,000            = 50.87%
Earned revenue         = $220,000 × 50.87%              = $111,913 (unrounded %)
Loss already recorded  = $117,000 - $111,913            = $5,087
Total expected loss    = $230,000 - $220,000            = $10,000
Provision needed       = $10,000 × (1 - 50.87%)         = $4,913

Over-billing           = $135,000 - $111,913            = $23,087

WIP entry (September over-billing was $7,500):
Dr  40900 WIP Revenue Adjustment           $15,587
  Cr  24500 Billings in Excess of Costs             $15,587

Loss provision:
Dr  55950 Contract Loss Provision           $4,913
  Cr  24600 Provision for Losses on Contracts        $4,913
```

The job's cumulative result is now the full $10,000 loss ($5,087 + $4,913), even though it is only half done. See [When a Job Is Going to Lose Money](./04-wip-schedules.md#when-a-job-is-going-to-lose-money).

</details>

---

*[← Previous: Budget vs. Actual Reporting](./11-budget-vs-actual.md) | [Next: Month-End Close Checklist →](../checklists/11-month-end-close.md)*
