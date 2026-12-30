# Chart of Accounts Templates for Construction Companies

## Overview

A well-designed Chart of Accounts (COA) is the foundation of construction accounting. This chapter provides ready-to-use templates that can be imported or manually created in QuickBooks Online.

> **QBO menus (December 2026):** the old **+ New** button is now **+ Create**, and Chart of Accounts, Projects, Expenses and Sales sit under **All apps**. Layouts vary by account; if a path below does not match your screen, use the search bar.

> **Account limits:** QBO Plus allows 250 accounts; Advanced is unlimited ([Intuit usage limits](https://quickbooks.intuit.com/learn-support/en-us/help-article/intuit-subscriptions/learn-usage-limits-quickbooks-online/L6THMltE4_US_en_US)). Template 1 uses close to 200, so do not add an account for each job. Use Projects for jobs.

---

## Why a Construction-Specific COA Matters

### The Problem with Default COA

QBO's default chart of accounts is designed for generic businesses:
- No distinction between direct costs and overhead
- Missing construction-specific categories
- Doesn't support job costing analysis
- Poor alignment with industry standards

### Benefits of Construction COA

A properly structured construction COA enables:
- Job profitability analysis by cost category
- WIP schedule preparation
- Bonding company reporting
- Comparison to industry benchmarks
- Tax preparation efficiency

---

## COA Structure Philosophy

### Account Numbering Logic

```
ACCOUNT NUMBERING SYSTEM:

1XXXX - ASSETS
  10XXX - Cash
  11XXX - Receivables
  12XXX - Other Current Assets
  15XXX - Fixed Assets
  
2XXXX - LIABILITIES
  20XXX - Current Liabilities
  24XXX - Other Current Liabilities
  26XXX-28XXX - Long-Term Liabilities

3XXXX - EQUITY
  30XXX - Owner's Equity
  32XXX - Retained Earnings

4XXXX - INCOME
  40XXX - Contract Revenue
  45XXX - Other Income

5XXXX - COST OF GOODS SOLD (Direct Costs)
  50XXX - Direct Labor
  51XXX - Materials
  52XXX-53XXX - Subcontractors
  54XXX - Equipment (Direct)
  55XXX - Other Direct Costs

6XXXX - OPERATING EXPENSES (Overhead)
  60XXX - Salaries & Wages (Non-Direct)
  61XXX - Facilities
  62XXX - Vehicles & Equipment (Non-Direct)
  63XXX - Office & Admin
  64XXX - Insurance & Bonding
  65XXX - Professional Services
  66XXX - Marketing & Business Development
  67XXX - Other Operating
  
7XXXX - OTHER INCOME/EXPENSE
  70XXX - Interest
  75XXX - Other
```

---

## Template 1: General Contractor (Full-Service)

### For: General contractors performing residential and commercial work with subcontractors

```
CHART OF ACCOUNTS - GENERAL CONTRACTOR

═══════════════════════════════════════════════════════════════════════════════
ASSETS
═══════════════════════════════════════════════════════════════════════════════

CURRENT ASSETS
10000  Checking - Operating
10100  Checking - Payroll
10200  Savings
10300  Money Market
10500  Petty Cash
11000  Accounts Receivable
11100  ↳ Trade Receivables
11200  Retention Receivable (Other Current Assets type, NOT A/R type)
11500  Allowance for Credit Losses (contra)
12000  Inventory - Materials
12100  Work in Progress (if applicable)
12500  Costs in Excess of Billings
12600  Employee Advances
12700  Prepaid Expenses
12710  ↳ Prepaid Insurance
12720  ↳ Prepaid Rent
12800  Deposits

FIXED ASSETS
15000  Land
15100  Buildings
15150  Accumulated Depreciation - Buildings (contra)
15200  Leasehold Improvements
15250  Accumulated Depreciation - Leasehold (contra)
15300  Vehicles
15350  Accumulated Depreciation - Vehicles (contra)
15400  Equipment - Heavy
15450  Accumulated Depreciation - Heavy Equip (contra)
15500  Equipment - Small/Office
15550  Accumulated Depreciation - Small Equip (contra)
15600  Furniture & Fixtures
15650  Accumulated Depreciation - F&F (contra)

OTHER ASSETS
17000  Right-of-Use Assets - Leases (GAAP statements, ASC 842)
18000  Security Deposits
18500  Goodwill
18600  Organization Costs (tax/income-tax basis only; GAAP expenses these)

═══════════════════════════════════════════════════════════════════════════════
LIABILITIES
═══════════════════════════════════════════════════════════════════════════════

CURRENT LIABILITIES
20000  Accounts Payable
20100  ↳ Trade Payables
20200  Retention Payable (Other Current Liabilities type, NOT A/P type)
21000  Credit Cards Payable
22000  Accrued Liabilities
22100  ↳ Accrued Wages
22200  ↳ Accrued Payroll Taxes
22300  ↳ Accrued Vacation
22400  ↳ Accrued Interest
23000  Payroll Liabilities
23100  ↳ Federal Withholding
23200  ↳ State Withholding
23300  ↳ FICA Payable
23400  ↳ 401(k) Payable
24000  Sales Tax Payable
24100  Use Tax Payable
24500  Billings in Excess of Costs
24600  Provision for Losses on Contracts
25000  Current Portion - Long Term Debt
25500  Current Portion - Lease Liabilities (GAAP, ASC 842)

LONG-TERM LIABILITIES
26000  Lease Liabilities - Long-Term (GAAP, ASC 842)
27000  Notes Payable
27100  Note - Bank Line of Credit (its own Other Current Liability account, not a sub of 27000,
       unless the agreement matures more than one year out)
27200  ↳ Note - Term Loan
27300  ↳ Note - Vehicle Loans
27400  ↳ Note - Equipment Loans
28000  Deferred Tax Liability

═══════════════════════════════════════════════════════════════════════════════
EQUITY
═══════════════════════════════════════════════════════════════════════════════

30000  Owner's Capital / Common Stock
30500  Additional Paid-In Capital
31000  Owner's Draw / Distributions
32000  Retained Earnings

═══════════════════════════════════════════════════════════════════════════════
INCOME
═══════════════════════════════════════════════════════════════════════════════

40000  Contract Revenue
40100  ↳ Labor Revenue
40200  ↳ Materials Revenue
40300  ↳ Subcontractor Revenue
40400  ↳ Equipment Revenue
40500  ↳ Other Contract Revenue
40600  Change Order Revenue
40900  WIP Revenue Adjustment
41000  Service Revenue (non-contract)
42000  T&M Revenue
45000  Other Income
45100  ↳ Equipment Rental Income
45200  ↳ Scrap/Salvage Sales
45300  ↳ Rebates & Discounts
45400  ↳ Miscellaneous Income

═══════════════════════════════════════════════════════════════════════════════
COST OF GOODS SOLD (DIRECT COSTS)
═══════════════════════════════════════════════════════════════════════════════

50000  DIRECT LABOR
50100  ↳ Labor - Wages
50110    ↳ Labor - Regular
50120    ↳ Labor - Overtime
50130    ↳ Labor - Premium/Holiday
50200  ↳ Payroll Taxes - Direct
50300  ↳ Workers Comp - Direct
50400  ↳ Benefits - Direct
50500  ↳ Union Dues/Fringes

51000  DIRECT MATERIALS
51100  ↳ Lumber & Framing
51200  ↳ Concrete & Masonry
51300  ↳ Electrical Materials
51400  ↳ Plumbing Materials
51500  ↳ HVAC Materials
51600  ↳ Roofing Materials
51700  ↳ Finishes & Trim
51800  ↳ Hardware & Fasteners
51900  ↳ Other Materials

52000  SUBCONTRACTORS
52100  ↳ Sub - Excavation/Sitework
52200  ↳ Sub - Concrete
52300  ↳ Sub - Steel/Structural
52400  ↳ Sub - Framing
52500  ↳ Sub - Roofing
52600  ↳ Sub - Electrical
52700  ↳ Sub - Plumbing
52800  ↳ Sub - HVAC
52900  ↳ Sub - Drywall
53000  ↳ Sub - Painting
53100  ↳ Sub - Flooring
53200  ↳ Sub - Landscaping
53300  ↳ Sub - Other Trades

54000  EQUIPMENT - DIRECT
54100  ↳ Equipment - Owned Charges
54200  ↳ Equipment - Rental
54300  ↳ Equipment - Fuel (Job)
54400  ↳ Small Tools - Job

55000  OTHER DIRECT COSTS
55100  ↳ Permits & Fees
55200  ↳ Testing & Inspection
55300  ↳ Job Site Utilities
55400  ↳ Job Site Security
55500  ↳ Bonds - Job Specific
55600  ↳ Insurance - Job Specific
55700  ↳ Temporary Facilities
55800  ↳ Safety Equipment
55900  ↳ Miscellaneous Direct
55950  ↳ Contract Loss Provision

═══════════════════════════════════════════════════════════════════════════════
OPERATING EXPENSES (OVERHEAD)
═══════════════════════════════════════════════════════════════════════════════

60000  SALARIES & WAGES - OVERHEAD
60100  ↳ Salaries - Officers
60200  ↳ Salaries - Office Staff
60300  ↳ Salaries - Estimating
60400  ↳ Salaries - Project Management
60500  ↳ Payroll Taxes - Overhead
60600  ↳ Benefits - Overhead
60700  ↳ Workers Comp - Overhead

61000  FACILITIES
61100  ↳ Rent - Office
61200  ↳ Rent - Shop/Yard
61300  ↳ Utilities
61400  ↳ Property Taxes
61500  ↳ Repairs & Maintenance - Building
61600  ↳ Janitorial/Cleaning

62000  VEHICLES & EQUIPMENT - OVERHEAD
62100  ↳ Vehicle Expenses
62200  ↳ Fuel - Non-Job
62300  ↳ Vehicle Repairs & Maintenance
62400  ↳ Equipment Maintenance - Shop
62500  ↳ Depreciation - Vehicles
62600  ↳ Depreciation - Equipment
62700  ↳ Equipment Insurance
62800  ↳ Small Tools & Supplies - Shop
62900  ↳ Equipment Costs Applied to Jobs (contra; credit when charging 54100)

63000  OFFICE & ADMINISTRATIVE
63100  ↳ Office Supplies
63200  ↳ Postage & Shipping
63300  ↳ Telephone/Internet
63400  ↳ Software/Subscriptions
63500  ↳ Printing & Reproduction
63600  ↳ Bank Charges
63700  ↳ Dues & Memberships
63800  ↳ Licenses (Business)
63900  ↳ Training & Education

64000  INSURANCE & BONDING
64100  ↳ General Liability Insurance
64200  ↳ Auto Insurance
64300  ↳ Umbrella Insurance
64400  ↳ Professional Liability
64500  ↳ Bonding Premiums

65000  PROFESSIONAL SERVICES
65100  ↳ Accounting & Bookkeeping
65200  ↳ Legal Fees
65300  ↳ Consulting
65400  ↳ IT Services

66000  MARKETING & BUSINESS DEVELOPMENT
66100  ↳ Advertising
66200  ↳ Website
66300  ↳ Signage
66400  ↳ Trade Shows
66500  ↳ Entertainment - Bus Dev (generally not tax-deductible; keep apart from meals)
66550  ↳ Business Meals
66600  ↳ Sponsorships/Donations

67000  OTHER OPERATING EXPENSES
67100  ↳ Credit Loss (Bad Debt) Expense
67200  ↳ Penalties & Fines
67500  ↳ Miscellaneous Expense

═══════════════════════════════════════════════════════════════════════════════
OTHER INCOME/EXPENSE
═══════════════════════════════════════════════════════════════════════════════

70000  Interest Income
70500  Interest Expense
71000  Gain/Loss on Asset Disposal
75000  Other Income
75500  Other Expense
79000  Income Tax Expense (C corporations and entity-level state taxes)
```

**Notes on Template 1:**
- **Retention accounts must not be A/R or A/P type.** QBO will not save a transaction that uses more than one A/R or A/P account ([Intuit](https://quickbooks.intuit.com/learn-support/en-us/help-article/accounts-receivable/warning-cannot-use-one-ar-ap-account-transaction/L7xqDWcmE_US_en_US)). See [Retention Tracking](../tutorials/06-retention-tracking.md).
- **A sub-account must have the same type as its parent**, which is why retention stands alone here.
- 53000-53300 are sub-accounts of 52000 Subcontractors.
- **24600 Provision for Losses on Contracts** holds the remaining expected loss on a losing job; **55950** is the cost side. See [WIP Schedules](../tutorials/04-wip-schedules.md).
- **40900 WIP Revenue Adjustment** takes only the month-end WIP entries, so invoiced revenue stays visible in the other 40XXX accounts. Together they equal earned revenue.

**Optional accounts used in other chapters.** Add these only if the topic applies to you:

| Account | Use | Chapter |
|---------|-----|---------|
| 12200 Stored Materials | Job materials paid for but not yet installed or controlled by the owner | [Material Management](../workflows/07-material-management.md) |
| 12900 / 12910 Due From, 23800 / 23810 Due To | Related-company balances | [Multi-Entity Structures](../advanced/01-multi-entity-structures.md) |
| 21100-21400 Individual company cards | Sub-accounts of 21000 | [Connecting Credit Cards](../basics/02-connecting-credit-cards.md) |
| 23500-23530 Fringe benefits payable | Union and prevailing wage jobs | [Prevailing Wage](../workflows/05-prevailing-wage-certified-payroll.md) |
| 40610-40630, 56000-56900 Change order detail | Separate change order revenue and cost, including 56900 pending | [Change Orders](../tutorials/08-change-orders.md) |
| 42100-42400 T&M detail, 43000-43100 cost-plus, 44000 unit price, 57100-57900 cost-plus costs | Revenue and cost by contract type | [Contract Types](../tutorials/09-contract-types.md) |
| 51950 Consumables, 67300 Theft & Casualty Loss | Material control | [Material Management](../workflows/07-material-management.md) |
| 60800, 61800, 65500 Related-party rent and fees | Charges from affiliates | [Multi-Entity Structures](../advanced/01-multi-entity-structures.md) |

---

## Template 2: Specialty Subcontractor

### For: Trade contractors (electrical, plumbing, HVAC, etc.)

```
CHART OF ACCOUNTS - SPECIALTY SUBCONTRACTOR

═══════════════════════════════════════════════════════════════════════════════
ASSETS
═══════════════════════════════════════════════════════════════════════════════

CURRENT ASSETS
10000  Checking - Operating
10100  Checking - Payroll
10200  Savings
10500  Petty Cash
11000  Accounts Receivable
11100  ↳ Trade Receivables
11200  Retention Receivable (Other Current Assets type, NOT A/R type)
12000  Inventory - Materials & Supplies
12500  Costs in Excess of Billings
12700  Prepaid Expenses

FIXED ASSETS
15300  Vehicles
15350  Accumulated Depreciation - Vehicles (contra)
15400  Equipment & Tools
15450  Accumulated Depreciation - Equipment (contra)
15500  Office Equipment
15550  Accumulated Depreciation - Office Equip (contra)

═══════════════════════════════════════════════════════════════════════════════
LIABILITIES
═══════════════════════════════════════════════════════════════════════════════

CURRENT LIABILITIES
20000  Accounts Payable
20200  Retention Payable (Other Current Liabilities type, NOT A/P type)
21000  Credit Cards Payable
22000  Accrued Liabilities
23000  Payroll Liabilities
24000  Sales Tax Payable
24500  Billings in Excess of Costs

LONG-TERM LIABILITIES
27000  Notes Payable
27300  ↳ Vehicle Loans
27400  ↳ Equipment Loans

═══════════════════════════════════════════════════════════════════════════════
EQUITY
═══════════════════════════════════════════════════════════════════════════════

30000  Owner's Capital
31000  Owner's Draw
32000  Retained Earnings

═══════════════════════════════════════════════════════════════════════════════
INCOME
═══════════════════════════════════════════════════════════════════════════════

40000  Contract Revenue
40100  ↳ Labor Revenue
40200  ↳ Materials Revenue
40400  ↳ Equipment Revenue
40600  Change Order Revenue
42000  Service/Repair Revenue
45000  Other Income

═══════════════════════════════════════════════════════════════════════════════
COST OF GOODS SOLD (DIRECT COSTS)
═══════════════════════════════════════════════════════════════════════════════

50000  DIRECT LABOR
50100  ↳ Labor - Journeymen
50200  ↳ Labor - Apprentices
50300  ↳ Labor - Foremen
50400  ↳ Payroll Taxes - Direct
50500  ↳ Workers Comp - Direct
50600  ↳ Benefits/Union Fringes

51000  DIRECT MATERIALS
51100  ↳ [Trade-Specific Materials - e.g., Wire & Cable]
51200  ↳ [Trade-Specific Materials - e.g., Panels & Breakers]
51300  ↳ [Trade-Specific Materials - e.g., Fixtures]
51400  ↳ Fittings & Connectors
51500  ↳ Consumables & Fasteners
51900  ↳ Other Materials

53000  SUB-SUBCONTRACTORS (if any)
53100  ↳ Sub - [Specialty 1]
53200  ↳ Sub - [Specialty 2]

54000  EQUIPMENT - DIRECT
54100  ↳ Tool Usage - Jobs
54200  ↳ Equipment Rental
54300  ↳ Fuel - Job

55000  OTHER DIRECT COSTS
55100  ↳ Permits
55200  ↳ Testing & Inspection
55500  ↳ Bonds - Job Specific

═══════════════════════════════════════════════════════════════════════════════
OPERATING EXPENSES (OVERHEAD)
═══════════════════════════════════════════════════════════════════════════════

60000  SALARIES & WAGES - OVERHEAD
60100  ↳ Salaries - Owner
60200  ↳ Salaries - Office
60300  ↳ Salaries - Estimating
60500  ↳ Payroll Taxes - Overhead
60600  ↳ Benefits - Overhead

61000  FACILITIES
61100  ↳ Rent - Office/Shop
61300  ↳ Utilities
61500  ↳ Repairs & Maintenance

62000  VEHICLES & EQUIPMENT
62100  ↳ Vehicle Expenses
62200  ↳ Fuel - Non-Job
62400  ↳ Tool & Equipment Maintenance
62500  ↳ Depreciation

63000  OFFICE & ADMINISTRATIVE
63100  ↳ Office Supplies
63300  ↳ Telephone/Internet
63400  ↳ Software
63600  ↳ Bank Charges
63700  ↳ Dues & Licenses

64000  INSURANCE
64100  ↳ General Liability
64200  ↳ Auto Insurance
64500  ↳ Bonding

65000  PROFESSIONAL SERVICES
65100  ↳ Accounting
65200  ↳ Legal

66000  MARKETING
66100  ↳ Advertising
66200  ↳ Website

67000  OTHER
67500  ↳ Miscellaneous

═══════════════════════════════════════════════════════════════════════════════
OTHER INCOME/EXPENSE
═══════════════════════════════════════════════════════════════════════════════

70500  Interest Expense
75000  Other Income
75500  Other Expense
```

---

## Template 3: Residential Remodeler

### For: Home remodeling and renovation contractors

```
CHART OF ACCOUNTS - RESIDENTIAL REMODELER
(Simplified version for smaller operations)

═══════════════════════════════════════════════════════════════════════════════
ASSETS
═══════════════════════════════════════════════════════════════════════════════

10000  Checking
10100  Savings
10500  Petty Cash
11000  Accounts Receivable
11200  Retention Receivable (Other Current Assets type, NOT A/R type)
12500  Costs in Excess of Billings
12700  Prepaid Expenses
15300  Vehicles
15350  Accumulated Depreciation (contra)
15500  Tools & Equipment
15550  Accumulated Depreciation (contra)

═══════════════════════════════════════════════════════════════════════════════
LIABILITIES
═══════════════════════════════════════════════════════════════════════════════

20000  Accounts Payable
20200  Retention Payable (Other Current Liabilities type, NOT A/P type)
21000  Credit Cards
23000  Payroll Liabilities
24500  Billings in Excess of Costs
27000  Loans Payable

═══════════════════════════════════════════════════════════════════════════════
EQUITY
═══════════════════════════════════════════════════════════════════════════════

30000  Owner's Capital
31000  Owner's Draw
32000  Retained Earnings

═══════════════════════════════════════════════════════════════════════════════
INCOME
═══════════════════════════════════════════════════════════════════════════════

40000  Contract Revenue
40100  ↳ Kitchen Remodels
40200  ↳ Bathroom Remodels
40300  ↳ Additions
40400  ↳ Whole House Remodels
40500  ↳ Other Remodeling
40600  Change Order Revenue
42000  Handyman/Service Revenue

═══════════════════════════════════════════════════════════════════════════════
COST OF GOODS SOLD
═══════════════════════════════════════════════════════════════════════════════

50000  DIRECT LABOR
50100  ↳ Labor - Carpenters
50200  ↳ Labor - Helpers
50300  ↳ Payroll Taxes - Direct
50400  ↳ Workers Comp

51000  DIRECT MATERIALS
51100  ↳ Lumber & Framing
51200  ↳ Drywall & Finishes
51300  ↳ Cabinets & Countertops
51400  ↳ Flooring
51500  ↳ Hardware & Fixtures
51900  ↳ Other Materials

52000  SUBCONTRACTORS
52100  ↳ Sub - Electrical
52200  ↳ Sub - Plumbing
52300  ↳ Sub - HVAC
52400  ↳ Sub - Tile
52500  ↳ Sub - Painting
52600  ↳ Sub - Other

54000  OTHER DIRECT COSTS
54100  ↳ Permits
54200  ↳ Dumpster/Waste Removal
54300  ↳ Equipment Rental
54400  ↳ Miscellaneous Direct

═══════════════════════════════════════════════════════════════════════════════
OPERATING EXPENSES
═══════════════════════════════════════════════════════════════════════════════

60000  Owner's Salary
60500  Office Staff
60600  Payroll Taxes - Overhead
61000  Rent/Office
61300  Utilities
62000  Vehicle Expenses
62300  Fuel
63000  Office Expenses
63300  Phone/Internet
63400  Software
64000  Insurance
64100  ↳ Liability
64200  ↳ Auto
65000  Professional Services
66000  Marketing/Advertising
67000  Other Expenses

═══════════════════════════════════════════════════════════════════════════════
OTHER INCOME/EXPENSE
═══════════════════════════════════════════════════════════════════════════════

70500  Interest Expense
75000  Other Income
```

---

## Importing Your COA to QBO

### Option 1: Manual Entry

For smaller COAs or modifications:
1. Go to **All apps** → **Accounting** → **Chart of Accounts** (or **Settings ⚙️** → **Chart of Accounts**)
2. Click **New** for each account
3. Enter Number, Name, Type, and Detail Type

### Option 2: Import from CSV/Excel

For full COA implementation, start with the [Template 1 CSV file](../../templates/construction-coa-general-contractor.csv). It holds the posting accounts only; if you want group headings such as 51000 Direct Materials, add them first and then set the parent of each account in QBO.

1. **Prepare Your File:**
   - Column A: Account Name
   - Column B: Account Type
   - Column C: Detail Type
   - Column D: Account Number (optional)

2. **Import:**
   - Go to **Settings ⚙️** → **Import Data** → **Chart of Accounts**
   - Upload your file
   - Map columns
   - Import

### Important Notes:

- **Cannot delete** QBO default accounts that have transactions
- **Can make inactive** accounts you don't need
- **Sub-accounts** must be created after parent accounts
- **Account numbers** must be turned on first: **Settings ⚙️** → **Account and settings** → **Advanced** → **Chart of accounts**
- **Test first**: import a few rows, check types and parents, then load the rest. Account types are hard to unwind once transactions are posted

---

## Customizing for Your Business

### Industry-Specific Modifications

| Business Type | Key Modifications |
|---------------|-------------------|
| Heavy Civil | Add earthwork, paving, utilities categories |
| Industrial | Add process piping, structural steel detail |
| Multi-Family | Add unit-type tracking, amenities |
| Government | Add compliance-specific accounts |

### Size-Based Modifications

| Company Size | Recommended Detail Level |
|--------------|-------------------------|
| < $1M Revenue | Use simplified templates |
| $1M - $5M | Full templates with minor customization |
| $5M - $20M | Expanded sub-accounts, departmental tracking |
| > $20M | Consider integrated construction accounting software |

---

## Maintenance Best Practices

### Annual Review

- [ ] Audit for inactive accounts
- [ ] Add new accounts for new service lines
- [ ] Verify account mapping for tax preparation
- [ ] Compare to industry benchmarks

### When Adding Accounts

Ask yourself:
1. Will this account be used regularly?
2. Does it enable a necessary report?
3. Is the distinction important for decision-making?
4. Is there an existing account that could work?

**Fewer accounts = cleaner books** (when in doubt, use existing account)

---

*[← Previous: Change Orders](../tutorials/08-change-orders.md) | [Next: Common Mistakes →](../reference/10-common-mistakes.md)*

---

*Template only, provided "as is." It is not professional or legal advice and may not meet the rules that apply to you. Adapt it and have a qualified professional review it. See the [full disclaimer](../../README.md#%EF%B8%8F-important-disclaimer). Remove this line from your own copy.*
