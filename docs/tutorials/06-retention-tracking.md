# Retention Tracking in QuickBooks Online

*Educational only, provided "as is." Not professional advice. See the [full disclaimer](../../README.md#%EF%B8%8F-important-disclaimer).*

## Overview

Retention (also called retainage) is a percentage of each payment withheld by the customer until project completion. Tracking retention properly is critical because:
- It represents money billed but not yet collectible
- It affects your true accounts receivable balance  
- It impacts bonding capacity calculations
- It requires careful timing on both AR and AP sides

This chapter provides a system for tracking retention in QBO.

> **QBO menus (December 2026):** the old **+ New** button is now **+ Create**, and Chart of Accounts, Projects, Expenses and Sales sit under **All apps**. Layouts vary by account; if a path below does not match your screen, use the search bar.

> **As of December 2026**, no QBO plan tracks retention natively. Intuit has retainage tracking in beta in Intuit Enterprise Suite only. The method below is a manual workaround that has been used for years.

---

## Understanding Retention

### What is Retention?

> **Definition**: Retention is a contractually agreed-upon percentage (typically 5-10%) of each progress payment withheld by the payer until certain conditions are met (usually substantial completion and punch list resolution).

**Check the law for each job.** Many states cap the percentage, set release deadlines, or limit what you may hold from subs. Examples:

| Job | Rule |
|-----|------|
| California private work, contracts from January 1, 2026 | Generally capped at 5%, at all tiers ([SB 61 summary](https://constructioncoverage.com/glossary/retainage)) |
| Texas public works (non-TxDOT-highway) | 10% if the contract is under $5M, 5% at $5M or more ([Gov't Code §2252.032](https://codes.findlaw.com/tx/government-code/gov-t-sect-2252-032/)) |
| TxDOT highway contracts | TxDOT withholds none from the prime; a sub's retainage is due within 10 days after its work is satisfactorily complete ([2024 Item 9](https://www.txdot.gov/content/dam/docs/specifications/2024/spec-book-0924.pdf)) |

### WHY Retention Exists

**Owner's Perspective:**
- Ensures contractor completes punch list items
- Provides financial leverage for warranty issues
- Protects against contractor abandonment

**Contractor's Perspective:**
- Represents earned but uncollected revenue
- Creates cash flow timing challenges
- Must be tracked for accurate AR aging

### Retention Flows Both Ways

As a contractor, you have:
1. **Retention Receivable (AR)**: Money your customers owe you
2. **Retention Payable (AP)**: Money you owe your subcontractors

```
OWNER
  │
  │ Pays 90% of your invoice
  │ Holds 10% retention
  ▼
YOU (General Contractor)
  │
  │ Pay 90% of sub invoices
  │ Hold 10% retention
  ▼
SUBCONTRACTOR
```

---

## Setting Up Retention Accounts in QBO

⚠️ **Do not set these up as A/R or A/P type accounts.** QBO will not save a transaction that uses more than one A/R or A/P account ([Intuit](https://quickbooks.intuit.com/learn-support/en-us/help-article/accounts-receivable/warning-cannot-use-one-ar-ap-account-transaction/L7xqDWcmE_US_en_US)). An invoice already uses Accounts Receivable, and a bill already uses Accounts Payable, so a retention line pointing to a second A/R or A/P account fails.

### Create Retention Receivable Account

**HOW:**
1. Go to **All apps** → **Accounting** → **Chart of Accounts** (or **Settings ⚙️** → **Chart of Accounts**)
2. Click **New**
3. Fill in:
   - **Account Type**: Other Current Assets
   - **Detail Type**: Retainage (or Other Current Assets)
   - **Name**: Retention Receivable
   - **Number**: 11200 (or follow your numbering)
4. Save

**WHY a Separate Account:**
Standard Accounts Receivable then shows only what the customer owes now. Retention Receivable segregates the withheld portion, giving you:
- Clear visibility of retention outstanding
- Accurate aging of billable AR vs. retention
- Proper reporting for bonding purposes

### Create Retention Payable Account

**HOW:**
1. Go to **All apps** → **Accounting** → **Chart of Accounts**
2. Click **New**
3. Fill in:
   - **Account Type**: Other Current Liabilities
   - **Detail Type**: Other Current Liabilities
   - **Name**: Retention Payable
   - **Number**: 20200 (or follow your numbering)
4. Save

**WHY a Separate Account:**
Same reasoning as the receivable side: it segregates retention owed to subs from regular AP.

### Alternative: Use Sub-Accounts

Retention cannot be a sub-account of Accounts Receivable or Accounts Payable, because a sub-account takes its parent's type. If you want detail, put sub-accounts under the retention account itself, but tagging each line with the project usually does the job without extra accounts:

```
11000 Accounts Receivable          (A/R type)
11200 Retention Receivable         (Other Current Assets type)

20000 Accounts Payable             (A/P type)
20200 Retention Payable            (Other Current Liabilities type)
```

**Trade-off**: The A/R and A/P aging reports will not include retention. Use the retention reports below.

**Cash-basis caution**: On cash-basis reports, mapping retention to an asset can make QBO show the whole invoice as income before retention is collected. If you report or file on the cash basis, have your CPA review the setup.

---

## Creating Retention Products/Services

### Retention Receivable Service Item

**HOW:**
1. Go to **Settings ⚙️** → **Products and Services**
2. Click **New** → **Service**
3. Fill in:
   - **Name**: Retention Withheld
   - **Description**: Contract retention withheld per terms
   - Check "I sell this product/service to my customers"
   - **Income Account**: Select your Retention Receivable account
   - Leave rate blank
4. Save

### Retention Payable Service Item

**HOW:**
1. Go to **Settings ⚙️** → **Products and Services**
2. Click **New** → **Service**  
3. Fill in:
   - **Name**: Subcontractor Retention
   - **Description**: Retention withheld from subcontractor
   - Check "I purchase this product/service from a vendor"
   - **Expense Account**: Select your Retention Payable account. If it is not offered, skip the item and enter the account directly in the bill's **Category details** section
   - Leave rate blank
4. Save

---

## Recording Retention on Customer Invoices

### Method 1: Negative Line Item (Recommended)

This method shows the full invoice amount and then deducts retention.

**HOW to Invoice with Retention:**

1. Create invoice for total work completed
2. Add all SOV line items at their current period values
3. Add final line item:
   - **Product/Service**: Retention Withheld
   - **Amount**: NEGATIVE (e.g., -$10,000)
   - **Note**: "10% retention per contract"
4. Save

**Example Invoice:**
```
┌─────────────────────────────────────────────────────────────────────┐
│ INVOICE #1003                                                       │
│ Customer: ABC Development - Office Project                          │
│ Date: February 29, 2024                                             │
├─────────────────────────────────────────────────────────────────────┤
│ Progress Billing #3 - February 2024                                 │
├─────────────────────────────────────────────────────────────────────┤
│ PRODUCT/SERVICE              │ AMOUNT                               │
│ ─────────────────────────────┼─────────────────────────────────────│
│ General Conditions           │ $15,000.00                           │
│ Structural Steel             │ $45,000.00                           │
│ Exterior Framing             │ $25,000.00                           │
│ Interior Framing             │ $15,000.00                           │
│ ─────────────────────────────┼─────────────────────────────────────│
│ SUBTOTAL                     │ $100,000.00                          │
│ Retention Withheld (10%)     │ ($10,000.00)                         │
│ ─────────────────────────────┼─────────────────────────────────────│
│ AMOUNT DUE                   │ $90,000.00                           │
└─────────────────────────────────────────────────────────────────────┘
```

**What This Creates in QBO:**
- Debit: Accounts Receivable $90,000
- Debit: Retention Receivable $10,000
- Credit: Contract Revenue $100,000

**WHY This Method Works:**
- Customer sees full value of work completed
- Invoice amount matches what they'll actually pay
- Retention automatically tracked in a separate asset account
- Billings are recorded at the full $100,000. Billings are not GAAP revenue by themselves; the monthly [WIP adjustment](./04-wip-schedules.md) corrects to earned revenue

### Method 2: Separate Retention Invoice

Some prefer completely separate tracking:

1. Invoice #1003A: Main invoice for $90,000 (net of retention)
2. Invoice #1003B: Retention invoice for $10,000 (due at completion)

**Pros**: Very clear separation
**Cons**: More invoices to manage, can confuse customers, and invoice 1003B sits in regular A/R and distorts your aging. Use one method, never both

---

## Recording Retention on Subcontractor Bills

### When Receiving a Sub's Invoice

**HOW to Record Bill with Retention:**

1. Go to **+ Create** → **Bill**
2. Fill in vendor, date, etc.
3. In **Item details** section:
   - **Product/Service**: Sub - [Trade] (e.g., Sub - Electrical)
   - **Amount**: Full invoice amount (e.g., $50,000)
   - **Customer**: Assign to project
4. Add second line:
   - **Product/Service**: Subcontractor Retention
   - **Amount**: NEGATIVE (e.g., -$5,000)
5. Save

**Example Bill Entry:**
```
┌─────────────────────────────────────────────────────────────────────┐
│ BILL                                                                │
│ Vendor: Smith Electrical Inc.                                       │
│ Date: February 28, 2024                                             │
│ Bill #: SE-2024-015                                                 │
├─────────────────────────────────────────────────────────────────────┤
│ PRODUCT/SERVICE              │ AMOUNT      │ CUSTOMER                │
│ ─────────────────────────────┼─────────────┼────────────────────────│
│ Sub - Electrical             │ $50,000.00  │ ABC Office Project      │
│ Subcontractor Retention -10% │ ($5,000.00) │ ABC Office Project      │
│ ─────────────────────────────┼─────────────┼────────────────────────│
│ AMOUNT DUE                   │ $45,000.00  │                         │
└─────────────────────────────────────────────────────────────────────┘
```

**What This Creates in QBO:**
- Debit: Subcontractor Expense $50,000
- Credit: Accounts Payable $45,000
- Credit: Retention Payable $5,000

---

## Tracking Retention by Project

### WHY Project-Level Retention Tracking Matters

At project completion, you need to know:
- Exactly how much retention is due from this customer
- Exactly how much retention you owe to each sub on this project

### Report: Retention Receivable by Project

**HOW to Create:**

1. Go to **Reports** → **Balance Sheet Detail**
2. Filter: Account = Retention Receivable; set the dates to **All Dates**
3. Group by: Customer
4. This shows retention outstanding by customer/project

**Alternative: Custom Report**
1. Go to **Reports** → **Transaction List by Customer**
2. Filter: Account = Retention Receivable
3. This provides transaction-level detail

### Report: Retention Payable by Project

**HOW to Create:**

1. Go to **Reports** → **Transaction Detail by Account**
2. Filter: Account = Retention Payable; set the dates to **All Dates**
3. Group by: Vendor (and filter by project if needed)
4. The balance for each vendor is the retention you owe. The A/P Aging report will **not** show it, because the account is not A/P type

**WHY Transaction-Level Detail Matters:**
At completion, you'll release retention by vendor/project. Having clear records prevents:
- Releasing wrong amount
- Missing vendors
- Double payments

---

## Billing for Retention Release

### When to Bill Retention

Retention is typically released upon:
- Substantial completion
- Punch list completion
- Final inspection approval
- Lien waiver submission
- Owner/architect certification

### HOW to Bill for Retention Release

**Step 1: Verify Retention Amount**
Run retention receivable report for the project to confirm balance.

**Step 2: Create Retention Release Invoice**

1. Go to **+ Create** → **Invoice**
2. Select Customer/Project
3. Add line item:
   - **Product/Service**: Retention Release (create if needed)
   - **Description**: "Release of retention per contract completion"
   - **Amount**: Full retention balance
4. Save

**IMPORTANT: Income Account Setup**
Create "Retention Release" product with same income account as "Retention Withheld" but use the POSITIVE amount. This debits AR and credits Retention Receivable.

**Alternative Method: Journal Entry**

If the retention product setup is confusing, use a journal entry:

```
Date: [Project completion date]
Memo: Retention release - ABC Office Project

Account                        Debit        Credit
────────────────────────────────────────────────────
Accounts Receivable           $25,000
  Retention Receivable                     $25,000
────────────────────────────────────────────────────
To reclassify retention to standard A/R upon project completion
```

Enter the customer/project on both lines. This entry **replaces** the release invoice. Do not also create an invoice in QBO, or you will record the $25,000 twice. Send the customer a statement or the final pay application instead.

---

## Releasing Retention to Subcontractors

### When to Release Sub Retention

You typically release sub retention when:
- You receive your retention from owner, **if** your subcontract says so and state law allows it
- Sub completes all punch list items
- Sub provides final lien waiver
- Warranty period begins (varies by contract)

⚠️ Prompt-payment laws may require release on a fixed clock whether or not the owner has paid you. On federal-aid (USDOT) work, retainage must reach the sub within 30 days after its work is satisfactorily completed ([49 CFR 26.29](https://www.ecfr.gov/current/title-49/subtitle-A/part-26/subpart-B/section-26.29)); some states are shorter.

### HOW to Release Sub Retention

**Step 1: Verify Retention Owed**
Run retention payable report for the project by vendor.

**Step 2: Create Retention Release Bill**

1. Go to **+ Create** → **Bill**
2. Select Vendor (subcontractor)
3. Add line item:
   - **Product/Service**: Create "Retention Release - Sub"
   - **Description**: "Release of retention per subcontract completion"
   - **Amount**: Full retention balance
   - **Account**: Retention Payable (to reduce the liability)
4. Save and pay normally

**Alternative: Journal Entry to Reclassify**

```
Date: [Retention release date]
Memo: Retention release to Smith Electrical - ABC Project

Account                        Debit        Credit
────────────────────────────────────────────────────
Retention Payable             $5,000
  Accounts Payable                         $5,000
────────────────────────────────────────────────────
To reclassify retention to standard A/P for payment
```

---

## Retention Matching: The Cash Flow Reality

### The Timing Problem

```
Timeline:
───────────────────────────────────────────────────────────────────────────
Month 1    Month 2    Month 3    Month 4    Month 5    Month 6
  │          │          │          │          │          │
  ▼          ▼          ▼          ▼          ▼          ▼
Invoice    Invoice    Invoice    Invoice    Complete   Receive
#1         #2         #3         #4         Project    Retention
$10K ret   $10K ret   $10K ret   $10K ret              $40K
  │          │          │          │                     │
  │          │          │          │                     │
  ▼          ▼          ▼          ▼                     │
Pay sub    Pay sub    Pay sub    Pay sub              Pay sub
$5K ret    $5K ret    $5K ret    $5K ret              retention
                                                       $20K
───────────────────────────────────────────────────────────────────────────

RETENTION CASH FLOW:
Your retention receivable grows each month: $10K → $20K → $30K → $40K
Your retention payable grows each month:    $5K → $10K → $15K → $20K
Net cash tied up in retention:              $5K → $10K → $15K → $20K
```

### WHY Retention Matching Matters for Cash Flow

If your retention receivable rate doesn't match your retention payable rate:

```
PROBLEM SCENARIO:
Customer retention: 10% = $100,000 held back
Your sub retention:  5% = $50,000 you hold back
Net cash impact:        = $50,000 you're financing!

IDEAL SCENARIO:
Customer retention: 10% = $100,000 held back
Your sub retention: 10% = $100,000 you hold back
Net cash impact:        = $0 (pass-through)
```

The "ideal" case assumes the whole job is subcontracted. Retention on your own labor and materials is always yours to finance.

**Contract Negotiation Tip**: Match your sub retention terms to your customer retention terms, within any state cap. Some laws bar holding more from a sub than the owner holds from you.

---

## Retention Aging Analysis

### WHY Aging Matters

Old retention is a warning sign:
- Project may be stalled
- Punch list issues unresolved
- Collection problems developing

### Creating a Retention Aging Report

**QBO Doesn't Have Native Retention Aging, So Build in Excel:**

**Step 1: Export Data**
1. Run **Balance Sheet Detail** filtered to Retention Receivable
2. Export to Excel

**Step 2: Create Aging Buckets**

```
┌─────────────────────────────────────────────────────────────────────────────────────────┐
│                        RETENTION RECEIVABLE AGING                                        │
│                        As of: March 31, 2024                                            │
├─────────────────────────────┬───────────┬──────────┬──────────┬──────────┬──────────────┤
│ Customer / Project          │ Current   │ 31-60    │ 61-90    │ Over 90  │ Total        │
├─────────────────────────────┼───────────┼──────────┼──────────┼──────────┼──────────────┤
│ ABC Development - Office    │ $10,000   │ $10,000  │ $5,000   │ $0       │ $25,000      │
│ Smith Residence             │ $0        │ $0       │ $3,500   │ $12,000  │ $15,500  ⚠️ │
│ Johnson Commercial          │ $8,000    │ $4,000   │ $0       │ $0       │ $12,000      │
├─────────────────────────────┼───────────┼──────────┼──────────┼──────────┼──────────────┤
│ TOTAL                       │ $18,000   │ $14,000  │ $8,500   │ $12,000  │ $52,500      │
│ % of Total                  │ 34%       │ 27%      │ 16%      │ 23%      │ 100%         │
└─────────────────────────────┴───────────┴──────────┴──────────┴──────────┴──────────────┘

Action Items:
⚠️ Smith Residence: $12,000 over 90 days - Follow up on completion status
```

Retention is not *late* until it is due under the contract. Age it from the billing date to spot trends, and add a column for the expected release date so you chase only what is collectible.

### Retention Over 90 Days: Warning Signs

| Scenario | Likely Cause | Action |
|----------|--------------|--------|
| Project complete, retention not billed | Billing oversight | Bill immediately |
| Project complete, retention billed but not paid | Collection issue | Follow up aggressively |
| Project not complete, retention aging | Punch list issues | Complete punch list |
| Project disputed | Contract dispute | Legal/management attention |

---

## Retention on Your Balance Sheet

### Proper GAAP Presentation

Where retention goes on GAAP statements depends on what you are still waiting for ([FASB staff paper, April 2025](https://storage.fasb.org/FASB%20Staff%20Educational%20Paper%E2%80%94Topic%20606%E2%80%94Presentation%20and%20Disclosure%20of%20Retainage%20for%20Construction%20Contractors.pdf)):

| Retention that is... | Presented as |
|----------------------|--------------|
| Still conditional on finishing, passing inspection, or acceptance | Part of that contract's **net contract asset or contract liability**, even though you billed it |
| Unconditional, with only time left to pass | **Receivable** |

```
BALANCE SHEET
As of March 31, 2024

ASSETS
Current Assets:
  Cash                                                  $xxx,xxx
  Accounts Receivable                                   $185,000
  Retention Receivable (unconditional portion)           $xx,xxx
  Contract Assets (costs and estimated earnings in
    excess of billings, including conditional
    retention of $xx,xxx)                                $xx,xxx
  ─────────────────────────────────────────────────────────────
  Total Current Assets                                  $xxx,xxx

LIABILITIES
Current Liabilities:
  Accounts Payable                                      $xxx,xxx
  Retention Payable                                      $28,000
  Contract Liabilities (billings in excess, net of
    conditional retention of $xx,xxx)                    $xx,xxx
  ─────────────────────────────────────────────────────────────
  Total Current Liabilities                             $xxx,xxx
```

In the books, keep the whole $52,500 in the Retention Receivable account so it ties to your aging. Your CPA makes the conditional/unconditional split when preparing GAAP statements. Retention not due within a year (or your operating cycle, if longer) may be noncurrent.

### WHY Separate Lines Matter for Bonding

Bonding companies analyze your working capital:
- **Retention Receivable**: Many sureties count current retention but discount or exclude old or disputed amounts. Ask your bond agent how yours treats it
- **Retention Payable**: Usually stays in current liabilities

Net effect: Bonding companies want to see both numbers to assess:
1. How much capital is tied up in retention
2. Whether retention terms are matched
3. If old retention indicates problem projects

---

## Common Retention Mistakes

### Mistake 1: Retention Not Tracked Separately

**Problem**: Retention buried in standard AR/AP
**Impact**: Can't identify true receivable vs. retention, bad reporting
**Solution**: Use separate retention accounts

### Mistake 2: Retention Rates Not Matched

**Problem**: Customer holds 10%, you only hold 5% from subs
**Impact**: Cash flow drag, financing sub work
**Solution**: Match retention terms in subcontracts

### Mistake 3: Old Retention Not Followed Up

**Problem**: Retention over 90 days not addressed
**Impact**: Collection problems, may indicate project issues
**Solution**: Monthly retention aging review

### Mistake 4: Releasing Sub Retention Before Receiving Yours

**Problem**: Pay sub retention before it is due and before the customer pays you
**Impact**: Cash flow problems, less leverage for punch list work
**Solution**: Tie release to your subcontract terms, but let the law override: some states and federal-aid contracts require release on a deadline even if you have not been paid, and some do not enforce pay-if-paid clauses

### Mistake 5: Not Getting Lien Waivers for Retention

**Problem**: Release retention without final lien waiver
**Impact**: Lien exposure, payment disputes
**Solution**: Collect a **conditional** final waiver before you pay and the **unconditional** final waiver after the payment clears. A sub should not be asked for an unconditional waiver before being paid

---

## Retention Tracking Checklist

### Setup:
- [ ] Retention Receivable account created
- [ ] Retention Payable account created
- [ ] Retention products/services created
- [ ] Staff trained on retention entry

### Monthly:
- [ ] All customer invoices include retention line
- [ ] All sub bills include retention line
- [ ] Retention aging report reviewed
- [ ] Old retention items investigated

### Project Completion:
- [ ] Final retention receivable balance verified
- [ ] Retention release invoice created
- [ ] Final lien waivers collected
- [ ] Sub retention releases processed with final waivers
- [ ] Retention accounts zeroed for completed projects

---

## Next Steps

With retention tracking in place, the next important system is allocating equipment costs to jobs. In [Equipment Allocation](./07-equipment-allocation.md), you'll learn:
- Tracking owned vs. rented equipment
- Internal equipment charge rates
- Equipment cost allocation methods
- Equipment profitability analysis

---

*[← Previous: Progress Billing](./05-progress-billing.md) | [Next: Equipment Allocation →](./07-equipment-allocation.md)*
