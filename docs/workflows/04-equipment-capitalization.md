# Equipment and Materials: Capitalization vs. Expensing

## Overview

Understanding when to capitalize versus expense equipment and materials is crucial for accurate construction accounting. This guide covers the decision framework, IRS rules, GAAP requirements, and practical QBO implementation.

> ⚠️ **Disclaimer**: This guide is for informational purposes only. Tax rules change frequently and vary by situation. Consult with a qualified CPA before making capitalization decisions. See full [disclaimer](../../README.md#%EF%B8%8F-important-disclaimer).

---

## Table of Contents

1. [Capitalize vs. Expense: The Basics](#capitalize-vs-expense-the-basics)
2. [Capitalization Thresholds](#capitalization-thresholds)
3. [Equipment Capitalization](#equipment-capitalization)
4. [Materials Handling](#materials-handling)
5. [IRS Safe Harbors](#irs-safe-harbors)
6. [Recording in QBO](#recording-in-qbo)
7. [Depreciation Methods](#depreciation-methods)
8. [Job Cost Allocation](#job-cost-allocation)
9. [Best Practices and Common Mistakes](#best-practices-and-common-mistakes)

---

## Capitalize vs. Expense: The Basics

### What's the Difference?

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    CAPITALIZE VS EXPENSE                                     │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  EXPENSE (Deduct Immediately)                                                │
│  ────────────────────────────                                                │
│  • Full cost reduces income in current period                               │
│  • Affects P&L immediately                                                   │
│  • Appropriate for:                                                          │
│    - Small tools and supplies                                               │
│    - Items with short useful life (< 1 year)                                │
│    - Routine repairs and maintenance                                        │
│    - Items below capitalization threshold                                   │
│                                                                              │
│  Example: $500 drill purchased in March                                      │
│  Result: $500 expense in March, reduces March profit by $500                │
│                                                                              │
│  ─────────────────────────────────────────────────────────────────────────  │
│                                                                              │
│  CAPITALIZE (Add to Balance Sheet)                                           │
│  ─────────────────────────────────                                           │
│  • Cost recorded as asset                                                    │
│  • Depreciated over useful life                                              │
│  • Appropriate for:                                                          │
│    - Major equipment                                                         │
│    - Vehicles                                                                │
│    - Items with useful life > 1 year                                        │
│    - Items above capitalization threshold                                   │
│                                                                              │
│  Example: $75,000 backhoe purchased in March                                │
│  Result: $75,000 asset on balance sheet                                     │
│          Depreciated over 5-7 years                                         │
│          ~$10,700-$15,000/year expense                                      │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Why It Matters

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    IMPACT OF DECISION                                        │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  FINANCIAL STATEMENT IMPACT:                                                 │
│  ───────────────────────────                                                 │
│                                                                              │
│  $50,000 Equipment Purchase                                                  │
│                                                                              │
│  IF EXPENSED:                        │  IF CAPITALIZED (5-yr):              │
│  ─────────────                       │  ─────────────────────               │
│  Year 1 P&L: ($50,000)               │  Year 1 P&L: ($10,000)               │
│  Year 2 P&L: $0                      │  Year 2 P&L: ($10,000)               │
│  Year 3 P&L: $0                      │  Year 3 P&L: ($10,000)               │
│  Year 4 P&L: $0                      │  Year 4 P&L: ($10,000)               │
│  Year 5 P&L: $0                      │  Year 5 P&L: ($10,000)               │
│  ──────────────────────              │  ──────────────────────              │
│  Total: ($50,000)                    │  Total: ($50,000)                    │
│                                      │                                       │
│  Balance Sheet: No asset             │  Balance Sheet: Asset (declining)    │
│                                                                              │
│  TAX IMPACT:                                                                │
│  ───────────                                                                │
│  The tax deduction follows tax rules, not your book entry. An asset you     │
│  capitalize on the books can still be written off in Year 1 on the          │
│  return with Section 179 or 100% bonus depreciation (see below).            │
│                                                                             │
│  BONDING IMPACT:                                                            │
│  ──────────────                                                             │
│  Capitalizing shows HIGHER net income in Year 1                             │
│  Sureties and banks generally expect GAAP books, so capitalize              │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Capitalization Thresholds

### Setting Your Threshold

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    CAPITALIZATION THRESHOLD POLICY                           │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  WHAT IS A THRESHOLD?                                                        │
│  ────────────────────                                                        │
│  A dollar amount above which items must be capitalized.                     │
│  Items below threshold are expensed.                                        │
│                                                                              │
│  ILLUSTRATIVE THRESHOLDS (set your own with your CPA):                      │
│  ───────────────────                                                         │
│  Small Contractor:    $500 - $1,000                                         │
│  Mid-Size Contractor: $1,000 - $2,500                                       │
│  Large Contractor:    $2,500 - $5,000                                       │
│                                                                              │
│  IRS DE MINIMIS SAFE HARBOR (per invoice or item, annual election):         │
│  ────────────────────────────                                               │
│  • WITH an applicable financial statement (AFS): up to $5,000               │
│  • WITHOUT an AFS: up to $2,500                                             │
│  • AFS generally means AUDITED. A review or compilation is not an AFS.      │
│  • Policy must be in place at the START of the tax year; put it in          │
│    writing (required with an AFS)                                           │
│  • Must expense the same items on your books                                │
│                                                                              │
│  EXAMPLE POLICY:                                                             │
│  ─────────────────────────────────────────────────────────────────────────  │
│  "All equipment, tools, and furniture with a cost of more than $2,500       │
│   and a useful life greater than one year shall be capitalized.             │
│   Items costing $2,500 or less, or with a useful life of one year or        │
│   less, shall be expensed in the period of purchase."                       │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Threshold Decision Framework

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    CAPITALIZE OR EXPENSE DECISION TREE                       │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│                      ┌───────────────┐                                       │
│                      │  Purchase or  │                                       │
│                      │  Expenditure  │                                       │
│                      └───────┬───────┘                                       │
│                              │                                               │
│                              ▼                                               │
│                 ┌────────────────────────┐                                   │
│                 │  Useful life > 1 year? │                                   │
│                 └───────────┬────────────┘                                   │
│                     │               │                                        │
│                   YES              NO                                        │
│                     │               │                                        │
│                     ▼               ▼                                        │
│         ┌────────────────┐   ┌─────────────┐                                │
│         │ Cost > your    │   │  EXPENSE    │                                │
│         │ threshold?     │   └─────────────┘                                │
│         └───────┬────────┘                                                  │
│             │         │                                                      │
│           YES        NO                                                      │
│             │         │                                                      │
│             ▼         ▼                                                      │
│     ┌─────────────┐  ┌─────────────┐                                        │
│     │ CAPITALIZE  │  │  EXPENSE    │                                        │
│     │ as Fixed    │  │  (De minimis│                                        │
│     │ Asset       │  │  safe harbor│                                        │
│     └─────────────┘  └─────────────┘                                        │
│                                                                              │
│  ADDITIONAL CONSIDERATIONS:                                                  │
│  • Land is ALWAYS capitalized (never depreciated)                           │
│  • Land improvements are capitalized and depreciated                        │
│  • Vehicles almost always exceed threshold                                  │
│  • Repairs/maintenance generally expensed                                   │
│  • Improvements/betterments generally capitalized                           │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Equipment Capitalization

### Types of Construction Equipment

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    EQUIPMENT CLASSIFICATION                                  │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  HEAVY EQUIPMENT (Almost always capitalize)                                  │
│  ────────────────────────────────────────                                    │
│  • Excavators, backhoes, loaders                                            │
│  • Cranes, forklifts                                                        │
│  • Bulldozers, graders                                                       │
│  • Concrete pumps, mixers                                                   │
│  • Scaffolding systems                                                       │
│  Typical cost: $25,000 - $500,000+                                          │
│  Useful life: 5-15 years                                                    │
│                                                                              │
│  VEHICLES (Almost always capitalize)                                         │
│  ──────────────────────────────────                                          │
│  • Trucks, vans                                                              │
│  • Trailers                                                                  │
│  • Service vehicles                                                          │
│  Typical cost: $25,000 - $100,000+                                          │
│  Useful life: 5-7 years                                                     │
│                                                                              │
│  POWER TOOLS (May capitalize or expense)                                     │
│  ───────────────────────────────────────                                     │
│  • Table saws, miter saws                                                   │
│  • Compressors                                                               │
│  • Generators                                                                │
│  • Laser levels, total stations                                             │
│  Typical cost: $500 - $5,000                                                │
│  Decision: Compare to threshold                                              │
│                                                                              │
│  HAND TOOLS (Usually expense)                                                │
│  ────────────────────────────                                                │
│  • Drills, drivers, saws                                                    │
│  • Hand tools, levels                                                        │
│  • Safety equipment                                                          │
│  Typical cost: Under $500 each                                              │
│  Decision: Expense as small tools                                           │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### What to Include in Capitalized Cost

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    CAPITALIZED EQUIPMENT COST                                │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  INCLUDE IN CAPITALIZED COST:                                                │
│  ─────────────────────────────                                               │
│  ✅ Purchase price                                                          │
│  ✅ Sales tax                                                                │
│  ✅ Delivery/freight                                                        │
│  ✅ Installation                                                             │
│  ✅ Initial setup/testing                                                   │
│  ✅ Modifications needed to put in service                                  │
│  ✅ Permits/fees required for purchase                                      │
│                                                                              │
│  DO NOT INCLUDE (Expense separately):                                        │
│  ─────────────────────────────────────                                       │
│  ❌ Extended warranties (may capitalize separately)                         │
│  ❌ Training                                                                 │
│  ❌ Insurance                                                                │
│  ❌ Fuel/operating costs                                                    │
│  ❌ Regular maintenance                                                      │
│                                                                              │
│  EXAMPLE:                                                                    │
│  ─────────────────────────────────────────────────────────────────────────  │
│                                                                              │
│  Backhoe Purchase:                                                           │
│  Purchase price:              $65,000                                       │
│  Sales tax (8%):               $5,200                                       │
│  Delivery:                       $800                                       │
│  Quick-attach bucket:          $2,500                                       │
│  ─────────────────────────────────────                                       │
│  TOTAL CAPITALIZED COST:      $73,500                                       │
│                                                                              │
│  Expenses (not capitalized):                                                │
│  Extended warranty:            $1,500 (expense or amortize)                 │
│  Operator training:              $500 (expense)                             │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Materials Handling

### Job Materials vs. Inventory

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    MATERIALS ACCOUNTING                                      │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  OPTION 1: DIRECT JOB COSTING (Most Contractors)                            │
│  ────────────────────────────────────────────────                            │
│  Materials purchased for specific job → Expense to job immediately          │
│                                                                              │
│  Example: Buy $5,000 lumber for Smith job                                   │
│  Entry: Debit Materials Expense (51100) / Project: Smith                    │
│         Credit Accounts Payable                                              │
│                                                                              │
│  Pros: Simple, matches cost to job, no inventory tracking                   │
│  Cons: May overstate expenses if material not yet used                      │
│                                                                              │
│  ─────────────────────────────────────────────────────────────────────────  │
│                                                                              │
│  OPTION 2: INVENTORY SYSTEM                                                  │
│  ────────────────────────────                                                │
│  Materials purchased → Inventory asset → Expense when used                  │
│                                                                              │
│  Example: Buy $5,000 lumber into inventory                                  │
│  Entry 1: Debit Inventory Asset / Credit AP                                 │
│  Entry 2: When used on job: Debit Material Expense / Credit Inventory       │
│                                                                              │
│  Pros: Accurate WIP, tracks material on hand                                │
│  Cons: More complex, requires inventory management                          │
│                                                                              │
│  ─────────────────────────────────────────────────────────────────────────  │
│                                                                              │
│  RECOMMENDATION FOR MOST CONTRACTORS:                                        │
│  Use Direct Job Costing unless you:                                          │
│  • Maintain significant material inventory                                   │
│  • Need precise WIP calculations                                            │
│  • Have staff to manage inventory system                                    │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Work in Progress Materials

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    WIP MATERIALS CONSIDERATION                               │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  ISSUE: Materials on job site not yet installed                             │
│                                                                             │
│  Scenario:                                                                  │
│  • $50,000 of windows delivered to job site                                 │
│  • Windows sitting on site, not yet installed                               │
│  • Job is 40% complete                                                      │
│                                                                             │
│  GAAP TREATMENT (ASC 606), ask in this order:                               │
│                                                                             │
│  1. Does the CUSTOMER control the windows yet?                              │
│     NO  → They are your inventory. Leave them out of cost to date.          │
│     YES → Go to question 2.                                                 │
│                                                                             │
│  2. Would counting them distort progress? A separate method may apply       │
│     when ALL of these are true (ASC 606-10-55-21(b)):                       │
│     • They are not a distinct promise in the contract                       │
│     • The customer gets control well before installation                    │
│     • Their cost is significant to total expected cost                      │
│     • You bought them from a third party and did not design or make them    │
│                                                                             │
│     ALL YES → Remove their cost from BOTH sides of % complete, and          │
│               recognize revenue equal to their cost (zero margin)           │
│     ANY NO  → Include them in cost to date as usual                         │
│                                                                             │
│  PRACTICAL APPROACH FOR QBO:                                                │
│  ─────────────────────────────────────────────────────────────────────────  │
│  1. Code the bill to the job when received                                  │
│  2. At month-end, list materials on hand but not installed, by job          │
│  3. Adjust the WIP schedule for the items the test above pulls out          │
│                                                                             │
│  Counting large uninstalled deliveries as progress overstates % complete    │
│  and earned revenue. Sureties and auditors look for this.                   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## IRS Safe Harbors

### De Minimis Safe Harbor

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    DE MINIMIS SAFE HARBOR ELECTION                           │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  WHAT IT IS:                                                                 │
│  ───────────                                                                 │
│  IRS allows immediate expensing of items below certain thresholds           │
│  instead of capitalizing and depreciating.                                  │
│                                                                              │
│  THRESHOLDS:                                                                 │
│  ───────────                                                                 │
│  • WITH an applicable financial statement (AFS): $5,000 per item/invoice    │
│  • WITHOUT an AFS: $2,500 per item/invoice                                  │
│  • An AFS is generally a CPA-AUDITED statement (or one filed with the       │
│    SEC or certain agencies). Reviewed statements do not qualify.            │
│                                                                             │
│  REQUIREMENTS:                                                              │
│  ─────────────                                                              │
│  1. Accounting policy in place at the beginning of the tax year             │
│     (must be written if you have an AFS; write it down either way)          │
│  2. Policy states threshold amount                                          │
│  3. All or nothing: an item over the limit gets no partial safe harbor      │
│  4. Expense the same items on your books                                    │
│                                                                              │
│  HOW TO ELECT:                                                               │
│  ─────────────                                                               │
│  Attach statement to tax return:                                            │
│  "Under Treas. Reg. 1.263(a)-1(f), [Company Name] elects to apply          │
│   the de minimis safe harbor for the taxable year [Year]."                 │
│                                                                              │
│  EXAMPLE POLICY:                                                             │
│  ─────────────────────────────────────────────────────────────────────────  │
│                                                                              │
│  ABC Construction, LLC                                                       │
│  Capitalization Policy                                                       │
│  Effective: January 1, 20__ (adopt BEFORE the year starts)                  │
│                                                                              │
│  "ABC Construction, LLC has established a policy to expense amounts         │
│   paid for the acquisition or production of property when the amount        │
│   paid per item does not exceed $2,500. This policy applies to all          │
│   property including materials, supplies, equipment, and tools.             │
│   Property with a cost exceeding $2,500 and a useful life of more           │
│   than 12 months shall be capitalized and depreciated."                     │
│                                                                              │
│  Approved: _____________ Date: __________                                   │
│            (Owner/Officer)                                                   │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

Sources: [IRS tangible property regulations FAQ](https://www.irs.gov/businesses/small-businesses-self-employed/tangible-property-final-regulations), [Treas. Reg. 1.263(a)-1(f)](https://www.law.cornell.edu/cfr/text/26/1.263(a)-1).

### Section 179 Deduction

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    SECTION 179 DEDUCTION                                     │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  WHAT IT IS:                                                                 │
│  ───────────                                                                 │
│  Allows immediate deduction of cost of qualifying property instead          │
│  of depreciating over multiple years.                                       │
│                                                                              │
│  LIMITS (verify annually):                                                  │
│  ──────────────────────────────                                             │
│                          Tax year 2025   Tax year 2026   Tax year 2027      │
│  Maximum deduction:      $2,500,000      $2,560,000      $2,640,000         │
│  Phase-out starts at:    $4,000,000      $4,090,000      $4,230,000         │
│  Heavy SUV cap:             $31,300         $32,000         $33,100         │
│                                                                             │
│  • Phase-out: the limit drops $1 for each $1 of purchases over the start    │
│  • Limited to business taxable income; the excess carries forward           │
│  • Must be used more than 50% for business                                  │
│  • States may set lower limits                                              │
│                                                                              │
│  QUALIFYING PROPERTY:                                                        │
│  ────────────────────                                                        │
│  ✅ Tangible personal property (equipment, vehicles, furniture)             │
│  ✅ Certain computer software                                               │
│  ✅ Qualified improvement property                                          │
│  ❌ Land                                                                     │
│  ❌ Buildings (except qualified improvements, roofs, HVAC, fire,            │
│     alarm, and security systems on nonresidential buildings)                │
│  ❌ Inventory                                                                │
│                                                                              │
│  CONSTRUCTION EXAMPLE:                                                       │
│  ─────────────────────────────────────────────────────────────────────────  │
│                                                                              │
│  ABC Construction buys:                                                      │
│  Backhoe:      $75,000                                                      │
│  Truck:        $55,000                                                      │
│  Trailer:      $15,000                                                      │
│  Total:       $145,000                                                      │
│                                                                              │
│  Without 179: Depreciate over 5-7 years                                     │
│  With 179: Deduct full $145,000 in year 1 (if income allows)                │
│                                                                              │
│  ⚠️ BOOK VS TAX:                                                            │
│  For financial statements, you may still need to depreciate                 │
│  (especially if bonding or banking requires GAAP)                           │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

Sources: [Rev. Proc. 2025-32 (2026)](https://www.irs.gov/pub/irs-drop/rp-25-32.pdf), [Rev. Proc. 2026-35 (2027)](https://www.irs.gov/pub/irs-drop/rp-26-35.pdf), [Form 4562 instructions](https://www.irs.gov/instructions/i4562).

### Bonus Depreciation

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    BONUS DEPRECIATION                                        │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  WHAT IT IS:                                                                 │
│  ───────────                                                                 │
│  Additional first-year depreciation deduction on qualifying property.       │
│                                                                              │
│  CURRENT RATE: 100%, permanent, for property ACQUIRED after                 │
│  January 19, 2025 (Public Law 119-21)                                       │
│  ─────────────────────────────                                              │
│  The written binding contract date controls, not only the delivery date.    │
│                                                                             │
│  Acquired BEFORE January 20, 2025, by year placed in service:               │
│  2023: 80%    2024: 60%    2025: 40%    2026: 20%    2027+: 0%              │
│                                                                              │
│  KEY DIFFERENCES FROM 179:                                                   │
│  ──────────────────────────                                                  │
│  • No income limitation (can create tax loss)                               │
│  • No dollar cap                                                             │
│  • Applies automatically (can elect out)                                    │
│  • Can be used on new AND used property (used must be new to you)           │
│  • Many states do not follow federal bonus; check before you plan           │
│                                                                              │
│  EXAMPLE (bought and placed in service in 2026):                            │
│  ─────────────────────────────────────────────────────────────────────────  │
│                                                                             │
│  Equipment cost: $100,000 (5-year property)                                 │
│  Bonus depreciation (100%):   $100,000                                      │
│  Year 1 total deduction:      $100,000                                      │
│  Remaining to depreciate:           $0                                      │
│                                                                             │
│  SAME MACHINE, binding contract signed before January 20, 2025,             │
│  placed in service in 2026 (20% rate, half-year convention):                │
│  Bonus depreciation (20%):     $20,000                                      │
│  Regular depreciation:         $16,000 (20% of $80,000)                     │
│  Year 1 total deduction:       $36,000                                      │
│  Remaining to depreciate:      $64,000 over years 2-6                       │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

Sources: [IRS Notice 2026-11](https://www.irs.gov/pub/irs-drop/n-26-11.pdf), [IRS Publication 946](https://www.irs.gov/pub/irs-pdf/p946.pdf).

---

## Recording in QBO

### Capitalizing Equipment

**Step-by-Step:**

```
1. Create Fixed Asset Account (if needed)
   Navigation: ⚙️ → Chart of accounts → New (or All apps → Accounting)

   Account Type: Fixed Assets
   Detail Type: Machinery & Equipment
   Name: 15400 - Equipment - Heavy
   
   (Also create accumulated depreciation account)
   Account Type: Fixed Assets
   Detail Type: Accumulated Depreciation
   Name: 15450 - Accum Depr - Heavy Equipment

2. Record Equipment Purchase

   OPTION A: Paid by Check
   Navigation: + Create → Check
   
   Pay to: Equipment Vendor
   Account: 15400 Equipment - Heavy
   Amount: $73,500 (full capitalized cost)
   Memo: 2024 CAT 420 Backhoe SN: ABC123
   
   OPTION B: Financed/Note
   Navigation: + Create → Journal entry
   
   Debit: 15400 Equipment - Heavy        $73,500
   Credit: 27400 Note Payable - Equipment Loans  $73,500
   Memo: 2024 CAT 420 Backhoe, financed through CAT Financial

3. Set Up Depreciation
   Navigation: Use recurring journal entry or manual monthly entry
   
   Debit: 62600 Depreciation - Equipment  $815.48
   Credit: 15450 Accum Depr - Heavy Equip $815.48
   Memo: Monthly depreciation - 2024 Backhoe
   (($73,500 cost - $5,000 salvage) / 84 months)
```

### Recording Small Tools (Expense)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│  BILL - Tool Supplier                                     [Save] [Cancel]   │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Vendor: ABC Tool Supply                                                     │
│  Bill date: 03/15/2024           Due date: 04/14/2024                       │
│                                                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │ Category Details                                                    │    │
│  ├─────────────────┬─────────────────────────────┬────────────────────┤    │
│  │ ACCOUNT         │ DESCRIPTION                 │ AMOUNT             │    │
│  ├─────────────────┼─────────────────────────────┼────────────────────┤    │
│  │ 62800 Small     │ Dewalt 20V Drill Kit       │ $299.00            │    │
│  │ Tools - Shop    │                             │                    │    │
│  │ Class: OVERHEAD │                             │                    │    │
│  ├─────────────────┼─────────────────────────────┼────────────────────┤    │
│  │ 62800 Small     │ Circular Saw               │ $189.00            │    │
│  │ Tools - Shop    │                             │                    │    │
│  │ Class: OVERHEAD │                             │                    │    │
│  ├─────────────────┴─────────────────────────────┼────────────────────┤    │
│  │                                       TOTAL:  │ $488.00            │    │
│  └───────────────────────────────────────────────┴────────────────────┘    │
│                                                                              │
│  Note: Items at or under $2,500 - expensed per de minimis policy            │
│  Bought for one job? Use 54400 Small Tools - Job and select the project.    │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Fixed Asset Sub-Register

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    FIXED ASSET TRACKING                                      │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  QBO ADVANCED has a Fixed assets feature: it stores the asset, builds       │
│  the book depreciation schedule, and posts the monthly entries.             │
│  Simple Start, Essentials, and Plus do not. On those plans, use:            │
│                                                                              │
│  OPTION 1: SPREADSHEET SUB-REGISTER                                          │
│  ───────────────────────────────────                                         │
│  Maintain Excel/Sheets with:                                                │
│  • Asset description                                                         │
│  • Serial number                                                             │
│  • Purchase date                                                             │
│  • Cost                                                                      │
│  • Depreciation method                                                       │
│  • Useful life                                                               │
│  • Monthly depreciation                                                      │
│  • Accumulated depreciation                                                  │
│  • Net book value                                                            │
│                                                                              │
│  OPTION 2: QBO CUSTOM FIELDS                                                │
│  ─────────────────────────────────────                                      │
│  Add custom fields to transactions (Plus: 4, Advanced: 12 each):            │
│  • Asset ID                                                                 │
│  • Serial Number                                                            │
│                                                                              │
│  OPTION 3: THIRD-PARTY APP                                                   │
│  ────────────────────────                                                    │
│  • Asset Panda                                                               │
│  • Asset Tiger                                                               │
│  • Confirm current QBO integration with the vendor                          │
│                                                                              │
│  Sample at 3/31/2024 (full month taken in the month of purchase):           │
│  ─────────────────────────────────────────────────────────────────────────  │
│  ID    │Description        │Purchase│ Cost   │Life│Mo Depr│Accum   │NBV    │
│  ──────┼───────────────────┼────────┼────────┼────┼───────┼────────┼───────│
│  EQ001 │2024 CAT 420       │01/15/24│$73,500 │84  │$815   │$2,446  │$71,054│  │
│  EQ002 │2022 Ford F-250    │03/10/22│$55,000 │60  │$917   │$22,917 │$32,083│  │
│  EQ003 │Trailer 20ft       │06/01/23│$8,500  │84  │$101   │$1,012  │$7,488 │  │
│                                                                             │
│  EQ001 uses $5,000 salvage value; the others use none.                      │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

Source: [Fixed assets in QuickBooks Online Advanced](https://quickbooks.intuit.com/learn-support/en-us/help-article/fixed-assets/add-manage-fixed-assets-quickbooks-online-advanced/L19788yU0_US_en_US).

---

## Depreciation Methods

### Common Methods for Construction

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    DEPRECIATION METHODS                                      │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  STRAIGHT-LINE (Most Common for Books)                                       │
│  ─────────────────────────────────────                                       │
│  Formula: (Cost - Salvage) / Useful Life                                    │
│                                                                              │
│  Example: $73,500 backhoe, 7-year life, $5,000 salvage                      │
│  Annual: ($73,500 - $5,000) / 7 = $9,786/year                               │
│  Monthly: $815.48                                                           │
│                                                                              │
│  MACRS (Required for Tax)                                                    │
│  ────────────────────────                                                    │
│  Modified Accelerated Cost Recovery System                                   │
│  IRS specified rates by asset class                                          │
│                                                                              │
│  5-Year Property (vehicles, computers, equipment):                           │
│  Year 1: 20% (half-year convention)                                         │
│  Year 2: 32%                                                                 │
│  Year 3: 19.2%                                                               │
│  Year 4: 11.52%                                                              │
│  Year 5: 11.52%                                                              │
│  Year 6: 5.76%                                                               │
│                                                                              │
│  7-Year Property (furniture, some equipment):                                │
│  Year 1: 14.29%                                                              │
│  Year 2: 24.49%                                                              │
│  Year 3: 17.49%                                                              │
│  Year 4: 12.49%                                                              │
│  Year 5: 8.93%                                                               │
│  Year 6: 8.92%                                                               │
│  Year 7: 8.93%                                                               │
│  Year 8: 4.46%                                                               │
│                                                                              │
│  BOOK VS TAX DEPRECIATION:                                                   │
│  ─────────────────────────                                                   │
│  Many contractors use:                                                       │
│  • Straight-line for financial statements (bonding, banking)                │
│  • MACRS + 179/Bonus for tax returns                                        │
│  This creates book-tax differences requiring tracking                       │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Recording Monthly Depreciation

```
┌─────────────────────────────────────────────────────────────────────────────┐
│  JOURNAL ENTRY - Monthly Depreciation                                        │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Date: 03/31/2024              Entry No: JE-2024-0045                       │
│                                                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │ ACCOUNT                        │ DEBIT      │ CREDIT     │ CLASS   │    │
│  ├────────────────────────────────┼────────────┼────────────┼─────────┤    │
│  │ 62600 Depreciation - Equipment │ $2,500.00  │            │ EQUIP   │    │
│  │ 15450 Accum Depr - Heavy Equip │            │ $2,500.00  │         │    │
│  └────────────────────────────────┴────────────┴────────────┴─────────┘    │
│                                                                              │
│  Memo: March 2024 depreciation - all equipment per schedule                 │
│                                                                              │
│  Attachments: [March Depreciation Schedule.xlsx]                            │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘

TIP: Create as RECURRING JOURNAL ENTRY
Navigation: ⚙️ → Recurring transactions → New → Journal entry
Set to Monthly, automatic posting
```

---

## Job Cost Allocation

### Allocating Equipment to Jobs

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    EQUIPMENT COST ALLOCATION TO JOBS                         │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  CHALLENGE:                                                                  │
│  You own equipment that works on multiple jobs.                             │
│  How do you charge jobs for equipment use?                                  │
│                                                                              │
│  METHOD 1: INTERNAL EQUIPMENT RATE                                           │
│  ──────────────────────────────────                                          │
│  Calculate hourly/daily rate and charge jobs                                │
│                                                                              │
│  Rate Calculation:                                                           │
│  Annual ownership cost: $15,000 (depr + insurance + major repairs)          │
│  Annual operating cost: $8,000 (fuel + maintenance)                         │
│  Total annual cost: $23,000                                                  │
│  Estimated annual hours: 1,200                                               │
│  Internal rate: $23,000 / 1,200 = $19.17/hour                               │
│                                                                              │
│  Job Usage: Backhoe on Smith job for 40 hours                               │
│  Charge to job: 40 × $19.17 = $766.80                                       │
│                                                                              │
│  Journal Entry:                                                              │
│  Debit: 54100 Equipment - Owned Charges  $766.80  Project: Smith            │
│  Credit: 62900 Equip Costs Applied to Jobs $766.80 (no project)             │
│  The credit side offsets the depreciation, fuel, and repairs you already    │
│  expensed. Do not credit customer revenue: you have not billed anyone.      │
│                                                                              │
│  METHOD 2: PRO-RATA BY REVENUE (least accurate)                             │
│  ─────────────────────────────                                               │
│  Allocate depreciation based on job revenue percentage                      │
│                                                                              │
│  Total depreciation: $2,500/month                                           │
│  Smith revenue: 40% of month                                                │
│  Smith charge: $1,000                                                        │
│                                                                              │
│  METHOD 3: ACTUAL TRACKING                                                   │
│  ──────────────────────────                                                  │
│  Track actual fuel, maintenance by job                                       │
│  Depreciation allocated by hours                                             │
│                                                                              │
│  See the Equipment Allocation Tutorial (link under Next Steps)              │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Best Practices and Common Mistakes

### Best Practices

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    CAPITALIZATION BEST PRACTICES                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  1. DOCUMENT YOUR POLICY                                                     │
│     • Written capitalization threshold policy                               │
│     • Signed by owner/officer                                               │
│     • Dated at beginning of tax year                                        │
│     • Apply consistently                                                     │
│                                                                              │
│  2. TRACK ASSETS SYSTEMATICALLY                                              │
│     • Maintain fixed asset register (spreadsheet or software)               │
│     • Record serial numbers, locations                                      │
│     • Update for additions and disposals                                    │
│                                                                              │
│  3. RECONCILE REGULARLY                                                      │
│     • Monthly: Depreciation posting                                          │
│     • Annually: Physical inventory of assets                                │
│     • Match register to QBO balance                                         │
│                                                                              │
│  4. CONSIDER BOOK VS TAX                                                     │
│     • Understand when they differ                                           │
│     • Track differences for tax prep                                        │
│     • Bonding/banking may require GAAP books                                │
│                                                                              │
│  5. INCLUDE ALL COSTS                                                        │
│     • Don't forget sales tax, freight, installation                         │
│     • Document cost components                                              │
│                                                                              │
│  6. REVIEW ANNUALLY                                                          │
│     • Check threshold appropriateness                                       │
│     • Update for inflation                                                  │
│     • Verify IRS limits                                                     │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Common Mistakes

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    COMMON MISTAKES TO AVOID                                  │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ❌ MISTAKE 1: Inconsistent threshold application                           │
│     Example: Capitalize $1,500 saw but expense $2,000 tool                  │
│     Fix: Apply threshold consistently to all purchases                      │
│                                                                              │
│  ❌ MISTAKE 2: No policy in place before the year starts                    │
│     Risk: Can't use de minimis safe harbor for that year                    │
│     Fix: Adopt and date the policy by the first day of the tax year         │
│                                                                              │
│  ❌ MISTAKE 3: Forgetting sales tax/freight in cost                        │
│     Example: Capitalize $50,000 but ignore $4,500 sales tax                │
│     Fix: Include ALL costs to acquire and put in service                   │
│                                                                              │
│  ❌ MISTAKE 4: Not tracking asset details                                   │
│     Problem: Can't identify assets for sale, insurance, or disposal        │
│     Fix: Maintain register with descriptions, serial numbers               │
│                                                                              │
│  ❌ MISTAKE 5: Mixing repair and improvement                                │
│     Example: Engine rebuild expensed when it should be capitalized         │
│     Rule: Repairs (maintain) = expense; Improvements (better) = capitalize │
│                                                                              │
│  ❌ MISTAKE 6: Forgetting depreciation entries                              │
│     Problem: Assets on books but no depreciation recorded                  │
│     Fix: Set up recurring monthly depreciation entry                       │
│                                                                              │
│  ❌ MISTAKE 7: Not disposing sold/scrapped assets                           │
│     Problem: Balance sheet shows assets you no longer own                  │
│     Fix: Record disposal entry removing cost and accumulated depr          │
│                                                                              │
│  ❌ MISTAKE 8: Expensing everything for "tax benefit"                       │
│     Problem: Understates assets, overstates expenses                       │
│     Risk: Bonding/banking issues, audit problems                           │
│     Fix: Follow proper capitalization rules                                │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Quick Reference

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    CAPITALIZATION QUICK REFERENCE                            │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  DE MINIMIS LIMIT (no applicable/audited financial statement): $2,500       │
│                                                                              │
│  CAPITALIZE IF:                                                              │
│  • Cost > $2,500 AND                                                        │
│  • Useful life > 1 year                                                     │
│                                                                              │
│  EXPENSE IF:                                                                 │
│  • Cost ≤ $2,500 OR                                                         │
│  • Useful life ≤ 1 year                                                     │
│                                                                              │
│  INCLUDE IN CAPITALIZED COST:                                                │
│  ✅ Purchase price                                                          │
│  ✅ Sales tax                                                                │
│  ✅ Delivery/freight                                                        │
│  ✅ Installation                                                             │
│                                                                              │
│  TAX ACCELERATION OPTIONS:                                                  │
│  • Section 179: up to $2,560,000 (2026); $2,640,000 (2027)                  │
│  • Bonus: 100% if acquired after January 19, 2025                           │
│                                                                              │
│  TYPICAL DEPRECIATION LIVES:                                                 │
│  • Vehicles: 5 years                                                        │
│  • Construction equipment: 5 years for tax; 5-15 for books                  │
│  • Buildings: 39 years (commercial)                                         │
│                                                                              │
│  REQUIRED DOCUMENTATION:                                                     │
│  • Written capitalization policy                                            │
│  • Fixed asset register                                                     │
│  • Monthly depreciation schedule                                            │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Next Steps

With capitalization understanding:
- [Equipment Allocation Tutorial](../tutorials/07-equipment-allocation.md) - Job cost allocation
- [Chart of Accounts](../templates/09-chart-of-accounts.md) - Asset account setup
- [GAAP Principles](../reference/12-gaap-principles.md) - Accounting standards

---

*[Back to Main Guide](../../README.md)*
