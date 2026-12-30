# Job Costing Setup in QuickBooks Online

*Educational only, provided "as is." Not professional advice. See the [full disclaimer](../../README.md#%EF%B8%8F-important-disclaimer).*

## Overview

Job costing is the foundation of construction accounting. It answers the most critical question: **"Am I making or losing money on this job?"**

This chapter provides a hyper-detailed tutorial on setting up comprehensive job costing in QBO, with every HOW linked to the WHY behind it.

> **QBO menus (December 2026):** the old **+ New** button is now **+ Create**, and Chart of Accounts, Projects, Expenses and Sales sit under **All apps**. Layouts vary by account; if a path below does not match your screen, use the search bar.

> **Plan needed:** Projects and budgets require QBO **Plus or Advanced**. Plus caps classes and locations at 40 combined, so use **Projects** for jobs and keep classes for divisions or types of work ([Intuit usage limits](https://quickbooks.intuit.com/learn-support/en-us/help-article/intuit-subscriptions/learn-usage-limits-quickbooks-online/L6THMltE4_US_en_US)).

---

## What is Job Costing?

### The Simple Definition
Job costing is tracking every dollar of income and expense associated with a specific project.

### The GAAP Definition

> **GAAP Principle**: Under the **Matching Principle**, costs must be matched to the revenues they help generate within the same accounting period. Job costing is the mechanism that enables this matching at the project level.

### Why Construction Companies MUST Have Job Costing

```
Without Job Costing:
┌────────────────────────────────────────────────┐
│ Income Statement (Monthly)                      │
├────────────────────────────────────────────────┤
│ Total Revenue:          $500,000               │
│ Total Costs:            $450,000               │
│ Gross Profit:            $50,000 (10%)         │
│                                                │
│ Status: "We made money... probably"            │
└────────────────────────────────────────────────┘

With Job Costing:
┌────────────────────────────────────────────────┐
│ Job Profitability Report                        │
├────────────────────────────────────────────────┤
│ Job A: Revenue $200K, Cost $150K = $50K (25%) ✅│
│ Job B: Revenue $150K, Cost $120K = $30K (20%) ✅│
│ Job C: Revenue $100K, Cost $130K = -$30K 🚨    │
│ Job D: Revenue  $50K, Cost  $50K = $0   ⚠️     │
│                                                │
│ Status: "Job C is bleeding $30K - FIX NOW!"   │
└────────────────────────────────────────────────┘
```

**The Power**: With job costing, you can identify and fix problems *during* the project, not after.

---

## The Five Cost Categories for Construction

Every construction project has five core cost categories. Your job costing system must track each separately.

### 1. Labor (Direct)

**What It Includes:**
- Wages paid to workers on the job
- Payroll taxes (employer portion)
- Workers' compensation insurance
- Benefits (health, retirement contributions)

**WHY Track Separately:**
Labor share varies widely by trade and by how much work you self-perform. Tracking it separately reveals:
- Which jobs have labor overruns
- Which crews are most efficient
- Whether estimates are accurate

### 2. Materials

**What It Includes:**
- Lumber, concrete, steel, etc.
- Electrical, plumbing supplies
- Finishing materials
- Fasteners, adhesives, consumables

**WHY Track Separately:**
Material costs can fluctuate dramatically. Tracking reveals:
- Price variance vs. estimate
- Waste factors by project type
- Opportunities for bulk purchasing

### 3. Subcontractors

**What It Includes:**
- Contracted work from licensed subs
- Specialty trades (HVAC, electrical, plumbing)
- Sitework, excavation
- Any work you don't self-perform

**WHY Track Separately:**
For many general contractors, subs are the largest cost category. Tracking reveals:
- Sub performance and reliability
- Budget variance by trade
- Scope creep indicators

### 4. Equipment

**What It Includes:**
- Equipment rentals
- Owned equipment charges (internal)
- Fuel for job-specific equipment
- Small tools and consumables

**WHY Track Separately:**
Equipment costs are often buried in overhead. Proper tracking:
- Ensures full cost recovery
- Identifies ownership vs. rental decisions
- Supports equipment replacement planning

### 5. Other Direct Costs

**What It Includes:**
- Permits and fees
- Job-site utilities
- Project insurance (if job-specific)
- Testing and inspections
- Bonds (if job-specific)

**WHY Track Separately:**
These costs are easy to forget in estimates. Tracking reveals true job costs.

---

## Step-by-Step: Creating Your Job Cost Structure

### Step 1: Set Up Your Cost Chart of Accounts

**WHY**: Your Chart of Accounts (COA) must have separate accounts for each cost category to enable meaningful job cost reports.

> **Numbering:** these are the numbers in [Chart of Accounts Template 1](../templates/09-chart-of-accounts.md) and the CSV file, shortened to the accounts most contractors use first. The whole guide uses the same scheme.

**HOW to Create Job Cost Accounts:**

1. Go to **All apps** → **Accounting** → **Chart of Accounts** (or **Settings ⚙️** → **Chart of Accounts**)
2. Click **New** to create each account below

**Recommended Cost of Goods Sold Accounts:**

| Account # | Name | Type | Detail Type |
|-----------|------|------|-------------|
| 50000 | DIRECT LABOR | COGS | Cost of Labor-COS |
| 50100 | ↳ Labor - Wages | COGS | Cost of Labor-COS |
| 50110 | ↳ ↳ Labor - Regular | COGS | Cost of Labor-COS |
| 50120 | ↳ ↳ Labor - Overtime | COGS | Cost of Labor-COS |
| 50200 | ↳ Payroll Taxes - Direct | COGS | Cost of Labor-COS |
| 50300 | ↳ Workers Comp - Direct | COGS | Cost of Labor-COS |
| 50400 | ↳ Benefits - Direct | COGS | Cost of Labor-COS |
| 51000 | DIRECT MATERIALS | COGS | Supplies & Materials-COGS |
| 51100 | ↳ Lumber & Framing | COGS | Supplies & Materials-COGS |
| 51200 | ↳ Concrete & Masonry | COGS | Supplies & Materials-COGS |
| 51300 | ↳ Electrical Materials | COGS | Supplies & Materials-COGS |
| 51400 | ↳ Plumbing Materials | COGS | Supplies & Materials-COGS |
| 51700 | ↳ Finishes & Trim | COGS | Supplies & Materials-COGS |
| 51900 | ↳ Other Materials | COGS | Supplies & Materials-COGS |
| 52000 | SUBCONTRACTORS | COGS | Other Costs of Services-COS |
| 52200 | ↳ Sub - Concrete | COGS | Other Costs of Services-COS |
| 52600 | ↳ Sub - Electrical | COGS | Other Costs of Services-COS |
| 52700 | ↳ Sub - Plumbing | COGS | Other Costs of Services-COS |
| 52800 | ↳ Sub - HVAC | COGS | Other Costs of Services-COS |
| 52900 | ↳ Sub - Drywall | COGS | Other Costs of Services-COS |
| 53300 | ↳ Sub - Other Trades | COGS | Other Costs of Services-COS |
| 54000 | EQUIPMENT - DIRECT | COGS | Equipment Rental-COS |
| 54100 | ↳ Equipment - Owned Charges | COGS | Equipment Rental-COS |
| 54200 | ↳ Equipment - Rental | COGS | Equipment Rental-COS |
| 54300 | ↳ Equipment - Fuel (Job) | COGS | Equipment Rental-COS |
| 54400 | ↳ Small Tools - Job | COGS | Supplies & Materials-COGS |
| 55000 | OTHER DIRECT COSTS | COGS | Other Costs of Services-COS |
| 55100 | ↳ Permits & Fees | COGS | Other Costs of Services-COS |
| 55200 | ↳ Testing & Inspection | COGS | Other Costs of Services-COS |
| 55300 | ↳ Job Site Utilities | COGS | Other Costs of Services-COS |
| 55600 | ↳ Insurance - Job Specific | COGS | Other Costs of Services-COS |

**WHY This Structure:**
- **Sub-accounts** create hierarchy: You can see total Direct Labor OR drill into wages, taxes and workers comp
- **Consistent numbering**: Easy to sort and find accounts
- **COGS classification**: These show *before* Gross Profit on P&L, distinguishing from overhead

### Step 2: Set Up Income Accounts

**HOW to Create Income Accounts:**

| Account # | Name | Type | Detail Type |
|-----------|------|------|-------------|
| 40000 | Contract Revenue | Income | Service/Fee Income |
| 40100 | ↳ Labor Revenue | Income | Service/Fee Income |
| 40200 | ↳ Materials Revenue | Income | Sales of Product Income |
| 40300 | ↳ Subcontractor Revenue | Income | Service/Fee Income |
| 40400 | ↳ Equipment Revenue | Income | Service/Fee Income |
| 40500 | ↳ Other Contract Revenue | Income | Service/Fee Income |
| 40600 | Change Order Revenue | Income | Service/Fee Income |

**WHY Separate Income Categories:**
This structure lets you see not just total revenue, but where that revenue comes from. Common insights:
- "We're losing money on material pass-throughs" 
- "Labor revenue doesn't cover labor cost - raise billing rates!"
- "Equipment charges cover only 60% of equipment costs"

### Step 3: Link Products/Services to Accounts

**WHY This Matters:**
When you select a Product/Service on an invoice or bill, it determines which account is affected. Proper linking = accurate reports.

**HOW to Create/Update Products & Services:**

1. Go to **Settings ⚙️** → **Products and Services**
2. Click **New** or edit existing items

**Income Items (for Invoices):**

| Product/Service Name | Type | Income Account | Rate |
|---------------------|------|----------------|------|
| Labor - T&M | Service | 40100 Labor Revenue | Hourly |
| Labor - Fixed | Service | 40100 Labor Revenue | Per job |
| Materials - Cost Plus | Service | 40200 Materials Revenue | Cost + % |
| Materials - Lump Sum | Service | 40200 Materials Revenue | Fixed |
| Subcontractor Markup | Service | 40300 Subcontractor Revenue | Per invoice |
| Equipment Charge | Service | 40400 Equipment Revenue | Daily/Weekly |
| Permit Reimbursement | Service | 40500 Other Contract Revenue | Cost |
| Change Order | Service | 40600 Change Order Revenue | Per CO |

**Expense Items (for Bills/Expenses):**

| Product/Service Name | Type | Expense Account | Description |
|---------------------|------|-----------------|-------------|
| Labor Cost | Service | 50100 Labor - Wages | For time tracking import |
| Materials - Lumber | Service | 51100 Lumber & Framing | Material purchases |
| Materials - Electrical | Service | 51300 Electrical Materials | Material purchases |
| Materials - Other | Service | 51900 Other Materials | Material purchases |
| Sub - Electrical | Service | 52600 Sub - Electrical | Sub bills |
| Sub - Plumbing | Service | 52700 Sub - Plumbing | Sub bills |
| Equipment Rental | Service | 54200 Equipment - Rental | Rental invoices |
| Permits | Service | 55100 Permits & Fees | Permit payments |

### Step 4: Create Projects for Each Job

**HOW:**
1. Go to **All apps** → **Projects**
2. Click **New project** (or **Start a project**)
3. Enter:
   - **Name**: Use established naming convention (e.g., `2024-001-SmithResidence-Kitchen`)
   - **Customer**: Select or create customer
   - **Status**: In progress (or Not started)
4. Click **Save**
5. If the job has an estimate, add it to the project **before** creating progress invoices

**WHY Projects vs. Just Customers:**
Projects give you:
- Single dashboard showing all job activity
- Easy project-level P&L reports
- Time tracking by project
- Billable expense tracking by project

---

## Recording Job Costs: Detailed Workflows

### Recording Labor Costs

#### Method 1: Time Tracking (Recommended)

**HOW:**
1. Go to **All apps** → **Time** → **Enter time** or use **Single time activity**
2. Fill in:
   - **Employee/Contractor**: Who worked
   - **Customer**: Which customer
   - **Service**: Labor - T&M (or appropriate item)
   - **Billable**: Check if billing to customer
   - **Hours**: Time worked
   - **Rate**: The *billing* rate, if billable. Do not type the employee's pay rate here, or you may invoice the customer at cost
3. Save

**Set the labor cost separately.** Enter each worker's loaded **hourly cost rate** in Projects. It applies to new timesheets only and is an estimate for the project dashboard; it does not post to your books. Actual labor cost reaches the general ledger through payroll or a journal entry. See [Intuit: hourly cost rates](https://quickbooks.intuit.com/learn-support/en-us/help-article/project-profitability/estimate-hourly-employee-cost-rates-quickbooks/L4aZ6lH2K_US_en_US).

**WHY Time Tracking is Superior:**
- Creates audit trail for billing disputes
- Enables comparison of estimated vs. actual hours
- Supports compliance (certified payroll, prevailing wage)
- Auto-populates invoices (billable time)

#### Method 2: Payroll Integration

If using QBO Payroll:
1. Timesheet hours carry payroll cost to Projects after you run payroll. Intuit says payroll cost by project needs QuickBooks payroll **Premium or Elite** ([Intuit](https://quickbooks.intuit.com/learn-support/en-us/help-article/job-costing/set-use-projects/L60zOagsN_US_en_US))
2. Ensure employees select correct Project when entering time
3. Review **Reports** → **Project Profitability** to verify

**WHY Integration Matters:**
Manual entry of labor costs risks:
- Missed hours (costs not captured)
- Duplicate entry (costs overstated)
- Timing errors (wrong period)

### Recording Material Costs

**HOW to Enter Material Bills:**

1. Go to **Expenses** → **Bills** → **Create bill**
2. Fill in:
   - **Vendor**: Supplier name
   - **Bill date**: Invoice date from supplier
   - **Due date**: Payment deadline
3. In the **Item details** section:
   - **Product/Service**: Select appropriate material item
   - **Qty**: Quantity purchased
   - **Rate**: Unit cost
   - **Customer**: Assign to project
   - **Billable**: Check if passing through to customer
4. Attach supplier invoice (recommended)
5. Save

**Example Entry:**
```
Vendor: ABC Lumber Supply
Date: 2024-01-15
Due: 2024-02-14

Item Details:
┌────────────────────┬─────┬───────┬──────────┬───────────────────────┬──────────┐
│ Product/Service    │ Qty │ Rate  │ Amount   │ Customer              │ Billable │
├────────────────────┼─────┼───────┼──────────┼───────────────────────┼──────────┤
│ Materials - Lumber │ 200 │ $4.50 │ $900.00  │ 2024-001-SmithRes...  │ ✓        │
│ Materials - Lumber │ 50  │ $8.00 │ $400.00  │ 2024-001-SmithRes...  │ ✓        │
│ Materials - Other  │ 1   │ $75.00│ $75.00   │ 2024-001-SmithRes...  │ ✓        │
└────────────────────┴─────┴───────┴──────────┴───────────────────────┴──────────┘
Total: $1,375.00
```

**WHY Assign Customer/Project:**
Without project assignment:
- Cost appears in total COGS but not on project report
- Job cost is understated, so job profit looks **better** than it really is
- You can't identify which job drove the material purchase

### Recording Subcontractor Costs

**HOW to Enter Sub Bills:**

1. Go to **Expenses** → **Bills** → **Create bill**
2. Fill in vendor (subcontractor), dates
3. In **Item details**:
   - **Product/Service**: Sub - [Trade] (e.g., Sub - Electrical)
   - **Amount**: Invoice amount
   - **Customer**: Assign to project
   - **Billable**: Check if marking up to customer
4. **CRITICAL**: Attach sub's invoice and any lien waivers
5. Save

**WHY Lien Waiver Attachment:**
- Creates paper trail for payment disputes
- Shows which lien rights were released, for which amount and through what date (keep the cleared payment as proof of payment)
- Required by most GCs for payment

### Recording Equipment Costs

#### For Equipment Rentals

**HOW:**
1. Create bill from rental company
2. Use Product/Service: Equipment Rental
3. Assign to project

#### For Owned Equipment (Internal Charges)

**WHY Charge Internal Equipment:**
Your backhoe costs money whether it's working or not (depreciation, insurance, maintenance). If you don't charge jobs for equipment use, you:
- Understate job costs
- Overstate job profitability
- Have no data for own vs. rent decisions

**HOW to Set Up Internal Equipment Charges:**

Method A: Journal Entry (Monthly)
1. Go to **+ Create** → **Journal Entry**
2. Entry:
   ```
   Date: [Last day of month]
   
   | Account                    | Debit     | Credit    | Customer              |
   |----------------------------|-----------|-----------|----------------------|
   | 54100 Equipment - Owned    | $2,500.00 |           | 2024-001-SmithRes... |
   | 62900 Equip Costs Applied  |           | $2,500.00 |                      |
   ```
3. **62900 Equipment Costs Applied** is a contra-expense that offsets the depreciation, insurance and maintenance you already recorded in overhead. Keep recording actual depreciation in its own entry; crediting Accumulated Depreciation here as well would count it twice

Method B: Create "Internal Equipment" Vendor
1. Create vendor named "Internal Equipment Charges"
2. Create a bill from this vendor with **two lines that net to zero**: +$2,500 to 54100 Equipment - Owned Charges (assigned to the project) and -$2,500 to 62900 Equipment Costs Applied (no project)
3. The bill totals $0, so there is nothing to pay. **Never clear an internal charge through an equity account**: that overstates expense and equity and hides the offset

**WHY Journal Entry vs. Bill:**
- Journal entries are cleaner for recurring charges
- Bills create a paper trail but add AP complexity
- Choose based on your audit requirements

---

## Job Cost Budget Setup

### Creating Project Budgets in QBO

**WHY Budgets Matter:**

The earlier an overrun is seen, the more remaining work there is on which to recover it. Without budgets, you discover problems when the job is done (too late).

> **Advanced plan:** since August/September 2026, QBO Advanced includes phase budgets, change orders, and budget-versus-actual for projects ([Intuit, August 2026](https://www.firmofthefuture.com/product-update/quickbooks-online-advanced-august-2026-updates/)). On Plus, use the steps below or a spreadsheet.

**HOW to Create a Project Budget:**

1. Go to **Settings ⚙️** → **Budgeting** 
2. Click **Add budget**
3. Fill in:
   - **Name**: Budget for [Project Name]
   - **Fiscal year**: Current year
   - **Interval**: Monthly (or quarterly)
   - **Pre-fill data**: Optionally copy from prior year
4. Click **Next**
5. **Critical**: Choose a **Subdivided** budget, subdivide by **Customer**, and pick your project ([Intuit budget help](https://quickbooks.intuit.com/learn-support/en-us/help-articles/how-to-create-edit-and-manage-budgets/00/239788)). If your screen does not list projects, keep the job budget in Excel
6. Enter budgeted amounts for each cost account per period
7. Save

**Sample Project Budget:**

```
Project: 2024-001-SmithResidence
Contract Value: $150,000
Duration: Jan-Mar 2024

┌────────────────────────┬──────────┬──────────┬──────────┬──────────┐
│ Account                │ January  │ February │ March    │ Total    │
├────────────────────────┼──────────┼──────────┼──────────┼──────────┤
│ 40000 Contract Revenue │ $50,000  │ $50,000  │ $50,000  │ $150,000 │
├────────────────────────┼──────────┼──────────┼──────────┼──────────┤
│ 50000 Direct Labor     │ $15,000  │ $18,000  │ $12,000  │ $45,000  │
│ 51000 Direct Materials │ $20,000  │ $12,000  │ $8,000   │ $40,000  │
│ 52000 Subcontractors   │ $5,000   │ $15,000  │ $10,000  │ $30,000  │
│ 54000 Equipment        │ $2,000   │ $2,000   │ $1,000   │ $5,000   │
│ 55000 Other Direct     │ $1,000   │ $500     │ $500     │ $2,000   │
├────────────────────────┼──────────┼──────────┼──────────┼──────────┤
│ TOTAL COSTS            │ $43,000  │ $47,500  │ $31,500  │ $122,000 │
│ GROSS PROFIT           │ $7,000   │ $2,500   │ $18,500  │ $28,000  │
│ GROSS MARGIN           │ 14%      │ 5%       │ 37%      │ 18.7%    │
└────────────────────────┴──────────┴──────────┴──────────┴──────────┘
```

---

## Running Job Cost Reports

### Essential Job Cost Reports

#### Report 1: Project Profitability (Built-in)

**HOW:**
1. Go to **Reports** → Search "Project Profitability"
2. Set date range
3. Run report

**WHAT You'll See:**
- Revenue by project
- Costs by project
- Gross profit by project

**WHY This Report:**
The 30-second answer to "Which jobs are making/losing money?"

#### Report 2: Profit & Loss by Customer (Detailed)

**HOW:**
1. Go to **Reports** → Search "Profit and Loss by Customer"
2. Set date range
3. Customize: Select specific customers/projects if needed
4. Run report

**WHAT You'll See:**
Full P&L for each customer, with cost breakdown

**WHY This Report:**
Deeper dive into where costs are incurred within each job

#### Report 3: Budget vs. Actual by Customer

**HOW:**
1. Go to **Reports** → Search "Budget vs. Actuals"
2. Set date range and budget
3. Display columns: Budget, Actual, Difference, % of Budget
4. Customize by Customer
5. Run report

**WHAT You'll See:**
```
2024-001-SmithResidence - Jan 2024
┌─────────────────────┬──────────┬──────────┬────────────┬─────────┐
│ Account             │ Budget   │ Actual   │ Difference │ % Used  │
├─────────────────────┼──────────┼──────────┼────────────┼─────────┤
│ Materials           │ $20,000  │ $22,500  │ $(2,500)   │ 112.5%  │ 🚨
│ Labor               │ $15,000  │ $13,800  │ $1,200     │ 92%     │ ✅
│ Subcontractors      │ $5,000   │ $4,200   │ $800       │ 84%     │ ✅
└─────────────────────┴──────────┴──────────┴────────────┴─────────┘
```

**WHY This Report:**
Catch problems DURING the job:
- Material costs at 112% = investigate immediately!
- Why is lumber running over? Waste? Price increase? Scope change?

---

## The Job Costing Cycle: Putting It All Together

```
┌───────────────────────────────────────────────────────────────────────────────┐
│                        WEEKLY JOB COSTING CYCLE                               │
├───────────────────────────────────────────────────────────────────────────────┤
│                                                                               │
│  Monday: Enter Time                                                          │
│  ┌────────────────────┐                                                      │
│  │ • Review timesheets│ ───▶ Time entries by project                        │
│  │ • Enter in QBO     │                                                      │
│  │ • Verify projects  │                                                      │
│  └────────────────────┘                                                      │
│           │                                                                   │
│           ▼                                                                   │
│  Tuesday-Thursday: Enter Costs                                               │
│  ┌────────────────────┐                                                      │
│  │ • Enter AP bills   │ ───▶ Costs coded to projects                        │
│  │ • Match to POs     │                                                      │
│  │ • Verify coding    │                                                      │
│  └────────────────────┘                                                      │
│           │                                                                   │
│           ▼                                                                   │
│  Friday: Review & Report                                                      │
│  ┌────────────────────┐                                                      │
│  │ • Run job cost rpts│ ───▶ Identify issues                                │
│  │ • Review budget    │      Flag overruns                                   │
│  │ • Meet with PMs    │      Take action                                     │
│  └────────────────────┘                                                      │
│                                                                               │
└───────────────────────────────────────────────────────────────────────────────┘
```

---

## Common Job Costing Mistakes

### Mistake 1: Not Assigning to Project

**Symptom**: Job reports show less cost than expected
**Cause**: Expenses entered without Customer/Project assignment
**Fix**: 
1. Run **Transaction List by Customer** 
2. Filter for blank customer
3. Edit transactions to add project

### Mistake 2: Using Wrong Accounts

**Symptom**: Labor shows in Materials, etc.
**Cause**: Products/Services linked to wrong accounts
**Fix**: Audit Products/Services settings

### Mistake 3: Ignoring Small Transactions

**Symptom**: Every job looks profitable but the company's overall profit is lower than the jobs suggest
**Cause**: Job-site gas, small tools, etc. not coded
**Fix**: Create petty cash process that requires project coding

### Mistake 4: No Budget Comparison

**Symptom**: Problems discovered at job completion
**Cause**: No benchmark for comparison during job
**Fix**: Enter budgets before starting work

### Mistake 5: Equipment Not Charged

**Symptom**: Jobs with heavy equipment use show high profit
**Cause**: Internal equipment costs not allocated
**Fix**: Implement internal equipment charge system

---

## Job Costing Verification Checklist

Weekly verification:
- [ ] All timesheets entered and coded to projects
- [ ] All AP bills entered and coded to projects  
- [ ] No transactions with blank Customer/Project
- [ ] Job cost reports match expectations
- [ ] Budget vs. actual reviewed for active projects

Monthly verification:
- [ ] All payroll entries coded to projects
- [ ] Equipment charges allocated
- [ ] WIP analysis completed (see next chapter)
- [ ] Problem jobs flagged and discussed

---

## Next Steps

Now that you have job costing set up, the next step is understanding how costs translate to financial reporting. In [WIP Schedules & Percentage-of-Completion](./04-wip-schedules.md), you'll learn:
- How to calculate percentage of completion
- When to recognize revenue under GAAP
- Over/under billing analysis
- Producing WIP reports for your bonding company

---

*[← Previous: Getting Started](../02-getting-started.md) | [Next: WIP Schedules →](./04-wip-schedules.md)*
