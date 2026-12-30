# GAAP Principles Reference for Construction Accounting

*Educational only, provided "as is." Not professional advice. See the [full disclaimer](../../README.md#%EF%B8%8F-important-disclaimer).*

## Overview

This chapter explains the Generally Accepted Accounting Principles (GAAP) that govern construction accounting. For each principle, we provide:
- The technical standard
- Plain English explanation
- How it applies to construction
- Practical implications

---

## The Foundation: ASC 606 Revenue Recognition

### What is ASC 606?

ASC 606 (Accounting Standards Codification Topic 606) is the GAAP standard for recognizing revenue from contracts with customers. It replaced the previous construction-specific guidance. Public companies adopted it in 2018. Private companies adopted it for years beginning after December 15, 2018, with an optional one-year deferral for those that had not yet issued statements by June 3, 2020 (ASU 2020-05). One piece of the old guidance survives: loss provisions on contracts (ASC 605-35).

### The Five-Step Model

```
ASC 606: FIVE STEPS TO REVENUE RECOGNITION

Step 1: IDENTIFY THE CONTRACT
        ▼
Step 2: IDENTIFY PERFORMANCE OBLIGATIONS
        ▼
Step 3: DETERMINE TRANSACTION PRICE
        ▼
Step 4: ALLOCATE PRICE TO PERFORMANCE OBLIGATIONS
        ▼
Step 5: RECOGNIZE REVENUE WHEN OBLIGATIONS SATISFIED
```

### Step 1: Identify the Contract

**Standard**: A contract exists when both parties have approved it, rights and payment terms are identifiable, the contract has commercial substance, and collection is probable.

**For Construction**:
- Written contracts (most common)
- Purchase orders
- Work orders
- Change orders (once approved)

**Practical Application**:
No enforceable contract = No revenue recognition (even if work is performed). A contract can be written, oral, or implied by customary business practice, but enforceability is a legal question. Get it in writing.

### Step 2: Identify Performance Obligations

**Standard**: A performance obligation is a promise to transfer a good or service that is distinct or a series of distinct goods/services.

**For Construction**:
Most construction contracts have a **single performance obligation** because:
- The outputs are highly interdependent
- The contractor provides significant integration services
- The owner couldn't hire separate contractors for each component

**Example**:
```
Contract: Build a commercial building
- Foundation, structure, mechanical, electrical, finishes

Even though these could be done separately, they're ONE performance 
obligation because:
- They're integrated into a single deliverable
- The contractor coordinates all components
- Value comes from the integrated whole
```

### Step 3: Determine Transaction Price

**Standard**: Transaction price is the amount of consideration the contractor expects to be entitled to in exchange for transferring goods/services.

**For Construction**:
- Original contract amount
- **Plus**: Approved change orders
- **Plus**: Incentive payments, to the extent it is probable that a significant reversal of revenue will not occur
- **Minus**: Liquidated damages you expect to owe
- **Claims and disputed change orders**: Include an amount only if you have an enforceable right to it, and only to the extent it is probable that a significant reversal of revenue will not occur. Many contractors leave them out until resolved

**Variable Consideration**:
```
Original Contract:      $1,000,000
Approved COs:             $50,000
Incentive (passes test):  $25,000
─────────────────────────────────
Transaction Price:     $1,075,000
```

### Step 4: Allocate to Performance Obligations

**Standard**: If multiple obligations, allocate transaction price based on standalone selling prices.

**For Construction**:
With a single performance obligation (typical), no allocation is needed. The entire transaction price applies to that obligation.

### Step 5: Recognize Revenue

**Standard**: Recognize revenue when (or as) each performance obligation is satisfied—either over time or at a point in time.

**For Construction**:
Construction contracts usually meet the test for **over time** recognition. Meeting any ONE of these is enough (ASC 606-10-25-27):
- The customer receives and uses the benefit as you perform
- Your work creates or improves an asset the customer controls (for example, building on the customer's land)
- The work has no alternative use to you AND you have an enforceable right to payment for work completed to date

If none is met, revenue is recognized at a point in time. ASC 606 has no "completed contract method" election.

---

## Percentage-of-Completion Method

### The Core Concept

> **GAAP Principle**: When revenue is recognized over time, progress toward completion must be measured to determine how much revenue to recognize.

### Input vs. Output Methods

| Method | Measures | Example | Best For |
|--------|----------|---------|----------|
| **Input (Cost-to-Cost)** | Costs incurred vs. total costs | $400K spent ÷ $1M total = 40% | Most construction |
| **Output (Units)** | Units delivered vs. total units | 40 units ÷ 100 units = 40% | Repetitive production |

### Cost-to-Cost Formula

```
% Complete = Costs Incurred to Date ÷ Total Estimated Costs

Earned Revenue = Contract Price × % Complete

Earned Revenue This Period = Total Earned Revenue - Previously Recognized Revenue
```

### Why Cost-to-Cost is Preferred

GAAP does not rank the methods; use the one that best shows progress. Contractors commonly choose cost-to-cost because it is:

1. **Supported**: Costs to date are documented with invoices (the estimate of total cost is still a judgment)
2. **Auditable**: Third parties can test it
3. **Consistent**: Applied the same way across projects
4. **Comprehensive**: Captures all work (including subs)

### Costs That Count

**Include in % Complete**:
- Direct labor
- Materials installed (uninstalled materials: see [Uninstalled Materials](#uninstalled-materials))
- Subcontractor work
- Equipment used
- Other direct costs

**Exclude from % Complete**:
- Materials stored that the customer does not control (these are inventory)
- Uninstalled materials that meet the special test [below](#uninstalled-materials)
- Costs unrelated to progress
- Abnormal costs (unexpected waste, rework beyond normal)
- Advance payments to subs for work not yet performed

---

## The Matching Principle

### The Core Concept

> **GAAP Principle**: Under cost-to-cost, job costs are expensed as they are incurred and revenue is recognized in step with them. "Matching" is a useful shorthand, but do not defer or accrue ordinary job costs just to smooth profit.

### Application to Construction

```
CORRECT APPLICATION (MATCHING):

Month 1: Incur $100,000 costs, 10% complete
         Recognize: $120,000 revenue (10% of $1.2M contract)
                   $100,000 costs
                   $20,000 gross profit

Month 2: Incur $100,000 costs, 20% complete
         Recognize: $120,000 revenue (additional 10%)
                   $100,000 costs
                   $20,000 gross profit

WRONG APPLICATION (NO MATCHING):

Month 1: Incur $100,000 costs
         Bill $0 (waiting for milestone)
         Report: $100,000 loss

Month 2: Incur $100,000 costs
         Bill $240,000
         Report: $140,000 profit

(Two-month total is $40,000 profit either way, but the wrong way
Month 1 looks disastrous and Month 2 looks amazing)
```

---

## Over/Under Billing: The GAAP Perspective

### Billings in Excess of Costs (Over-Billing)

**GAAP Definition**: When cumulative billings exceed cumulative revenue recognized, the difference is a contract liability.

**Why It's a Liability**:
You've billed the customer (and may have been paid) for work not yet performed. You owe the customer that work.

**Balance Sheet Presentation**:
- Shown in Current Liabilities
- Often called "Billings in Excess of Costs and Estimated Earnings on Uncompleted Contracts"

### Costs in Excess of Billings (Under-Billing)

**GAAP Definition**: When cumulative revenue recognized exceeds cumulative billings, the difference is a contract asset.

**Why It's an Asset**:
You've performed work you haven't yet billed for. Once only the passage of time stands between you and payment, it becomes a receivable.

**Balance Sheet Presentation**:
- Shown in Current Assets
- Often called "Costs and Estimated Earnings in Excess of Billings on Uncompleted Contracts"

### Key GAAP Requirements

1. **Cannot Net**: Over and under-billing from different contracts cannot be netted. Each contract must be evaluated separately.

2. **Must Disclose**: Financial statements must include information about:
   - Revenue recognized
   - Method used to measure progress
   - Significant judgments made
   - (Private companies may omit some of these; see [Disclosures](#disclosures-required-by-gaap))

---

## Loss Contracts

### Recognition of Losses

> **GAAP Principle**: When current estimates indicate a loss on a contract, the entire loss must be recognized immediately, not spread over the contract period (ASC 605-35-25-45 and 25-46).

### Why Immediate Recognition?

The loss is already evident from current estimates. Waiting to recognize it would overstate profitability.

### Example

```
CONTRACT SITUATION:
Contract Price:          $1,000,000
Original Est. Cost:        $900,000
Original Est. Profit:      $100,000

At 50% Complete, new estimate:
Revised Est. Cost:       $1,100,000
Revised Est. Profit:      ($100,000) LOSS

REQUIRED ACCOUNTING:
Recognize the entire $100,000 loss NOW. Part of it has already run
through the income statement, so accrue only the rest:

Costs to date (50% × $1,100,000)          $550,000
Revenue to date (50% × $1,000,000)        $500,000
Loss already in cumulative results        ($50,000)
Provision still needed:
  $100,000 total loss - $50,000           $50,000
  (same as $100,000 × (1 - 50%))

Journal Entry (after the normal revenue true-up to $500,000):
Dr. 55950 Contract Loss Provision (COGS)    $50,000
    Cr. 24600 Provision for Losses on Contracts  $50,000

Do not book a $100,000 liability here. That would count $50,000 twice.
```

### Ongoing Treatment

Once a loss is recognized:
- Future revenue recognition continues normally
- Loss provision is drawn down as work progresses, reaching zero at completion
- If the estimate changes, adjust the provision to the new expected loss × (1 - % complete)

---

## Change Orders Under GAAP

### Types of Modifications

| Type | Contract Price Change | Revenue Recognition |
|------|----------------------|---------------------|
| **Approved CO** | Yes, documented | Include in transaction price |
| **Pending CO (scope agreed, enforceable)** | Estimated | Include the estimated amount, subject to the constraint below |
| **Disputed CO** | Unknown | Usually excluded; include only with an enforceable right and support that passes the constraint |
| **Unpriced CO (scope approved)** | TBD | Include estimated amount, subject to the constraint |

### Variable Consideration Rules

For pending change orders to be included in revenue:

> **GAAP Constraint**: Include variable consideration only to the extent that it is probable that a significant revenue reversal will not occur.

ASC 606 gives no percentage for "probable"; it means likely to occur. The test is about reversing revenue, not about collecting cash.

**In Practice** (a cautious company policy, not rules in the standard):
- Strong documentation and an enforceable right? May include
- Oral promise only? Leave out unless your attorney confirms it is enforceable
- Similar COs with this owner consistently approved? Supports including
- First time situation? Usually leave out

---

## Contract Costs

### Which Costs to Capitalize

**Pre-Contract Costs (Bid Costs)**:
- Generally expensed when incurred
- Exception: Incremental costs you would not have paid without winning the contract (like a sales commission) are capitalized if recoverable. You may expense them if the amortization period is one year or less
- Legal fees to negotiate a contract are normally expensed

**Contract Fulfillment Costs**:
- Direct materials, labor, subs → COGS
- Indirect costs allocable to contract → COGS
- Costs that don't relate to future performance → Expense
- Do not capitalize ordinary job costs on an over-time contract

### Uninstalled Materials

**GAAP Treatment**: Start with who controls the materials.

1. **Customer does not control them** (in your yard, usable on other jobs): they are inventory. No contract cost, no revenue, no effect on % complete.
2. **Customer controls them, and all four conditions in ASC 606-10-55-21 are met**: take the cost out of the % complete calculation and recognize revenue equal to that cost (zero margin). The conditions, judged at contract inception: the good is not distinct; the customer gets control well before the related services; the cost is significant to total expected cost; and you buy it from a third party without significant involvement in its design or manufacture.
3. **Otherwise**: include the cost in % complete like any other job cost.

Exclusion and zero-margin revenue are one method, not two choices.

**Example** (conditions met; elevators delivered but not installed):
```
Contract price                      $5,000,000
Total expected cost                 $4,000,000 (includes $1,500,000 elevators)
Other costs incurred to date          $500,000

% complete = $500,000 ÷ ($4,000,000 - $1,500,000)            = 20%
Revenue = 20% × ($5,000,000 - $1,500,000) + $1,500,000       = $2,200,000
Costs   = $500,000 + $1,500,000                              = $2,000,000
Gross profit to date                                         = $200,000

Take the elevators out of the costs to date, the total cost AND the price.
```

---

## Retainage Under GAAP

### Classification

Classify by what still has to happen before you are paid:

- **Only time has to pass** (for example, work accepted and release due in 30 days): accounts receivable
- **More work, completion or acceptance is still required**: part of the net contract asset or contract liability for that contract, even though you have billed it

Conditional retainage and overbilling on the same contract are netted. You may disclose the retainage amount in the caption or notes. See the [FASB Staff Educational Paper on retainage, April 2025](https://storage.fasb.org/FASB%20Staff%20Educational%20Paper%E2%80%94Topic%20606%E2%80%94Presentation%20and%20Disclosure%20of%20Retainage%20for%20Construction%20Contractors.pdf). In QBO you can still track all retainage in one account and reclassify at period-end.

**Current vs. Non-Current**:
- Expected within 12 months, or within the operating cycle if yours is longer: Current Asset
- Otherwise: Long-term Asset

### Impairment

Receivables and contract assets need an allowance for expected credit losses (ASC 326), even before collection looks doubtful:
- Base it on past losses, current conditions and forecasts
- Optional relief from [ASU 2025-05](https://storage.fasb.org/ASU%202025-05.pdf): for current receivables and current contract assets, you may assume conditions at the balance sheet date do not change. Private companies that elect this may also count cash collected after year-end. Effective for annual periods beginning after December 15, 2025; early adoption allowed
- Long-term retainage is outside that relief

---

## Disclosures Required by GAAP

### ASC 606 Disclosure Requirements

Private companies may use reduced disclosures; those are marked below. Main topics:

1. **Revenue Recognized**
   - Revenue by category (type of contract, geography, etc.). Private companies may instead split by timing of transfer and explain economic factors
   - Significant judgments in determining timing

2. **Contract Balances**
   - Contract assets (under-billing)
   - Contract liabilities (over-billing)
   - Opening and closing balances (required for everyone, along with receivables)

3. **Performance Obligations**
   - Remaining performance obligations (backlog) and expected timing. Private companies may omit this

4. **Significant Judgments**
   - Methods to measure progress
   - Significant payment terms
   - Variable consideration estimates

---

## GAAP vs. Tax Accounting

### Common Differences

| Item | GAAP | Tax (Small Contractor) | Tax (Large Contractor) |
|------|------|------------------------|------------------------|
| **Revenue Method** | Over time (% complete) for most contracts | Completed contract, cash or other methods may be allowed | % complete generally required for long-term contracts |
| **Average gross receipts, 3 prior tax years** | No threshold | $32M or less for tax years beginning in 2026 ($33M for 2027) | Over that amount |
| **Contract length** | Any duration | Must also be expected to finish within 2 years of start | Applies to contracts not finished in the tax year they began |
| **Over-billing** | Contract liability | Depends on method | Billings do not drive income under % complete |
| **Under-billing** | Contract asset | Depends on method | Same |

Home construction contracts are exempt from the tax % complete rule at any company size. So are residential construction contracts, such as apartments, entered into in tax years beginning after July 4, 2025. Sources: [IRC §460](https://www.law.cornell.edu/uscode/text/26/460), [Rev. Proc. 2025-32](https://www.irs.gov/pub/irs-drop/rp-25-32.pdf) (2026), [Rev. Proc. 2026-35](https://www.irs.gov/pub/irs-drop/rp-26-35.pdf) (2027), [Rev. Proc. 2026-32](https://www.irs.gov/pub/irs-drop/rp-26-32.pdf) (how to change methods). Ask your CPA before changing any method.

### Implications

- Keep GAAP books for bonding, banking, and management
- Tax return may differ (CPA handles reconciliation)
- Don't adjust GAAP books to match tax return

---

## Summary: Key GAAP Concepts

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    GAAP CONSTRUCTION ACCOUNTING SUMMARY                      │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  1. REVENUE RECOGNITION (ASC 606)                                           │
│     • Five-step model applies                                               │
│     • Most construction = single performance obligation                     │
│     • Recognize revenue over time (as work progresses)                      │
│                                                                              │
│  2. MEASURING PROGRESS                                                       │
│     • Cost-to-cost is most common                                           │
│     • % Complete = Costs Incurred ÷ Total Estimated Costs                   │
│     • Earned Revenue = Contract × % Complete                                │
│                                                                              │
│  3. OVER/UNDER BILLING                                                       │
│     • Over-billing (billed > earned) = Liability                            │
│     • Under-billing (earned > billed) = Asset                               │
│     • Cannot net across contracts                                           │
│                                                                              │
│  4. MATCHING PRINCIPLE                                                       │
│     • Match costs to revenue in same period                                 │
│     • Don't wait for billing to recognize revenue                           │
│                                                                              │
│  5. LOSSES                                                                   │
│     • Recognize entire estimated loss immediately                           │
│     • Accrue only the part not already in results: loss × (1 - % complete)  │
│     • Don't wait until loss is "realized"                                   │
│                                                                              │
│  6. CHANGE ORDERS                                                            │
│     • Approved COs = Add to contract price                                  │
│     • Pending COs = Include only if enforceable and it is probable that     │
│       a significant revenue reversal will not occur                         │
│     • Disputed COs = Usually exclude until resolved                         │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Quick Reference: Journal Entries

### Revenue Recognition (Normal Progress)

```
Dr. Accounts Receivable (Billings)
    Cr. Contract Revenue

Dr. Contract Costs (COGS)
    Cr. Accounts Payable / Cash / etc.
```

### WIP Adjustment (Under-Billing)

```
Dr. Costs in Excess of Billings
    Cr. Contract Revenue
```

### WIP Adjustment (Over-Billing)

```
Dr. Contract Revenue
    Cr. Billings in Excess of Costs
```

### Loss Recognition

```
Dr. 55950 Contract Loss Provision (COGS)
    Cr. 24600 Provision for Losses on Contracts

Amount = total expected loss × (1 - % complete), less any provision already booked
```

---

*[← Previous: Month-End Close Checklist](../checklists/11-month-end-close.md) | [Back to Introduction →](../01-introduction.md)*
