# Retention Tracker Template

## Instructions

Use this template to track retention held and released across all projects. Copy into Excel or Google Sheets for automatic calculations and alerts.

Retention caps and release deadlines vary by state and by type of owner, and several states changed them recently. Check the contract and the current statute before you set a percentage or hold a payment.

---

## Company Information

```
COMPANY: _________________________________
PREPARED BY: _____________________________
AS OF DATE: ______________________________
```

---

## Retention Summary Dashboard

```
RETENTION SUMMARY
═══════════════════════════════════════════════════════════════════════════════

RECEIVABLES (Retention We Are Owed):
────────────────────────────────────────────────────────────────────────────────
  Active Projects                         $______________
  Substantially Complete Projects         $______________
  Awaiting Final Payment                  $______________
                                         ─────────────────
  TOTAL RETENTION RECEIVABLE              $______________

PAYABLES (Retention We Owe):
────────────────────────────────────────────────────────────────────────────────
  Active Projects                         $______________
  Substantially Complete Projects         $______________
  Ready to Release                        $______________
                                         ─────────────────
  TOTAL RETENTION PAYABLE                 $______________

NET RETENTION POSITION                    $______________

═══════════════════════════════════════════════════════════════════════════════
```

---

## Retention Receivable Detail (What We Are Owed)

### By Project

| Project | Owner/GC | Contract Value | Retention % | Total Billed | Retention Held | Released | Balance Due | Status | Expected Date |
|---------|----------|----------------|-------------|--------------|----------------|----------|-------------|--------|---------------|
| Smith Residence | J. Smith | $285,000 | 10% | $265,000 | $26,500 | $0 | $26,500 | Active | 03/15/25 |
| Jones Office | ABC Corp | $450,000 | 5% | $450,000 | $22,500 | $11,250 | $11,250 | Punchlist | 02/01/25 |
| Main St Retail | XYZ Dev | $875,000 | 10% | $780,000 | $78,000 | $0 | $78,000 | Active | 06/30/25 |
| City Hall Reno | City Gov | $1,200,000 | 5% | $1,200,000 | $60,000 | $60,000 | $0 | Complete | PAID |
| | | | | | | | | | |
| | | | | | | | | | |
| **TOTALS** | | | | | **$187,000** | **$71,250** | **$115,750** | | |

### Status Definitions

| Status | Description | Action Required |
|--------|-------------|-----------------|
| **Active** | Project in progress | Continue billing retention |
| **Substantial** | Substantially complete | Submit retention invoice |
| **Punchlist** | Completing punchlist | Finish items, submit final |
| **Final Pending** | Final invoice submitted | Follow up on payment |
| **Complete** | Retention collected | Archive |

---

## Retention Receivable Aging

```
RETENTION RECEIVABLE AGING REPORT

Days Since Substantial Completion:

0-30 Days:
────────────────────────────────────────────────────────────────────────────────
  Project               Amount Due      Substantial Date    Days    Status
  ────────────────────────────────────────────────────────────────────────────
  Jones Office          $11,250         11/15/24            12      Punchlist
                                       ──────────────
  Subtotal 0-30 Days                   $11,250

31-60 Days:
────────────────────────────────────────────────────────────────────────────────
  [None]                                $0
                                       ──────────────
  Subtotal 31-60 Days                  $0

61-90 Days:
────────────────────────────────────────────────────────────────────────────────
  [None]                                $0
                                       ──────────────
  Subtotal 61-90 Days                  $0

Over 90 Days:
────────────────────────────────────────────────────────────────────────────────
  [None]                                $0
                                       ──────────────
  Subtotal Over 90 Days                $0

Still Active (Not Yet Due):
────────────────────────────────────────────────────────────────────────────────
  Smith Residence       $26,500         In Progress
  Main St Retail        $78,000         In Progress
                                       ──────────────
  Subtotal Active                      $104,500

═══════════════════════════════════════════════════════════════════════════════
TOTAL RETENTION RECEIVABLE             $115,750
```

---

## Retention Payable Detail (What We Owe Subcontractors)

### By Subcontractor

| Subcontractor | Project | Subcontract | Retention % | Total Billed by Sub | Retention Held | Released | Balance Owed | Lien Waiver | Status |
|---------------|---------|-------------|-------------|------------|----------------|----------|--------------|-------------|--------|
| ABC Electric | Smith Res | $45,000 | 10% | $38,000 | $3,800 | $0 | $3,800 | Pending | Active |
| ABC Electric | Jones Off | $62,000 | 5% | $62,000 | $3,100 | $1,550 | $1,550 | Partial | Punchlist |
| DEF Plumbing | Smith Res | $38,000 | 10% | $32,000 | $3,200 | $0 | $3,200 | Pending | Active |
| DEF Plumbing | Main St | $95,000 | 10% | $85,000 | $8,500 | $0 | $8,500 | Pending | Active |
| GHI HVAC | Jones Off | $78,000 | 5% | $78,000 | $3,900 | $3,900 | $0 | Final | PAID |
| JKL Roofing | Main St | $125,000 | 10% | $110,000 | $11,000 | $0 | $11,000 | Pending | Active |
| | | | | | | | | | |
| **TOTALS** | | | | | **$33,500** | **$5,450** | **$28,050** | | |

Retention is held on work billed to date, not on the full subcontract.

### By Project Summary

| Project | Total Sub Contracts | Total Retention Held | Released | Balance to Release |
|---------|---------------------|----------------------|----------|---------------------|
| Smith Residence | $83,000 | $7,000 | $0 | $7,000 |
| Jones Office | $140,000 | $7,000 | $5,450 | $1,550 |
| Main St Retail | $220,000 | $19,500 | $0 | $19,500 |
| | | | | |
| **TOTALS** | **$443,000** | **$33,500** | **$5,450** | **$28,050** |

---

## Retention Release Checklist

### Before Releasing Subcontractor Retention

```
PROJECT: ______________________  SUBCONTRACTOR: ______________________

PRE-RELEASE VERIFICATION:
□ Work is 100% complete
□ All punchlist items resolved
□ Final inspection passed
□ As-built drawings received (if applicable)
□ O&M manuals received (if applicable)
□ Warranty documentation received
□ All permits closed
□ Final lien waiver received (CONDITIONAL until the payment clears,
  then exchange for the unconditional final waiver)
□ All invoices reconciled
□ No back charges pending
□ Checked the release deadline in the subcontract AND state law. Do not
  assume you may wait until the owner pays you

APPROVAL:
□ PM Approval: _________________ Date: _______
□ Accounting Verification: _________________ Date: _______

PAYMENT DETAILS:
Check #: _________ Date: _________ Amount: $_________
```

---

## Retention Release Schedule

### Upcoming Releases (Owner → Us)

| Project | Expected Date | Amount | Requirements to Release | Notes |
|---------|---------------|--------|-------------------------|-------|
| Jones Office | 02/01/25 | $11,250 | Complete punchlist, final invoice | 3 items remaining |
| Smith Residence | 03/15/25 | $26,500 | Project completion | Est. complete Feb 25 |
| Main St Retail | 06/30/25 | $78,000 | Project completion | On schedule |
| | | | | |

### Upcoming Releases (Us → Subs)

| Subcontractor | Project | Expected Date | Amount | Requirements | Notes |
|---------------|---------|---------------|--------|--------------|-------|
| ABC Electric | Jones Off | 02/01/25 | $1,550 | Final waiver | Tied to our retention |
| ABC Electric | Smith Res | 03/15/25 | $3,800 | Complete & waiver | |
| DEF Plumbing | Smith Res | 03/15/25 | $3,200 | Complete & waiver | |
| | | | | | |

---

## Monthly Retention Tracking

### Month: _______________

```
MONTHLY RETENTION ACTIVITY

BEGINNING BALANCES (1st of Month):
  Retention Receivable                    $______________
  Retention Payable                       $______________
  Net Position                            $______________

RETENTION HELD THIS MONTH:
  From Owners (new billings)              $______________
  On Subcontractors (new bills)           $______________

RETENTION RELEASED THIS MONTH:
  From Owners (received)                  $______________
  To Subcontractors (paid)                $______________

ENDING BALANCES (End of Month):
  Retention Receivable                    $______________
  Retention Payable                       $______________
  Net Position                            $______________

CHANGE IN NET POSITION                    $______________
```

---

## QBO Integration

### Setting Up Retention Accounts

```
RECOMMENDED QBO CHART OF ACCOUNTS

Numbers match construction-coa-general-contractor.csv.

Assets:
  11200 - Retention Receivable (Other Current Assets)

Liabilities:
  20200 - Retention Payable (Other Current Liabilities)

Track each job with the Project field and this tracker. One sub-account per
job uses up accounts (QBO Plus is limited to 250).
```

### Recording Retention in QBO

Create two items first: **Retention Held** mapped to 11200 and **Sub Retention** mapped to 20200.

**When Billing with Retention** ($100,000 billed, 10% held):
1. Create one invoice for the full work completed
2. Add a line with the Retention Held item for -$10,000
3. Result: DR A/R $90,000, DR Retention Receivable $10,000, CR Contract Revenue $100,000

Do not also post a credit memo or a journal entry for the same retention. That would remove it from A/R twice.

**When Recording a Sub Bill with Retention** ($40,000 billed, 10% held):
1. Enter one bill for the full $40,000 of cost
2. Add a line to 20200 for -$4,000
3. Result: DR Job Cost $40,000, CR A/P $36,000, CR Retention Payable $4,000

**When Releasing Retention:**
1. Invoice the owner using the Retention Held item for +$10,000: DR A/R, CR Retention Receivable
2. When collected: DR Cash, CR A/R
3. Enter a bill from the sub coded to 20200 for $4,000: DR Retention Payable, CR A/P. Then pay the bill: DR A/P, CR Cash

**Cautions:**
- **Cash-basis reports:** this method can show the full invoice as income before the retention is collected. Ask your tax preparer how to adjust.
- **GAAP statements:** retention that still depends on more work or acceptance belongs in the net contract asset or liability for that job, not in receivables. See the [FASB staff paper on retainage (April 2025)](https://storage.fasb.org/FASB%20Staff%20Educational%20Paper%E2%80%94Topic%20606%E2%80%94Presentation%20and%20Disclosure%20of%20Retainage%20for%20Construction%20Contractors.pdf).
- **Plans:** as of December 2026, QBO Online plans have no native retention tracking. Intuit lists it as a beta in Intuit Enterprise Suite.

---

## Retention Tracking Reports

### QBO Reports to Run

| Report | Purpose | Frequency |
|--------|---------|-----------|
| Balance Sheet | Verify retention balances | Monthly |
| A/R Aging by Customer | Outstanding retention invoices already released and billed (11200 is not in A/R aging) | Weekly |
| A/P Aging by Vendor | Retention bills entered for payment (20200 is not in A/P aging) | Weekly |
| Transaction Detail by Account | Detail for 11200/20200 | Monthly |

### Custom Report: Retention Reconciliation

```
RETENTION BALANCE RECONCILIATION

As of: ____________

RETENTION RECEIVABLE (11200):
  QBO Balance:                            $______________

  Per Tracker:
    Project 1                             $______________
    Project 2                             $______________
    Project 3                             $______________
    Total per Tracker                     $______________

  Difference                              $______________

  Explanation: _________________________________________

RETENTION PAYABLE (20200):
  QBO Balance:                            $______________

  Per Tracker:
    Sub 1                                 $______________
    Sub 2                                 $______________
    Sub 3                                 $______________
    Total per Tracker                     $______________

  Difference                              $______________

  Explanation: _________________________________________

Reconciled by: _________________ Date: _____________
```

---

## Best Practices

### For Retention Receivables

1. **Invoice promptly** - Submit retention invoice as soon as eligible
2. **Track expiration** - Some contracts have retention release deadlines
3. **Follow up regularly** - Don't let retention age without action
4. **Document completion** - Maintain closeout documentation
5. **Know your rights** - Understand state prompt pay laws

### For Retention Payables

1. **Release promptly** - Meet the subcontract and state deadline, whichever is sooner
2. **Get final waivers** - Conditional before payment, unconditional after funds clear
3. **Verify completion** - Ensure all work is truly complete
4. **Settle back charges first** - Document them and give the notice your subcontract requires
5. **Maintain documentation** - Keep records of release conditions

### General

1. **Reconcile monthly** - Match tracker to QBO balances
2. **Update regularly** - Keep tracker current with every payment
3. **Track by project** - Know retention position per job
4. **Watch cash flow** - Retention release = positive cash event
5. **Review contracts** - Know retention terms before starting

---

## Formulas for Excel/Sheets

### Calculate Retention Held
```
= Total Billed × Retention %   (same for owners and subs)
```

### Calculate Balance Due
```
= Retention Held - Released
```

### Days Since Substantial Completion
```
= TODAY() - Substantial Completion Date
```

### Aging Category
```
= IF(Status="Active", "Active",
    IF(Days<=30, "0-30",
    IF(Days<=60, "31-60",
    IF(Days<=90, "61-90", "Over 90"))))
```

---

## Alerts and Reminders

```
SET UP ALERTS FOR:

□ Retention over 30 days past substantial completion - FOLLOW UP
□ Retention release conditions met - SUBMIT INVOICE
□ Subcontractor retention ready for release - VERIFY & PAY
□ Monthly retention reconciliation due
□ Contract retention terms about to expire

REVIEW SCHEDULE:
□ Weekly: Check for completed projects ready for retention release
□ Monthly: Reconcile tracker to QBO
□ Quarterly: Review all aging retention receivables
```

---

*Template designed for use with QBO Construction Accounting Guide*

---

*Template only, provided "as is." It is not professional or legal advice and may not meet the rules that apply to you. Adapt it and have a qualified professional review it. See the [full disclaimer](../README.md#%EF%B8%8F-important-disclaimer). Remove this line from your own copy.*
