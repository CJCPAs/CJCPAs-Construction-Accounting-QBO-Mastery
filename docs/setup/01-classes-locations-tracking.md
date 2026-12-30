# Classes, Locations, and Tracking Protocols for Construction

## Overview

QuickBooks Online provides powerful tracking dimensions that are **essential** for construction accounting. Understanding when and how to use Classes, Locations, and Custom Fields is the difference between having a general ledger and having a true job costing system.

> ⚠️ **Disclaimer**: This guide is for informational purposes only. Consult with a qualified CPA before implementing. See full [disclaimer](../../README.md#%EF%B8%8F-important-disclaimer).

> **Which one for jobs?** Use **Projects** for individual jobs and **Classes** for divisions, segments or types of work. QBO Plus allows only **40 classes and locations combined**, so one class per job runs out fast. One class per job makes sense only on QBO Advanced (unlimited), or if you will never come near 40 in total. Limits as of December 2026: [Intuit usage limits](https://quickbooks.intuit.com/learn-support/en-us/help-article/intuit-subscriptions/learn-usage-limits-quickbooks-online/L6THMltE4_US_en_US).

---

## Table of Contents

1. [Understanding QBO Tracking Dimensions](#understanding-qbo-tracking-dimensions)
2. [Classes: The Foundation of Job Costing](#classes-the-foundation-of-job-costing)
3. [Locations: Multi-Site Operations](#locations-multi-site-operations)
4. [Custom Fields: Extending Your Tracking](#custom-fields-extending-your-tracking)
5. [Project Tracking (QBO Plus/Advanced)](#project-tracking-qbo-plusadvanced)
6. [Tracking Protocol Decision Framework](#tracking-protocol-decision-framework)
7. [Implementation Walkthroughs](#implementation-walkthroughs)
8. [Best Practices and Common Mistakes](#best-practices-and-common-mistakes)

---

## Understanding QBO Tracking Dimensions

### What Are Tracking Dimensions?

Tracking dimensions allow you to categorize transactions beyond the basic chart of accounts. Think of them as additional "tags" you can apply to transactions.

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        TRANSACTION ANATOMY                                   │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│   BILL #4521 - ABC Lumber Supply                                            │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │  LINE 1: 2x4 Framing Lumber                   $2,450.00              │   │
│   │  ├── Account: 51000 - Direct Materials                               │   │
│   │  ├── Class: Residential (TYPE OF WORK)                               │   │
│   │  └── Project: Smith Residence (JOB)                                  │   │
│   ├─────────────────────────────────────────────────────────────────────┤   │
│   │  LINE 2: Trim Package                         $1,800.00              │   │
│   │  ├── Account: 51000 - Direct Materials                               │   │
│   │  ├── Class: Remodel (TYPE OF WORK)                                   │   │
│   │  └── Project: Johnson Remodel (JOB)                                  │   │
│   ├─────────────────────────────────────────────────────────────────────┤   │
│   │  WHOLE BILL: Location: North Region (one location per transaction)   │   │
│   └─────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Available Tracking Options

| Feature | QBO Simple Start | QBO Essentials | QBO Plus | QBO Advanced |
|---------|-----------------|----------------|----------|--------------|
| Classes | ❌ | ❌ | ✅ (40 combined with locations) | ✅ Unlimited |
| Locations | ❌ | ❌ | ✅ (40 combined with classes) | ✅ Unlimited |
| Projects | ❌ | ❌ | ✅ | ✅ (adds phases, change orders, WIP report) |
| Chart of accounts | Check limits | Check limits | 250 accounts | Unlimited |
| Custom Fields | Limited | Limited | 4 per transaction | 12 per transaction |
| Tags | ✅ | ✅ | ✅ | ✅ |

Sources: [usage limits](https://quickbooks.intuit.com/learn-support/en-us/help-article/intuit-subscriptions/learn-usage-limits-quickbooks-online/L6THMltE4_US_en_US), [custom fields](https://quickbooks.intuit.com/learn-support/en-us/help-article/customize-forms/add-custom-fields-sales-forms-purchase-orders/L6saJYHdg_US_en_US), [Projects](https://quickbooks.intuit.com/learn-support/en-us/help-article/job-costing/set-use-projects/L60zOagsN_US_en_US).

### Why This Matters for Construction

```
┌─────────────────────────────────────────────────────────────────────────────┐
│              WITHOUT TRACKING          │          WITH TRACKING             │
├────────────────────────────────────────┼────────────────────────────────────┤
│                                        │                                    │
│  P&L Shows:                            │  P&L by JOB Shows:                 │
│  ─────────                             │  ────────────────                  │
│  Revenue: $1,500,000                   │  Smith Residence:                  │
│  Materials: $400,000                   │    Revenue: $450,000               │
│  Labor: $350,000                       │    Materials: $120,000             │
│  Subs & Equip: $250,000                │    Labor: $105,000                 │
│  ─────────────                         │    Subs & Equip: $90,000           │
│  Gross Profit: $500,000                │    Gross Profit: $135,000 (30.0%)  │
│                                        │                                    │
│  ❓ Which jobs are profitable?         │  Johnson Remodel:                   │
│  ❓ Where are we losing money?         │    Revenue: $280,000                │
│  ❓ What's our margin by job type?     │    Materials: $95,000               │
│                                        │    Labor: $78,000                  │
│                                        │    Subs & Equip: $63,000           │
│                                        │    Gross Profit: $44,000 (15.7%)   │
│                                        │                                    │
│                                        │  ✅ Clear job profitability        │
│                                        │  ✅ Identifies problem jobs        │
│                                        │  ✅ Supports WIP calculations      │
│                                        │                                    │
└────────────────────────────────────────┴────────────────────────────────────┘
```

---

## Classes: The Foundation of Job Costing

### What Are Classes?

Classes are a tracking dimension you can put on each line of a transaction. For most contractors, **Projects = Jobs** and **Classes = divisions or types of work** (for example Residential, Commercial, Service, Overhead). If you are on QBO Advanced, or you run only a few jobs, you may also create a class for each job. Examples of both are below.

### WHY Classes Are Critical (GAAP Connection)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    GAAP PRINCIPLE: MATCHING                                  │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Under ASC 606, each contract's revenue is measured by its own progress,    │
│  usually costs to date ÷ total estimated costs. For construction:           │
│                                                                              │
│  • Revenue is recognized on a PROJECT-BY-PROJECT basis                      │
│  • Costs must be tracked at the PROJECT level to calculate:                 │
│    - Percentage of completion                                                │
│    - Over/under billing                                                      │
│    - Job profitability                                                       │
│                                                                              │
│  Projects give you this job-level tracking. (So do job classes, if your     │
│  plan has room for them.)                                                   │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Enabling Classes in QBO

**Step-by-Step:**

1. **Navigate to Settings**
   ```
   ⚙️ Gear Icon → Account and settings
   ```

2. **Go to Advanced Tab**
   ```
   Account and Settings → Advanced → Categories
   ```

3. **Enable Class Tracking**
   ```
   Toggle ON: "Track classes"
   Optional: "Warn me when a transaction isn't assigned a class"
   ```

4. **Configure Class Assignment**
   ```
   Select: "One to each row in transaction"
   (This allows different lines to have different classes)
   ```

5. **Save and Close**

### Class Structure for Construction

#### Option 1: Flat Structure (Small Contractors)

```
CLASSES (All at same level):
├── RESIDENTIAL
├── COMMERCIAL
├── GOVERNMENT
├── SERVICE
├── OVERHEAD (Non-job expenses)
└── EQUIPMENT (Equipment costs to allocate)

JOBS go in Projects:
├── 2026-001 Smith Residence
├── 2026-002 Johnson Kitchen Remodel
└── 2026-003 ABC Commercial Buildout
```

**Best For:**
- Most contractors on QBO Plus
- Simple project structures
- Easy reporting needs

#### Option 2: Hierarchical Structure (Mid-Size Contractors)

```
CLASSES (Parent/Child):
├── RESIDENTIAL
│   ├── New Homes
│   └── Remodels & Additions
├── COMMERCIAL
│   ├── Ground-Up
│   └── Tenant Improvements
├── GOVERNMENT
├── OVERHEAD
│   ├── General & Administrative
│   ├── Marketing
│   └── Shop/Yard
└── EQUIPMENT
    ├── Equipment Pool
    └── Small Tools
```

**Best For:**
- Multiple project types
- Need for rollup reporting

Count parents, sub-classes and locations together against the Plus limit of 40.

#### Option 3: Phase-Based Structure (Large Projects)

**QBO Advanced only.** This uses about 9 classes per job, so four jobs would nearly fill the Plus limit. Before you build it, look at the project phases and phase budgets now included in Advanced; they may do this without classes.

```
CLASSES:
├── 2026-001 Smith Residence
│   ├── 2026-001-PRE Preconstruction
│   ├── 2026-001-SITE Site Work
│   ├── 2026-001-FND Foundation
│   ├── 2026-001-FRM Framing
│   ├── 2026-001-MEP Mechanical/Electrical/Plumbing
│   ├── 2026-001-FIN Finishes
│   ├── 2026-001-CO Change Orders
│   └── 2026-001-CLOSE Closeout
├── 2026-002 Johnson Remodel
│   └── (Same phase structure)
└── OVERHEAD
```

**Best For:**
- Large projects ($500K+)
- Phased billing requirements
- Detailed cost tracking needs

### Creating Classes: Step-by-Step

**Method 1: Manual Creation**

1. Navigate to Lists
   ```
   ⚙️ Gear Icon → All Lists → Classes
   ```

2. Click "New"

3. Enter Class Details:
   ```
   Name: Remodels & Additions
   Parent Class: RESIDENTIAL (if using hierarchy)
   ```

4. Save

**Method 2: Import via CSV** (if your account offers a class import; not all do)

1. Prepare CSV file:
   ```csv
   Name,Parent
   "New Homes","RESIDENTIAL"
   "Remodels & Additions","RESIDENTIAL"
   "Tenant Improvements","COMMERCIAL"
   ```

2. Navigate to Import:
   ```
   ⚙️ Gear Icon → Import data → Classes (if listed)
   ```

3. Upload and map columns

4. Import

### Class Naming Conventions

Use this format for **projects**, and for job classes if you have them.

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    RECOMMENDED NAMING CONVENTION                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Format: YYYY-NNN Description                                                │
│                                                                              │
│  Examples:                                                                   │
│  • 2026-001 Smith Residence                                                  │
│  • 2026-002 Johnson Kitchen Remodel                                          │
│  • 2026-010 ABC Corp Office TI                                               │
│                                                                              │
│  WHY THIS FORMAT:                                                            │
│  ┌───────────────────────────────────────────────────────────────────────┐  │
│  │  YYYY    → Year started (helps with archiving)                         │  │
│  │  NNN     → Sequential number (ensures uniqueness)                      │  │
│  │  Desc    → Human-readable name (for quick identification)              │  │
│  └───────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
│  ALTERNATIVE FORMATS:                                                        │
│  • Customer-based: SMITH-2026-01                                             │
│  • Address-based: 123-MAIN-ST                                                │
│  • Contract-based: CONTRACT-45678                                            │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Assigning Classes to Transactions

**On Bills (AP):**

```
┌─────────────────────────────────────────────────────────────────────────────┐
│  BILL #4521 - ABC Lumber Supply                        [Save] [Cancel]      │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Vendor: ABC Lumber Supply           Terms: Net 30                           │
│  Bill Date: 03/15/2026               Due Date: 04/14/2026                    │
│                                                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │ Category Details                                                    │    │
│  ├──────────────┬──────────────────────┬──────────────┬───────────────┤    │
│  │ CATEGORY     │ DESCRIPTION          │ AMOUNT       │ PROJECT       │    │
│  ├──────────────┼──────────────────────┼──────────────┼───────────────┤    │
│  │ 51100 Matls  │ 2x4 Framing Lumber   │ $2,450.00    │ 2026-001 ▼    │    │
│  │ 51700 Matls  │ Trim Package         │ $1,800.00    │ 2026-002 ▼    │    │
│  │ 51800 Matls  │ Misc Hardware        │ $245.00      │ 2026-001 ▼    │    │
│  └──────────────┴──────────────────────┴──────────────┴───────────────┘    │
│                                                                              │
│  ⚠️ IMPORTANT: Each line can have a DIFFERENT customer/project and class!   │
│     (There is a CLASS column too.) This lets you split one bill by job.     │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

**On Invoices (AR):**

```
┌─────────────────────────────────────────────────────────────────────────────┐
│  INVOICE #1001 - Smith Family Trust                    [Save] [Send]        │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Customer: Smith Family Trust / Project 2026-001     Terms: Net 30          │
│  Invoice Date: 03/20/2026            Due Date: 04/19/2026                    │
│                                                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │ Product/Service Details                                             │    │
│  ├────────────────────┬──────────────────┬───────────────┬────────────┤    │
│  │ PRODUCT/SERVICE    │ DESCRIPTION      │ AMOUNT        │ CLASS      │    │
│  ├────────────────────┼──────────────────┼───────────────┼────────────┤    │
│  │ Progress Billing   │ Draw #3          │ $45,000.00    │ RESID.  ▼ │    │
│  │ Retainage Held     │ 10% Retainage    │ ($4,500.00)   │ RESID.  ▼ │    │
│  └────────────────────┴──────────────────┴───────────────┴────────────┘    │
│                                                                              │
│  Total: $40,500.00                                                           │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Locations: Multi-Site Operations

### What Are Locations?

Locations are a second tracking dimension, independent of Classes. They're typically used for:
- Geographic regions
- Branch offices
- Divisions
- Profit centers

### When to Use Locations (vs. Classes)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    LOCATION VS CLASS DECISION                                │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Use PROJECTS for: JOBS                                                     │
│  Use CLASSES for: TYPES OF WORK (can differ on each line)                   │
│  Use LOCATIONS for: BRANCHES/REGIONS (one per whole transaction)            │
│                                                                              │
│  Example: Multi-Branch Contractor                                            │
│  ┌───────────────────────────────────────────────────────────────────────┐  │
│  │                                                                        │  │
│  │  LOCATIONS           CLASSES          PROJECTS                         │  │
│  │  ─────────           ───────          ────────                         │  │
│  │  • North Region      • Residential    • 2026-001 Smith Residence       │  │
│  │  • South Region      • Commercial     • 2026-010 ABC Buildout          │  │
│  │  • West Region       • Service        • 2026-011 XYZ Restaurant        │  │
│  │  • Corporate         • Overhead                                        │  │
│  │                                                                        │  │
│  │  This allows reports like:                                             │  │
│  │  • P&L by Job (Project)                                                │  │
│  │  • P&L by Type of Work (Class)                                         │  │
│  │  • P&L by Region (Location)                                            │  │
│  │                                                                        │  │
│  └───────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Location Use Cases for Contractors

| Use Case | Location Structure |
|----------|-------------------|
| Multi-State Operations | States (TX, OK, NM) |
| Regional Branches | North, South, East, West |
| Service Lines | New Construction, Renovations, Service |
| Divisions | Residential, Commercial, Industrial |
| Cost Centers | Field Operations, Shop, Office |

### Enabling Locations

**Step-by-Step:**

1. Navigate to Settings
   ```
   ⚙️ Gear Icon → Account and settings
   ```

2. Go to Advanced Tab
   ```
   Account and Settings → Advanced → Categories
   ```

3. Enable Location Tracking
   ```
   Toggle ON: "Track locations"
   Label locations as: [Locations/Divisions/Regions - choose your label]
   ```

4. Save

A location applies to the **whole transaction**. Unlike classes, you cannot split it by line. If one bill covers two regions, enter two bills or use classes for that split.

### Location Structure Example

```
LOCATIONS:
├── NORTH REGION
│   ├── Dallas Office
│   └── Fort Worth Office
├── SOUTH REGION
│   ├── Houston Office
│   └── San Antonio Office
├── CORPORATE
│   ├── Main Office
│   └── Equipment Yard
└── UNASSIGNED
    └── (Catch-all for misc)
```

---

## Custom Fields: Extending Your Tracking

### What Are Custom Fields?

Custom fields add additional data points to transactions and lists. QBO Plus allows 4 per transaction; Advanced allows 12 per transaction and can also place fields on vendors and projects ([Intuit](https://quickbooks.intuit.com/learn-support/en-us/help-article/customize-forms/add-custom-fields-sales-forms-purchase-orders/L6saJYHdg_US_en_US)). Pick the few you will really use.

### Custom Field Ideas for Construction

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    RECOMMENDED CUSTOM FIELDS                                 │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ON CUSTOMERS:                                                               │
│  ┌───────────────────────────────────────────────────────────────────────┐  │
│  │  • Project Manager: [Dropdown: PM Names]                               │  │
│  │  • Job Type: [Dropdown: Residential/Commercial/Industrial]             │  │
│  │  • Contract Type: [Dropdown: Fixed Price/T&M/Cost Plus]                │  │
│  └───────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
│  ON VENDORS (QBO Advanced; on Plus, keep a separate compliance tracker):    │
│  ┌───────────────────────────────────────────────────────────────────────┐  │
│  │  • Trade: [Dropdown: Electrical/Plumbing/HVAC/etc]                     │  │
│  │  • Insurance Expiration: [Date]                                        │  │
│  │  • Bonding Limit: [Text]                                               │  │
│  └───────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
│  ON INVOICES:                                                                │
│  ┌───────────────────────────────────────────────────────────────────────┐  │
│  │  • Pay App Number: [Text: "Pay App #3"]                                │  │
│  │  • AIA Document: [Dropdown: G702/G703]                                 │  │
│  │  • Certified: [Yes/No]                                                 │  │
│  └───────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Creating Custom Fields

**Step-by-Step:**

1. Navigate to Custom Fields
   ```
   ⚙️ Gear Icon → Custom Fields (or Lists → Custom Fields)
   ```

2. Click "Add Field"

3. Configure Field:
   ```
   Name: Project Manager
   Data Type: Dropdown
   Categories: Customer
   Values: John Smith, Jane Doe, Mike Johnson
   ```

4. Set Visibility:
   ```
   ☑️ Show on forms (if applicable)
   ☑️ Show in reports
   ```

5. Save

---

## Project Tracking (QBO Plus/Advanced)

### Projects vs. Classes

QBO Plus and Advanced have a dedicated "Projects" feature. Here's how it compares:

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    PROJECTS VS CLASSES                                       │
├──────────────────────────────┬──────────────────────────────────────────────┤
│         CLASSES              │              PROJECTS                         │
├──────────────────────────────┼──────────────────────────────────────────────┤
│ • Tracking dimension only    │ • One place for each job                     │
│ • Class column on each line  │ • Built-in project dashboard                 │
│ • P&L by Class report        │ • Integrates with time tracking              │
│ • No estimates link          │ • Links to estimates and progress invoices   │
│ • 40 with locations on Plus  │ • Not counted in the 40-class limit          │
│ • Good for divisions and     │ • Good for jobs, job cost and WIP data       │
│   types of work              │                                              │
├──────────────────────────────┴──────────────────────────────────────────────┤
│                                                                              │
│  RECOMMENDATION: Use BOTH, for different things                             │
│  ─────────────────────────────────────────────────────────────────────────  │
│  • Create a PROJECT for each job (dashboard, time tracking, job P&L)        │
│  • Assign a CLASS for the division or type of work (rollup reporting)       │
│  • Do not create a matching class for every job on QBO Plus                 │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Creating a Project

**Step-by-Step:**

1. Navigate to Projects
   ```
   All apps → Projects (or the Projects item in your left menu)
   ```

2. Click "New Project"

3. Enter Project Details:
   ```
   Project Name: 2026-001 Smith Residence
   Customer: Smith Family Trust
   ```

4. Add Project Details:
   ```
   Notes: Single-family residence, 3,200 sq ft
   Start Date: 03/01/2026
   End Date: 09/30/2026
   ```

5. Save

### Linking Projects to Transactions

In QBO the project appears in the **Customer/Project** field, listed under its customer. Pick the project itself, not the parent customer:
- **Customer/Project**: Smith Family Trust: 2026-001 Smith Residence

This links the transaction to the project dashboard.

---

## Tracking Protocol Decision Framework

### Decision Tree

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    TRACKING DECISION FRAMEWORK                               │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  START: What do you need to track?                                           │
│                                                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │                                                                      │    │
│  │  JOBS/PROJECTS?                                                      │    │
│  │       │                                                              │    │
│  │       ├── YES → Use PROJECTS (QBO Plus/Advanced)                     │    │
│  │       │         └── Add a CLASS for the type of work                 │    │
│  │       │                                                              │    │
│  │  ORGANIZATIONAL STRUCTURE?                                           │    │
│  │       │                                                              │    │
│  │       ├── Multi-location/region? → Use LOCATIONS                     │    │
│  │       ├── Multiple divisions? → Use CLASSES or LOCATIONS             │    │
│  │       └── Single location? → Skip LOCATIONS                          │    │
│  │                                                                      │    │
│  │  ADDITIONAL DATA POINTS?                                             │    │
│  │       │                                                              │    │
│  │       ├── Project Manager? → CUSTOM FIELD                            │    │
│  │       ├── Job Type? → CLASS (or CUSTOM FIELD)                        │    │
│  │       ├── Insurance expiration? → CUSTOM FIELD (Advanced) or tracker │    │
│  │       └── Informal grouping? → TAGS                                  │    │
│  │                                                                      │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Recommended Configurations by Company Size

#### Small Contractor (< 20 jobs/year, 1 location)

```
TRACKING SETUP:
├── Projects: YES (one per job)
├── Classes: Optional (type of work + OVERHEAD)
├── Locations: NO
└── Custom Fields: Optional

Example:
- Project: 2026-001 Smith Residence
- Project: 2026-002 Johnson Remodel
- Classes: RESIDENTIAL, SERVICE, OVERHEAD
```

#### Mid-Size Contractor (20-100 jobs/year, multiple locations)

```
TRACKING SETUP:
├── Projects: YES (one per job)
├── Classes: YES (by type of work, flat or hierarchical)
├── Locations: YES (by region/branch)
└── Custom Fields: YES (PM, contract type)

Keep classes + locations at 40 or fewer on Plus.

Example:
- Project: 2026-001 Smith Residence
- Class: RESIDENTIAL > Remodels & Additions
- Location: North Region > Dallas Office
```

#### Large Contractor (100+ jobs/year, complex structure)

```
TRACKING SETUP:
├── QBO Advanced (or a construction accounting system)
├── Projects: YES (with phases, phase budgets and time tracking)
├── Classes: YES (by division and type of work)
├── Locations: YES (by region)
└── Custom Fields: YES (multiple)

Example:
- Project: 2026-001 Smith Residence, Phase: Foundation
- Class: RESIDENTIAL > New Homes
- Location: North Region
```

---

## Implementation Walkthroughs

### Walkthrough 1: Setting Up a New Job

**Scenario:** You've won a new project "2026-015 Martinez Custom Home" and need to set up tracking.

**Step 1: Create the Customer (if new)**

```
1. Go to: All apps → Customers (or Sales → Customers) → New Customer
2. Enter:
   - Display Name: Martinez Family
   - Company: Martinez Custom Home LLC
   - Address: 456 New Build Lane
   - Payment Terms: Net 30
3. Save
```

**Step 2: Check the Class**

```
1. Go to: ⚙️ → All Lists → Classes
2. Confirm the type-of-work class exists (here: RESIDENTIAL > New Homes)
3. Add it only if it is missing. Do not add a class for this one job
   unless you use job classes on QBO Advanced
```

**Step 3: Create the Project (QBO Plus/Advanced)**

```
1. Go to: All apps → Projects
2. Click: New Project
3. Enter:
   - Project Name: 2026-015 Martinez Custom Home
   - Customer: Martinez Family
   - Notes: 4,500 sq ft custom home
4. Save
```

**Step 4: Create Sub-Customer for Job (Alternative to Project)**

```
1. Go to: All apps → Customers (or Sales → Customers)
2. Select: Martinez Family
3. Click: Add sub-customer
4. Enter:
   - Display Name: 2026-015 Martinez Custom Home
   - ☑️ Bill with parent: NO (if separate billing)
5. Save
```

### Walkthrough 2: Recording a Multi-Job Bill

**Scenario:** You receive a bill from ABC Lumber for materials going to three different jobs.

**Step 1: Create the Bill**

```
1. Go to: + Create → Bill
2. Select Vendor: ABC Lumber Supply
3. Enter Header:
   - Bill Date: 03/15/2026
   - Due Date: 04/14/2026
   - Bill No: 78451
```

**Step 2: Enter Line Items with Projects and Classes**

```
Line 1:
- Category: 51000 - Direct Materials
- Description: 2x4 Studs (Smith job)
- Amount: $2,450.00
- Customer/Project: 2026-001 Smith Residence
- Class: RESIDENTIAL > New Homes

Line 2:
- Category: 51000 - Direct Materials
- Description: Trim Package (Johnson job)
- Amount: $1,800.00
- Customer/Project: 2026-002 Johnson Remodel
- Class: RESIDENTIAL > Remodels & Additions

Line 3:
- Category: 51000 - Direct Materials
- Description: Deck Lumber (Martinez job)
- Amount: $3,200.00
- Customer/Project: 2026-015 Martinez Custom Home
- Class: RESIDENTIAL > New Homes
```

**Step 3: Verify and Save**

```
Total: $7,450.00
- Smith: $2,450.00
- Johnson: $1,800.00
- Martinez: $3,200.00

Click: Save and Close
```

### Walkthrough 3: Running a P&L by Job

**Step 1: Navigate to Reports**

```
1. Go to: Reports
2. Search: "Profit and Loss by Customer" (projects show under each customer)
3. Click the report. For one job, open the project → Project Reports
4. For divisions or types of work, use "Profit and Loss by Class" instead
```

**Step 2: Customize Report**

```
1. Click: Customize
2. Set Date Range: This Fiscal Year for the income statement, or
   All Dates for job-to-date costs (needed for WIP)
3. Accounting method: Accrual
4. Click: Run Report
```

**Step 3: Interpret Results**

```
                          Smith      Johnson    Martinez    OVERHEAD    TOTAL
                        Residence    Remodel     Custom
─────────────────────────────────────────────────────────────────────────────
Revenue                 $450,000    $280,000    $125,000           -   $855,000
  Contract Revenue       450,000     280,000     125,000           -    855,000

Cost of Revenue
  Materials              120,000      95,000      45,000           -    260,000
  Labor                  105,000      78,000      32,000           -    215,000
  Subcontractors          75,000      55,000      25,000           -    155,000
  Equipment               15,000       8,000       5,000           -     28,000
─────────────────────────────────────────────────────────────────────────────
Gross Profit            $135,000     $44,000     $18,000           -   $197,000
Gross Margin              30.0%       15.7%       14.4%            -      23.0%
```

---

## Best Practices and Common Mistakes

### Best Practices

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         BEST PRACTICES                                       │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  1. CONSISTENCY IS KEY                                                       │
│     • Use same naming convention for all projects                           │
│     • Assign a project on every job cost, and a class where you use them    │
│     • Review transactions with no project or class weekly                   │
│                                                                              │
│  2. KEEP IT SIMPLE                                                           │
│     • Start with flat class structure, add hierarchy later                  │
│     • Don't create more tracking than you'll use                            │
│     • Focus on what helps decision-making                                   │
│                                                                              │
│  3. ARCHIVE COMPLETED JOBS                                                   │
│     • Mark the project complete when work and warranty items are done       │
│     • Don't delete projects or classes that have history                    │
│     • Make inactive only after final retention release                      │
│                                                                              │
│  4. SEPARATE OVERHEAD                                                        │
│     • Always have an OVERHEAD class for non-job expenses                    │
│     • Review overhead regularly for misclassified items                     │
│     • Allocate equipment costs monthly                                      │
│                                                                              │
│  5. TRAIN YOUR TEAM                                                          │
│     • Create class selection guide for common scenarios                     │
│     • Review new employee entries for first month                           │
│     • Run "Unclassified" report weekly                                      │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Common Mistakes

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         COMMON MISTAKES                                      │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ❌ MISTAKE 1: Not assigning classes to ALL transactions                    │
│     Fix: Enable "Warn me when transaction isn't assigned a class"           │
│     It is only a warning, so run a weekly check for "Not specified"         │
│                                                                             │
│  ❌ MISTAKE 2: One class per job on QBO Plus                                 │
│     Fix: Use Projects for jobs. Classes and locations share a limit of 40   │
│     Save classes for divisions and types of work                            │
│                                                                              │
│  ❌ MISTAKE 3: Deleting classes instead of archiving                        │
│     Fix: Make the class inactive; history stays on old transactions         │
│     Then review reports to confirm nothing was left unassigned              │
│                                                                              │
│  ❌ MISTAKE 4: Inconsistent naming conventions                              │
│     Fix: Establish naming standard: "YYYY-NNN Description"                  │
│     Document in procedures manual                                           │
│                                                                              │
│  ❌ MISTAKE 5: Not using parent classes for rollup reporting                │
│     Fix: Structure classes hierarchically by job type                       │
│     Enables summary reports by category (Residential, Commercial)           │
│                                                                              │
│  ❌ MISTAKE 6: Confusing Projects with Classes                               │
│     Fix: Projects answer "which job?" Classes answer "which kind of work?"  │
│     Coding only the class leaves the job cost report empty                  │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Quick Reference Card

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    TRACKING QUICK REFERENCE                                  │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  CLASSES                                                                     │
│  • Purpose: Division or type-of-work tracking                               │
│  • Enable: Settings → Advanced → Categories → Track classes                 │
│  • Location: ⚙️ → All Lists → Classes                                       │
│  • Limit: 40 combined with locations (Plus), unlimited (Advanced)           │
│                                                                              │
│  LOCATIONS                                                                   │
│  • Purpose: Branch/Region/Division tracking                                  │
│  • Enable: Settings → Advanced → Track locations                            │
│  • Location: ⚙️ → All Lists → Locations                                     │
│  • Use: If multi-site operations (one per whole transaction)                │
│                                                                              │
│  PROJECTS                                                                    │
│  • Purpose: Individual jobs                                                 │
│  • Available: QBO Plus and Advanced                                         │
│  • Location: All apps → Projects                                            │
│  • Use: On EVERY job cost and job invoice                                   │
│                                                                              │
│  CUSTOM FIELDS                                                               │
│  • Purpose: Additional data points                                           │
│  • Available: 4 per transaction (Plus), 12 (Advanced)                       │
│  • Location: ⚙️ → Custom Fields                                             │
│  • Use: PM, job type, contract type, etc.                                   │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Next Steps

Now that you understand tracking protocols, continue to:
- [Company Settings](./02-company-settings.md) - Configure QBO for construction
- [Job Costing Setup](../tutorials/03-job-costing-setup.md) - Implement full job costing
- [Chart of Accounts](../templates/09-chart-of-accounts.md) - Set up your COA

---

*[Back to Main Guide](../../README.md)*
