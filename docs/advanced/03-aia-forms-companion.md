# AIA Forms Companion Guide: G702 & G703

*Educational only, provided "as is." Not professional advice. See the [full disclaimer](../../README.md#%EF%B8%8F-important-disclaimer).*

## Overview

The American Institute of Architects (AIA) forms are the industry standard for construction billing on commercial projects. Understanding these forms and how they integrate with QuickBooks Online is essential for any contractor working on commercial or institutional projects.

This guide covers:
- Understanding G702 (Application for Payment)
- Understanding G703 (Continuation Sheet/Schedule of Values)
- How to create matching invoices in QBO
- Reconciling AIA billing to QBO
- Common mistakes and how to avoid them

> The forms are copyrighted and licensed through [AIA Contract Documents](https://www.aiacontracts.com). The layouts below are simplified teaching illustrations, not the official forms. QBO Advanced added AIA-*style* progress billing in [August-September 2026](https://www.firmofthefuture.com/product-update/quickbooks-online-advanced-august-2026-updates/); if your contract names the actual AIA documents, confirm the owner will accept a QBO-generated version.

---

## What Are AIA Forms?

### The AIA Document Family

```
AIA PAYMENT DOCUMENTS

┌─────────────────────────────────────────────────────────────────────────────────┐
│                                                                                  │
│  G702 - APPLICATION AND CERTIFICATE FOR PAYMENT                                  │
│  ├── Summary page                                                                │
│  ├── Shows total contract, COs, current billing, retention                       │
│  ├── Requires contractor AND architect signature                                 │
│  └── One page summary of G703                                                    │
│                                                                                  │
│  G703 - CONTINUATION SHEET                                                       │
│  ├── Detailed schedule of values                                                 │
│  ├── Line-by-line breakdown of work                                              │
│  ├── Shows previous billing, this period, total complete                         │
│  └── Can be multiple pages                                                       │
│                                                                                  │
│  G704 - CERTIFICATE OF SUBSTANTIAL COMPLETION                                    │
│  └── Marks project substantially complete                                        │
│                                                                                  │
│  G706 - CONTRACTOR'S AFFIDAVIT OF PAYMENT OF DEBTS AND CLAIMS                    │
│  └── Certifies subs/suppliers paid                                               │
│                                                                                  │
│  G706A - CONTRACTOR'S AFFIDAVIT OF RELEASE OF LIENS                              │
│  └── Lists lien releases/waivers received, and any exceptions                    │
│                                                                                  │
│  G707 - CONSENT OF SURETY TO FINAL PAYMENT                                       │
│  └── Surety approves final payment                                               │
│                                                                                  │
└─────────────────────────────────────────────────────────────────────────────────┘
```

### When AIA Forms Are Required

Your contract controls. These are rules of thumb:

| Project Type | AIA Required? |
|--------------|---------------|
| Commercial new construction | Usually yes |
| Institutional (schools, hospitals) | Almost always |
| Government/public work | Often (or similar format) |
| Large residential | Sometimes |
| Small residential | Rarely |
| Design-build | Usually yes |
| Tenant improvement | Varies |

---

## Understanding the G702

### G702 Form Layout

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                  APPLICATION AND CERTIFICATE FOR PAYMENT                         │
│                              AIA DOCUMENT G702                                   │
├─────────────────────────────────────────────────────────────────────────────────┤
│                                                                                  │
│  TO OWNER:    ABC Development Corp              PROJECT: Office Building         │
│               123 Main Street                   APPLICATION NO: 5                │
│               Anytown, ST 12345                 PERIOD TO: November 30, 2026     │
│                                                                                  │
│  FROM CONTRACTOR: Smith Construction            CONTRACT DATE: March 1, 2026     │
│                   456 Builder Lane              CONTRACT FOR: General Const.     │
│                   Anytown, ST 12345                                              │
│                                                                                  │
│  VIA ARCHITECT: Jones Architecture              ARCHITECT'S PROJECT NO: 2026-01  │
│                                                                                  │
├─────────────────────────────────────────────────────────────────────────────────┤
│                           CONTRACTOR'S APPLICATION FOR PAYMENT                   │
├─────────────────────────────────────────────────────────────────────────────────┤
│                                                                                  │
│  1. ORIGINAL CONTRACT SUM                                    $2,500,000.00       │
│                                                                                  │
│  2. Net change by Change Orders                                 $75,000.00       │
│                                                                                  │
│  3. CONTRACT SUM TO DATE (Line 1 + 2)                        $2,575,000.00       │
│                                                                                  │
│  4. TOTAL COMPLETED & STORED TO DATE                         $2,400,000.00       │
│     (Column G on G703)                                                           │
│                                                                                  │
│  5. RETAINAGE:                                                                   │
│     a. ___10__% of Completed Work              $240,000.00                       │
│        (Column D + E on G703)                                                    │
│     b. ___10__% of Stored Material              $0.00                            │
│        (Column F on G703)                                                        │
│     Total Retainage (Lines 5a + 5b)                            $240,000.00       │
│                                                                                  │
│  6. TOTAL EARNED LESS RETAINAGE                              $2,160,000.00       │
│     (Line 4 Less Line 5 Total)                                                   │
│                                                                                  │
│  7. LESS PREVIOUS CERTIFICATES FOR PAYMENT                   $1,755,000.00       │
│     (Line 6 from prior Certificate)                                              │
│                                                                                  │
│  8. CURRENT PAYMENT DUE                                        $405,000.00       │
│                                                                                  │
│  9. BALANCE TO FINISH, INCLUDING RETAINAGE                     $415,000.00       │
│     (Line 3 less Line 6)                                                         │
│                                                                                  │
├─────────────────────────────────────────────────────────────────────────────────┤
│                                                                                  │
│  CHANGE ORDER SUMMARY            ADDITIONS       DEDUCTIONS                      │
│  Total changes approved                                                          │
│  in previous months:             $50,000.00      $0.00                           │
│  Total approved this month:      $25,000.00      $0.00                           │
│  TOTALS                          $75,000.00      $0.00                           │
│  NET CHANGES by Change Order                     $75,000.00                      │
│                                                                                  │
└─────────────────────────────────────────────────────────────────────────────────┘
```

### G702 Line-by-Line Explanation

| Line | Description | Source |
|------|-------------|--------|
| **Line 1** | Original contract amount | Per signed contract |
| **Line 2** | Approved change orders (net) | Total approved COs |
| **Line 3** | Current contract sum | Line 1 + Line 2 |
| **Line 4** | Total work completed + stored materials | From G703 Column G total |
| **Line 5** | Retention held | Calculated per contract terms |
| **Line 6** | Total earned less retention | Line 4 - Line 5 |
| **Line 7** | Previous payments certified | Prior G702 Line 6 |
| **Line 8** | Current payment due | Line 6 - Line 7 |
| **Line 9** | Balance to finish | Line 3 - Line 6 |

---

## Understanding the G703

### G703 Form Layout (Continuation Sheet)

```
┌──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│                                              CONTINUATION SHEET                                                                   │
│                                              AIA DOCUMENT G703                                                                    │
│                                                                                                                                   │
│  APPLICATION NO: 5                           APPLICATION DATE: November 30, 2026                                                 │
│  PERIOD TO: November 30, 2026                ARCHITECT'S PROJECT NO: 2026-01                                                     │
├──────┬────────────────────────────┬───────────────┬───────────────┬───────────────┬───────────────┬───────────────┬──────────────┤
│  A   │             B              │       C       │       D       │       E       │       F       │       G       │      %       │
│ ITEM │      DESCRIPTION OF WORK   │   SCHEDULED   │ WORK COMPLETED│               │ MATERIALS     │   TOTAL       │     %        │
│  NO  │                            │     VALUE     │ FROM PREVIOUS │  THIS PERIOD  │ PRESENTLY     │ COMPLETED     │  (G÷C)       │
│      │                            │               │ APPLICATION   │               │ STORED        │ AND STORED    │              │
│      │                            │               │   (D + E)     │               │ (NOT IN D/E)  │ (D+E+F)       │              │
├──────┼────────────────────────────┼───────────────┼───────────────┼───────────────┼───────────────┼───────────────┼──────────────┤
│  1   │ General Conditions         │    $150,000   │     $90,000   │    $15,000    │       $0      │    $105,000   │     70%      │
│  2   │ Site Work                  │    $200,000   │    $200,000   │         $0    │       $0      │    $200,000   │    100%      │
│  3   │ Concrete                   │    $350,000   │    $350,000   │         $0    │       $0      │    $350,000   │    100%      │
│  4   │ Masonry                    │    $175,000   │    $150,000   │    $25,000    │       $0      │    $175,000   │    100%      │
│  5   │ Structural Steel           │    $400,000   │    $380,000   │    $20,000    │       $0      │    $400,000   │    100%      │
│  6   │ Carpentry                  │    $110,000   │     $75,000   │    $30,000    │       $0      │    $105,000   │     95%      │
│  7   │ Roofing                    │    $155,000   │    $100,000   │    $50,000    │       $0      │    $150,000   │     97%      │
│  8   │ Doors/Windows/Glass        │    $150,000   │     $80,000   │    $60,000    │       $0      │    $140,000   │     93%      │
│  9   │ Drywall                    │     $95,000   │     $50,000   │    $40,000    │       $0      │     $90,000   │     95%      │
│ 10   │ Flooring                   │     $35,000   │         $0    │    $25,000    │       $0      │     $25,000   │     71%      │
│ 11   │ Painting                   │     $40,000   │         $0    │         $0    │       $0      │          $0   │      0%      │
│ 12   │ Mechanical (HVAC)          │    $185,000   │    $135,000   │    $45,000    │       $0      │    $180,000   │     97%      │
│ 13   │ Plumbing                   │    $165,000   │    $120,000   │    $35,000    │       $0      │    $155,000   │     94%      │
│ 14   │ Electrical                 │    $205,000   │    $140,000   │    $55,000    │       $0      │    $195,000   │     95%      │
│ 15   │ Fire Protection            │     $85,000   │     $50,000   │    $30,000    │       $0      │     $80,000   │     94%      │
├──────┼────────────────────────────┼───────────────┼───────────────┼───────────────┼───────────────┼───────────────┼──────────────┤
│      │ SUBTOTAL - Original SOV    │  $2,500,000   │  $1,920,000   │   $430,000    │       $0      │  $2,350,000   │              │
├──────┼────────────────────────────┼───────────────┼───────────────┼───────────────┼───────────────┼───────────────┼──────────────┤
│ CO1  │ Added Electrical Capacity  │     $50,000   │     $30,000   │    $10,000    │       $0      │     $40,000   │     80%      │
│ CO2  │ HVAC Upgrade               │     $25,000   │         $0    │    $10,000    │       $0      │     $10,000   │     40%      │
├──────┼────────────────────────────┼───────────────┼───────────────┼───────────────┼───────────────┼───────────────┼──────────────┤
│      │ GRAND TOTAL                │  $2,575,000   │  $1,950,000   │   $450,000    │       $0      │  $2,400,000   │     93%      │
└──────┴────────────────────────────┴───────────────┴───────────────┴───────────────┴───────────────┴───────────────┴──────────────┘

TIE-OUT: Column G total ($2,400,000) = G702 Line 4.
Columns D + E = $1,950,000 + $450,000 = $2,400,000.
Prior certificates: $1,950,000 less 10% retainage = $1,755,000 = G702 Line 7.
The official form also has Column H (Balance to Finish) and Column I (Retainage).
```

### G703 Column Definitions

| Column | Name | Description |
|--------|------|-------------|
| **A** | Item No. | Line item number |
| **B** | Description of Work | Matches the approved schedule of values |
| **C** | Scheduled Value | Contract value for this line item |
| **D** | Work Completed (Previous) | Work completed through the prior application (prior Columns D + E) |
| **E** | Work Completed (This Period) | New work completed this billing period |
| **F** | Materials Presently Stored | Stored, not yet installed, and not included in D or E |
| **G** | Total Completed & Stored | D + E + F |
| **%** | Percentage Complete | G ÷ C |
| **H** | Balance to Finish | C - G |
| **I** | Retainage | Retention held (needed when the rate varies by line) |

---

## Creating the Schedule of Values (SOV)

### What Is an SOV?

The Schedule of Values is the agreed-upon breakdown of the contract into line items for billing. It's created at project start and approved by the architect/owner before first billing.

### SOV Best Practices

**DO:**
- Break down into meaningful work packages
- Bill general conditions as they are incurred: mobilization early, the rest spread over the job's duration
- Include line items that allow progress measurement
- Match subcontractor values where possible
- Include change order lines as they're approved

**DON'T:**
- Over-inflate early items (architects will catch it)
- Create too few lines (hard to show progress)
- Create too many lines (administrative burden)
- Include lump-sum items you can't measure

### Sample SOV Structure

```
SCHEDULE OF VALUES - RECOMMENDED STRUCTURE

DIVISION / CATEGORY                           VALUE          % OF CONTRACT
─────────────────────────────────────────────────────────────────────────────
01 - GENERAL CONDITIONS
  01 01 - Project Management                   $50,000           2.0%
  01 02 - Supervision                          $60,000           2.4%
  01 03 - Temporary Facilities                 $25,000           1.0%
  01 04 - Equipment & Tools                    $15,000           0.6%
  GENERAL CONDITIONS SUBTOTAL                 $150,000           6.0%

02 - SITEWORK
  02 01 - Demolition                           $30,000           1.2%
  02 02 - Earthwork                            $80,000           3.2%
  02 03 - Site Utilities                       $50,000           2.0%
  02 04 - Paving & Sidewalks                   $40,000           1.6%
  SITEWORK SUBTOTAL                           $200,000           8.0%

03 - CONCRETE
  03 01 - Foundations                         $150,000           6.0%
  03 02 - Slab on Grade                       $100,000           4.0%
  03 03 - Elevated Slabs                      $100,000           4.0%
  CONCRETE SUBTOTAL                           $350,000          14.0%

[Continue for all divisions...]

ORIGINAL CONTRACT TOTAL                     $2,500,000         100.0%
─────────────────────────────────────────────────────────────────────────────
APPROVED CHANGE ORDERS
  CO-001 - Added Electrical                    $50,000
  CO-002 - HVAC Upgrade                        $25,000
CHANGE ORDER SUBTOTAL                          $75,000
─────────────────────────────────────────────────────────────────────────────
REVISED CONTRACT TOTAL                      $2,575,000
```

---

## Creating QBO Invoices to Match AIA Forms

### Method 1: Simple Approach (Recommended)

Create a QBO invoice that summarizes the G702/G703:

**Invoice Line Items:**
```
1. Progress Billing - Application #5
   (Per attached AIA G702/G703)                    $450,000.00

2. Less: Retainage (10%)                          ($45,000.00)

   TOTAL DUE THIS APPLICATION                     $405,000.00
```

**Pros:** Simple, clean, matches check amount
**Cons:** Less detail in QBO

### Method 2: Detailed Approach

Create line items matching your SOV:

**Invoice Line Items:**
```
01 - General Conditions (This Period)              $15,000.00
04 - Masonry (This Period)                         $25,000.00
05 - Structural Steel (This Period)                $20,000.00
06 - Carpentry (This Period)                       $30,000.00
07 - Roofing (This Period)                         $50,000.00
08 - Doors/Windows/Glass (This Period)             $60,000.00
09 - Drywall (This Period)                         $40,000.00
10 - Flooring (This Period)                        $25,000.00
12 - Mechanical (This Period)                      $45,000.00
13 - Plumbing (This Period)                        $35,000.00
14 - Electrical (This Period)                      $55,000.00
15 - Fire Protection (This Period)                 $30,000.00
CO1 - Added Electrical (This Period)               $10,000.00
CO2 - HVAC Upgrade (This Period)                   $10,000.00
─────────────────────────────────────────────────────────────
Gross Billing This Period                         $450,000.00
Less: Retainage (10%)                            ($45,000.00)
─────────────────────────────────────────────────────────────
TOTAL DUE THIS APPLICATION                        $405,000.00
```

**Pros:** Detail in QBO, revenue by category
**Cons:** More data entry, must match exactly

### Method 3: Products/Services Approach

Create Products/Services items for each SOV line:

**Setup:**
1. Create Service items: "SOV-01 General Conditions", "SOV-02 Sitework", etc.
2. Each maps to appropriate revenue account
3. Invoice using these items each period

### QBO Setup for AIA Billing

**Accounts Needed:**
```
BALANCE SHEET
11000 Accounts Receivable (A/R type)
11200 Retention Receivable (Other Current Asset type)

INCOME
40000 Contract Revenue
40600 Change Order Revenue
```

Set up a **Retention Held** service item mapped to 11200. QBO posts invoice lines through items, and a retention item should point to an Other Current Asset account, **not** to income. If you map it to revenue, both revenue and assets are understated by the full retainage.

**Recording the Invoice:**
```
Invoice #: APP-005
Customer: Office Building Project
Date: November 30, 2026

Line 1: Progress Billing App #5    $450,000    (40000)
Line 2: Retention Held (10%)       ($45,000)   (11200)

Total: $405,000

What QBO posts:
  Dr. 11000 Accounts Receivable     $405,000
  Dr. 11200 Retention Receivable     $45,000
    Cr. 40000 Contract Revenue                 $450,000
```

*Balance sheet note:* Under ASC 606, retainage that is still conditional on completing or having work accepted belongs in the contract asset or liability for GAAP statements. Once only time remains, it is a receivable. See the [FASB staff paper on retainage (April 2025)](https://storage.fasb.org/FASB%20Staff%20Educational%20Paper%E2%80%94Topic%20606%E2%80%94Presentation%20and%20Disclosure%20of%20Retainage%20for%20Construction%20Contractors.pdf). Billing is also not the same as earned revenue; the monthly [WIP adjustment](../tutorials/04-wip-schedules.md) corrects the difference.

*Cash-basis caution:* mapping retainage to an asset can cause QBO cash-basis reports to show the whole invoice as income. Have your CPA review if you file on the cash basis.

---

## Reconciling AIA Billing to QBO

### Monthly Reconciliation Process

```
AIA TO QBO RECONCILIATION

                                                    G702          QBO  Difference
─────────────────────────────────────────────────────────────────────────────────
Original Contract (Line 1)                    $2,500,000   $2,500,000          $0
Net Change Orders (Line 2)                       $75,000      $75,000          $0
Contract Sum (Line 3)                         $2,575,000   $2,575,000          $0

Total Completed & Stored (L4)                 $2,400,000   $2,400,000          $0
Total Retainage (Line 5)                        $240,000     $240,000          $0
Total Earned Less Ret. (L6)                   $2,160,000   $2,160,000          $0
Previous Certificates (L7)                    $1,755,000   $1,755,000          $0
Current Payment Due (L8)                        $405,000     $405,000          $0

A/R per QBO before this invoice
  (App #4 still unpaid, example)            $360,000
Plus: This invoice                          $405,000
Less: Collections since                           $0
A/R balance expected                        $765,000

Retention Receivable balance expected       $240,000  (= Line 5)

RECONCILED: Yes / No
Prepared by: _____________ Date: _____________
```

### Common Reconciliation Issues

| Issue | Cause | Solution |
|-------|-------|----------|
| AR doesn't match | Invoices not matching G702 | Review invoice amounts |
| Retention off | Not tracking retention properly | Set up retention tracking |
| Revenue mismatch | Timing differences | Ensure period-end cutoff |
| CO not included | Change order not invoiced | Add CO to invoice |

---

## Stored Materials

### What Are Stored Materials?

Materials delivered to jobsite (or off-site storage) but not yet installed.

**Example:**
- Windows delivered, stored in warehouse
- Can bill for windows (Column F on G703), if the contract allows
- Move the value out of Column F and into Column E in the period they are installed

### Stored Materials Requirements

**To Bill for Stored Materials** (typical terms; your contract controls):
1. Materials are delivered and inspected
2. Invoiced to you by supplier
3. Properly stored and protected
4. Secured against theft and damage
5. Title passes to the owner no later than when you are paid (bill of sale often required)
6. Insurance covers stored materials

### QBO Treatment for Stored Materials

**Step 1: When the materials arrive** (held for the job, not installed, $50,000 cost):
```
  Dr. Inventory - Stored Materials       $50,000
    Cr. Accounts Payable                           $50,000
```

**Step 2: When you bill for them** (10% retainage):
```
Invoice:
  Stored Materials - Windows             $50,000
  Less: Retention (10%)                  ($5,000)
  Net Due                                $45,000

  Dr. Accounts Receivable                $45,000
  Dr. Retention Receivable                $5,000
    Cr. Billings in Excess of Costs                $50,000
```
If you prefer to post every invoice to Contract Revenue, the month-end WIP adjustment must remove revenue not yet earned. **Billing for stored materials does not by itself make it revenue.**

**Step 3: When installed** (materials become job cost):
```
  Dr. Direct Materials (job cost)        $50,000
    Cr. Inventory - Stored Materials               $50,000
```
Revenue then follows through your % complete calculation.

**When the customer already controls the materials before installation**, they leave your inventory earlier. For a large item bought from a third party, ASC 606-10-55-21(b) may call for revenue equal to its cost (no margin) and for leaving it out of the % complete formula. Four conditions must all be met, so ask your CPA before applying this.

---

## AIA Billing Timeline

### Typical Monthly Billing Cycle

```
MONTHLY AIA BILLING CYCLE

Day 1-25: Work Period
├── Work is performed
├── Track costs daily
└── Prepare for billing

Day 25-27: Billing Preparation
├── Field provides % complete by line item
├── Office compiles G703
├── Calculate retainage
└── Prepare G702 summary

Day 27-28: Internal Review
├── PM reviews for accuracy
├── Verify against subcontractor billings
└── Check for change orders to include

Day 28-30: Submission
├── Submit to Architect
├── Architect reviews (may take 7-14 days)
└── Architect certifies and forwards to Owner

Day 30-45 (or longer): Payment
├── Owner processes payment
├── Typically 30 days from certification
└── Watch for payment terms in contract
```

### Contract Payment Terms

| Payment Terms | Meaning |
|---------------|---------|
| **Net 30 from Application** | 30 days from when you submit |
| **Net 30 from Certification** | 30 days from architect approval |
| **Net 45** | 45 days from relevant date |
| **Pay When Paid / Pay If Paid** | After owner pays GC. Courts and state statutes differ on whether this only delays payment or can excuse it. Read the clause with counsel |

State prompt payment laws set outer limits on payment timing and may add interest.

---

## Common AIA Billing Mistakes

### Mistake 1: Front-Loading the SOV

**Problem:** Inflating early items to bill more upfront
**Risk:** Architect rejects SOV; credibility damage
**Solution:** Use realistic values; earn trust

### Mistake 2: Overbilling Work Not Complete

**Problem:** Billing for 80% when only 60% done
**Risk:** Certification rejection, contract termination, and false-claim exposure on public work
**Solution:** Be accurate; round down if uncertain

### Mistake 3: Missing Change Orders

**Problem:** Work done under CO but not billed
**Risk:** Never get paid for the work
**Solution:** Include approved COs in each application

### Mistake 4: Retainage Calculation Errors

**Problem:** Calculating retention incorrectly
**Risk:** Short payment; reconciliation headaches
**Solution:** Verify retention per contract; check math

### Mistake 5: Not Reconciling to QBO

**Problem:** AIA and QBO show different amounts
**Risk:** Cash flow confusion; audit issues
**Solution:** Monthly reconciliation process

---

## QBO Reports for AIA Billing

### Useful Reports

1. **Open Invoices**
   - Shows outstanding AR by project
   - Include retention tracking

2. **Customer Balance Detail**
   - Full billing history
   - Application-by-application

3. **Sales by Customer Summary**
   - Total billed per project
   - Compare to contract value

4. **A/R Aging**
   - How long has payment been outstanding?
   - Flag slow payers

### Custom Report: Contract Status

Create a custom report showing:
- Contract value
- Total billed
- Total collected
- Retention held
- Balance to bill

---

## Key Takeaways

1. **G702 summarizes** - One page overview for payment certification
2. **G703 details** - Line-by-line schedule of values
3. **SOV is critical** - Get it right at the start
4. **QBO must match** - Reconcile monthly
5. **Track retention separately** - It's a significant asset, and many states cap the rate and set release deadlines
6. **Include all COs** - Don't leave money on the table
7. **Bill accurately** - Overbilling destroys trust
8. **Follow the timeline** - Late billing = late payment

---

## Resources

### AIA Document Sources
- Official forms: [aiacontracts.com](https://www.aiacontracts.com)
- [G703 instructions](https://help.aiacontracts.com/hc/en-us/articles/1500009308302)
- Using the AIA forms requires a license

### QBO Tools
- Attach G702/G703 to QBO invoices
- Use invoice numbering: APP-001, APP-002, etc.
- Track by Customer/Project

---

## Next Steps

- For progress billing basics → [Progress Billing](../tutorials/05-progress-billing.md)
- For retention tracking → [Retention Tracking](../tutorials/06-retention-tracking.md)
- For change orders → [Change Order Management](../tutorials/08-change-orders.md)
- For subcontractor billing → [Subcontractor Management](../workflows/02-subcontractor-1099-lien-waivers.md)

---

*[← Previous: Industry-Specific Guides](./02-industry-specific-guides.md) | [Next: Insurance Tracking →](../workflows/06-insurance-tracking.md)*
