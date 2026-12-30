# Getting Started with QBO for Construction

*Educational only, provided "as is." Not professional advice. See the [full disclaimer](../README.md#%EF%B8%8F-important-disclaimer).*

## Overview

Before diving into job costing and WIP schedules, we need to configure QuickBooks Online with the proper settings for construction accounting. This chapter covers the essential setup that makes everything else possible.

---

## Required QBO Subscription Level

### Why QBO Plus or Advanced?

| Feature | Simple Start | Essentials | Plus | Advanced |
|---------|--------------|------------|------|----------|
| **Class Tracking** | ❌ | ❌ | ✅ | ✅ |
| **Location Tracking** | ❌ | ❌ | ✅ | ✅ |
| **Project Tracking** | ❌ | ❌ | ✅ | ✅ |
| **Budgets** | ❌ | ❌ | ✅ | ✅ |
| **Combined Class + Location Limit** | - | - | 40 | Unlimited |
| **Chart of Accounts Limit** | Check Intuit | Check Intuit | 250 | Unlimited |
| **Custom Fields** | Check Intuit | Check Intuit | 4 per transaction | 12 per transaction |
| **Billable Expenses** | ❌ | ❌ (billable time only) | ✅ | ✅ |
| **Progress Invoicing** | ✅ | ✅ | ✅ | ✅ |
| **Inventory** | ❌ | ❌ | ✅ | ✅ |
| **Phase Budgets, Change Orders, WIP Over/Under Report** | ❌ | ❌ | ❌ | ✅ (since Aug-Sept 2026) |

*As of December 2026. Sources: Intuit's [usage limits](https://quickbooks.intuit.com/learn-support/en-us/help-article/intuit-subscriptions/learn-usage-limits-quickbooks-online/L6THMltE4_US_en_US), [custom fields](https://quickbooks.intuit.com/learn-support/en-us/help-article/customize-forms/add-custom-fields-sales-forms-purchase-orders/L6saJYHdg_US_en_US), [progress invoicing](https://quickbooks.intuit.com/learn-support/en-us/help-article/invoicing/set-send-progress-invoices-quickbooks-online/L0Ymm6WjR_US_en_US), and [Advanced release notes](https://www.firmofthefuture.com/product-update/quickbooks-online-advanced-august-2026-updates/). Intuit support answers disagree on billable expenses in Essentials; most say Plus or Advanced is required. Features and prices change often: confirm on the [pricing page](https://quickbooks.intuit.com/pricing/) before you subscribe.*

> **WHY IT MATTERS**: Job costing requires tracking income and expenses by project. The Projects feature, which produces job-level profitability reports, is available only in Plus and Advanced.

---

## Step 1: Enable Essential Features

> **Finding menus:** QuickBooks redesigned its navigation. The old **+ New** button is now **+ Create**, and Projects, Expenses, Sales and Accounting sit under **All apps** or your pinned items. Layouts vary by account, so if a path below does not match your screen, use the search box.

### Turn On Project Tracking

**HOW:**
1. Go to **Settings ⚙️** → **Account and Settings**
2. Select **Advanced** tab
3. Under **Projects**, turn on "Organize all job-related activity in one place"
4. Click **Save**, then **Done**

**WHY:** Projects in QBO act as containers for all job-related transactions. Without Projects enabled:
- You can't see all income/expenses for a job in one place
- You'll struggle to calculate job profitability
- Progress billing becomes a manual nightmare

**Before you turn it on:** Intuit's help pages say Projects [cannot be turned off](https://quickbooks.intuit.com/learn-support/en-uk/help-article/manage-projects/set-create-projects-quickbooks-online/L9GAdLMyT_GB_en_GB) once enabled.

### Turn On Class Tracking

**HOW:**
1. Go to **Settings ⚙️** → **Account and Settings**
2. Select **Advanced** tab
3. Under **Categories**, turn on "Track classes"
4. Choose "One to entire transaction" OR "One to each row in transaction" (recommended: "One to each row" for construction)
5. Click **Save**, then **Done**

**WHY (The Accounting Reason):** 
Classes create a parallel tracking dimension. While your Chart of Accounts tracks *what* money is (labor, materials, equipment), Classes track *which part of the business* it belongs to (commercial vs. residential, new construction vs. service). Projects track *which job*. This enables:
- P&L by division or type of work
- Comparison across jobs of the same type
- Departmental tracking (if you have multiple divisions)

**Do not create a class for every job on Plus.** Plus allows 40 classes and locations *combined*, so a contractor with steady job turnover will hit the limit. Use Projects for jobs and Classes for segments.

**WHY (The Practical Reason):**
When your bonding company asks "What's your gross profit on commercial projects vs. residential?" you can answer in 2 minutes instead of 2 days.

### Turn On Location Tracking (Optional but Recommended)

**HOW:**
1. Go to **Settings ⚙️** → **Account and Settings**
2. Select **Advanced** tab
3. Under **Categories**, turn on "Track locations"
4. Click **Save**, then **Done**

**WHY:** If you work in multiple states/cities, Location tracking helps with:
- Multi-state tax compliance
- Regional profitability analysis
- Worker's comp audits (rates vary by state)

---

## Step 2: Set Up Your Fiscal Year and Accounting Method

### Configure Fiscal Year

**HOW:**
1. Go to **Settings ⚙️** → **Account and Settings**
2. Select **Advanced** tab
3. Under **Accounting**, set your fiscal year start month
4. Click **Save**, then **Done**

### Cash vs. Accrual Basis

**HOW:**
1. Go to **Settings ⚙️** → **Account and Settings**
2. Select **Advanced** tab
3. Under **Accounting**, select "Accrual" for Accounting method
4. Click **Save**, then **Done**

**WHY ACCRUAL IS ESSENTIAL FOR CONSTRUCTION:**

> **GAAP Principle**: The **Matching Principle** requires that expenses be recognized in the same period as the revenues they help generate.

**Example:** In January you buy, pay for, and install $50K of materials that earn $65K of contract revenue. You bill the $65K in March and collect it in April.

| Scenario | Cash Basis | Accrual Basis (with WIP adjustment) |
|----------|------------|---------------|
| January: materials bought and installed | $50K expense, no income: $50K loss | $50K cost, $65K revenue: $15K profit, plus a $65K contract asset (under-billing) |
| March: customer billed $65K | Nothing recorded | Contract asset becomes accounts receivable; no new revenue |
| April: customer pays $65K | $65K income | Receivable becomes cash; no new revenue |
| **Result** | January shows a loss, April shows a big profit | January shows the $15K actually earned |

> Setting QBO to "Accrual" records revenue when you *invoice*. It does not measure progress for you. You still need the monthly [WIP adjustment](./tutorials/04-wip-schedules.md) to report revenue as it is earned.

**For Tax Purposes**: You may still file taxes on the cash basis if you qualify. For 2026 tax years the gross receipts test is an average of $32 million or less over the three prior tax years ($33 million for 2027), per [Rev. Proc. 2025-32](https://www.irs.gov/pub/irs-drop/rp-25-32.pdf) and [Rev. Proc. 2026-35](https://www.irs.gov/pub/irs-drop/rp-26-35.pdf). Changing methods normally requires IRS consent, so talk to your CPA first. Your internal books should be accrual for accurate job costing.

---

## Step 3: Create Your Project/Job Structure

### Naming Convention (Critical!)

Establish a consistent naming convention **before** creating projects. This decision affects reporting for years to come.

**Recommended Format:**
```
[Year]-[Job Number]-[Client Last Name/Company]-[Short Description]
```

**Examples:**
- `2026-001-SmithResidence-Kitchen-Remodel`
- `2026-002-ABCCorp-Office-Buildout`
- `2026-003-Johnson-NewConstruction`

**WHY THIS FORMAT:**
1. **Year prefix**: Jobs sort chronologically
2. **Sequential number**: Prevents duplicates
3. **Client name**: Easy identification
4. **Description**: Distinguishes multiple jobs for same client

### Creating Your First Project

**HOW:**
1. Go to **Projects** (under **All apps** or your pinned items)
2. Click **Start a project** (or **+ New project** if you have existing projects)
3. Fill in:
   - **Project name**: Use your naming convention
   - **Customer**: Select existing or create new
   - **Status**: Set to appropriate status
4. Click **Save**

**Optional but Valuable Fields:**
- **Start date / End date**: Helps with timeline tracking
- **Notes**: Contract number, site address, project manager

---

## Step 4: Understand QBO's Job Costing Hierarchy

```
                    ┌───────────────┐
                    │    COMPANY    │
                    │   (All Jobs)  │
                    └───────┬───────┘
                            │
            ┌───────────────┼───────────────┐
            │               │               │
      ┌─────▼─────┐   ┌─────▼─────┐   ┌─────▼─────┐
      │ Customer 1│   │ Customer 2│   │ Customer 3│
      │  (Client) │   │  (Client) │   │  (Client) │
      └─────┬─────┘   └─────┬─────┘   └─────┬─────┘
            │               │               │
      ┌─────▼─────┐   ┌─────▼─────┐   ┌─────▼─────┐
      │ Project A │   │ Project C │   │ Project E │
      │   (Job)   │   │   (Job)   │   │   (Job)   │
      └─────┬─────┘   └─────┬─────┘   └─────┬─────┘
            │               │               │
            ▼               ▼               ▼
     Transactions tagged to the project: estimates, invoices,
     bills, expenses, time. Break down phases with
     products/services (and, in Advanced, project phases).
```

**KEY INSIGHT:** A QBO project sits under a customer. For construction:
- **Customer** = The legal entity paying you (homeowner, GC, developer)
- **Project** = The specific job/contract
- **Phases or cost codes** = Products/services on each line, or [project phases](https://quickbooks.intuit.com/learn-support/en-us/help-article/job-estimates/group-line-items-project-phases-estimates-invoices/L6WVkBBbz_US_en_US) in Advanced

**No sub-projects (yet):** Intuit's help text says [projects can't be nested](https://quickbooks.intuit.com/learn-support/en-us/help-article/intuit-product-orders/move-jobs-quickbooks-desktop-quickbooks-online/L2p7mSa2r_US_en_US). Multi-level job structures for Advanced were in beta in [November 2026](https://quickbooks.intuit.com/r/product-update/whats-new-quickbooks-online-november-2026/). If you need separate P&Ls for phases, create separate projects with a shared name prefix.

---

## Step 5: Configure Products and Services for Construction

### Why Products/Services Matter for Job Costing

Every time you create an invoice or bill, you select a Product/Service. This determines:
- Which **income account** is credited (invoices)
- Which **expense account** is debited (bills)
- How transactions are **categorized** in reports

### Essential Service Items to Create

Account numbers below follow the [Chart of Accounts template](./templates/09-chart-of-accounts.md). A single item can carry both an income and an expense account, if you prefer one item for each cost type.

**HOW:**
1. Go to **Settings ⚙️** → **Products and Services** (or search "Products and services")
2. Click **New** → **Service** (for most construction items)
3. Fill in details for each item below

**Income Items (for Invoicing):**

| Name | Income Account | Description |
|------|----------------|-------------|
| Labor - General | 40100 Labor Revenue | Billable labor hours |
| Labor - Overtime | 40100 Labor Revenue | OT labor at premium rate |
| Materials | 40200 Materials Revenue | Pass-through materials |
| Materials - Markup | 40200 Materials Revenue | Materials with markup |
| Subcontractor | 40300 Subcontractor Revenue | Sub work billed to customer |
| Equipment Rental | 40400 Equipment Revenue | Equipment charges to customer |
| Permits & Fees | 40500 Other Contract Revenue | Reimbursable permits |
| Change Order | 40600 Change Order Revenue | Approved changes |

**Expense Items (for Bills):**

| Name | Expense Account | Description |
|------|-----------------|-------------|
| Materials Purchase | 51000 Direct Materials | Direct material costs |
| Subcontractor Cost | 52000 Subcontractors | Sub invoices |
| Equipment Rental Exp | 54200 Equipment - Rental | Rented equipment |
| Permits Expense | 55100 Permits & Fees | Permit costs |

**WHY MATCHING ITEMS MATTER:**

When you invoice "Materials" at $10,000 and your bill shows "Materials Purchase" at $7,000:
- Report shows Materials Income: $10,000
- Report shows Materials Cost: $7,000
- **Gross Profit on Materials: $3,000 (30% margin)**

Without proper items, everything lumps into "Services" and you lose this visibility.

---

## Step 6: Set Up Billable Expenses

### Enable Billable Expense Tracking

**HOW:**
1. Go to **Settings ⚙️** → **Account and Settings**
2. Select **Expenses** tab
3. Under **Bills and expenses**, turn on:
   - "Show Items table on expense and purchase forms"
   - "Track expenses and items by customer"
   - "Make expenses and items billable"
4. Set default markup percentage (optional, e.g., 15%)
5. Click **Save**, then **Done**

**WHY:**
Billable expenses allow you to:
1. Enter a cost (bill/expense) assigned to a project
2. Mark it as "Billable"
3. When invoicing, add billable items with one click
4. Track which costs have been billed vs. unbilled

**This is crucial for:**
- Material pass-throughs
- Subcontractor invoices
- Permit reimbursements
- Any cost that gets invoiced to the customer

---

## Step 7: Configure Invoice Settings

### Customize Invoice Template for Construction

**HOW:**
1. Go to **Settings ⚙️** → **Custom form styles**
2. Click **New style** → **Invoice**
3. Under **Content**, add:
   - Project/Job name field
   - Service dates
   - Quantity and Rate columns
4. Under **Footer**, add:
   - Payment terms
   - Retention notice (if applicable)

**Sample Retention Notice Text:**
```
Payment terms: Net 30. Retention of 10% will be held until 
project completion and release of lien waivers.
```

Use the rate and release terms in your signed contract; an invoice footer does not create a right to withhold or collect. Many states cap retainage. For example, secondary sources report a 5% cap on most *private* California contracts entered into from January 1, 2026 (SB 61). Check your state's statute.

---

## Step 8: Initial Data Entry Strategy

### For New Construction Companies

Start fresh! Don't try to import years of old data. Instead:
1. Set a "go-live" date (e.g., start of month/quarter/year)
2. Enter opening balances as of that date
3. Only enter active projects going forward

### For Converting from Another System

**Minimum Data to Migrate:**
- [ ] Chart of Accounts (modified for construction)
- [ ] Customer list with open balances
- [ ] Vendor list with open balances  
- [ ] Active project list with:
  - Contract value (original plus approved change orders)
  - Estimated total cost (needed for % complete)
  - Costs incurred to date
  - Billings to date
  - Retention held (receivable and payable)

**Don't Migrate:**
- Closed projects (unless needed for warranty tracking)
- Transaction-level detail from old system
- Old *paid* invoices (enter each open invoice and bill individually so aging works)

Keep read-only access or a full backup of the old system. You will need the detail for tax, audit, warranty and lien questions.

---

## Verification Checklist

Before proceeding to Job Costing Setup, verify:

- [ ] QBO Plus or Advanced subscription active
- [ ] Projects feature enabled
- [ ] Class tracking enabled (segments, not one class per job)
- [ ] Accrual accounting method set
- [ ] Fiscal year configured
- [ ] Naming convention documented
- [ ] At least one test project created
- [ ] Products/Services for income items created
- [ ] Products/Services for expense items created
- [ ] Billable expense tracking enabled

---

## Common Setup Mistakes

| Mistake | Consequence | Solution |
|---------|-------------|----------|
| Using Classes instead of Projects | Lose project dashboard features | Enable Projects, use Classes for job types |
| Cash basis accounting | Inaccurate job profitability | Switch to accrual |
| No naming convention | Chaos as job count grows | Establish convention NOW |
| Generic products/services | No cost category visibility | Create detailed items |
| Skipping billable expense setup | Manual tracking of pass-throughs | Enable feature |

---

## Next Steps

Your QBO is now configured for construction accounting basics. In the next chapter, we'll build on this foundation with [Job Costing Setup](./tutorials/03-job-costing-setup.md), where you'll learn to track labor, materials, and subcontractor costs by project.

---

*[← Previous: Introduction](./01-introduction.md) | [Next: Job Costing Setup →](./tutorials/03-job-costing-setup.md)*
