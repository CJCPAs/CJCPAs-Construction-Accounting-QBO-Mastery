# Construction Software Integrations

## Overview

QuickBooks Online integrates with many construction-specific software tools. This guide covers the most common integrations, setup procedures, and best practices for keeping your systems in sync. Products, prices and sync features below are as of December 2026; confirm them on the vendor's own page before you buy.

> ⚠️ **Disclaimer**: This guide is for informational purposes only. Third-party integrations may change without notice. Consult with software vendors for current capabilities. See full [disclaimer](../../README.md#%EF%B8%8F-important-disclaimer).

---

## Table of Contents

1. [Integration Overview](#integration-overview)
2. [Project Management Integrations](#project-management-integrations)
3. [Time Tracking Integrations](#time-tracking-integrations)
4. [Estimating Software Integrations](#estimating-software-integrations)
5. [Payment Processing Integrations](#payment-processing-integrations)
6. [Document Management](#document-management)
7. [Data Import/Export Best Practices](#data-importexport-best-practices)
8. [Troubleshooting Integration Issues](#troubleshooting-integration-issues)

---

## Integration Overview

### QBO App Marketplace

```
Navigation: All apps → Apps → Find Apps (or apps.intuit.com). Menus vary by account;
if you do not see Apps, use the search box.

┌─────────────────────────────────────────────────────────────────────────────┐
│                    QBO APP CATEGORIES FOR CONSTRUCTION                       │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  PROJECT MANAGEMENT                                                          │
│  ├── Procore                                                                 │
│  ├── Buildertrend                                                            │
│  ├── JobTread                                                               │
│  └── Knowify                                                                │
│                                                                              │
│  TIME TRACKING                                                               │
│  ├── QuickBooks Time (TSheets)                                              │
│  ├── Clockify                                                                │
│  ├── BusyBusy                                                                │
│  └── Arcoro Time (formerly ExakTime)                                        │
│                                                                              │
│  ESTIMATING                                                                  │
│  ├── Buildxact                                                               │
│  ├── Clear Estimates                                                         │
│  ├── JobNimbus                                                               │
│  └── Stack                                                                   │
│                                                                              │
│  PAYMENTS                                                                    │
│  ├── QuickBooks Payments                                                    │
│  ├── PaySimple                                                               │
│  └── BILL (formerly Bill.com)                                               │
│                                                                              │
│  DOCUMENT MANAGEMENT                                                         │
│  ├── SmartVault                                                              │
│  ├── Hubdoc (owned by Xero)                                                 │
│  └── Receipt Bank (Dext)                                                     │
│                                                                              │
│  PAYROLL/HR                                                                  │
│  ├── QuickBooks Payroll                                                     │
│  ├── Gusto                                                                   │
│  └── ADP                                                                     │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Integration Types

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    TYPES OF INTEGRATIONS                                     │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  TYPE 1: NATIVE/DIRECT INTEGRATION                                           │
│  ──────────────────────────────────                                          │
│  • Built-in connection through QBO Apps marketplace                         │
│  • Usually two-way sync                                                      │
│  • Supported by both vendors                                                │
│  • Examples: QuickBooks Time, Procore, Buildertrend                         │
│                                                                              │
│  TYPE 2: THIRD-PARTY CONNECTOR                                               │
│  ─────────────────────────────                                               │
│  • Uses middleware like Zapier, Workato, or custom connector                │
│  • May have limitations or delays                                           │
│  • Examples: Many CRMs, specialized tools                                   │
│                                                                              │
│  TYPE 3: MANUAL EXPORT/IMPORT                                                │
│  ────────────────────────────                                                │
│  • Export from one system, import to QBO                                    │
│  • No real-time sync                                                         │
│  • Requires careful mapping and verification                                │
│  • Examples: Legacy software, unsupported tools                             │
│                                                                              │
│  TYPE 4: API INTEGRATION                                                     │
│  ───────────────────────                                                     │
│  • Custom development using QBO API                                         │
│  • Requires developer resources                                              │
│  • Fully customizable                                                        │
│  • Examples: Custom ERP connections                                          │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Project Management Integrations

### Procore Integration

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    PROCORE + QBO INTEGRATION                                 │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  WHAT SYNCS (Procore-built connector):                                      │
│  ─────────────────────────────────────────────────────────────────────────  │
│  Procore → QBO:                                                             │
│  • Subcontractor invoices → Vendor bills                                    │
│    (after an Accounting Approver accepts and exports them)                  │
│  • Vendors and new projects/jobs                                            │
│  • WBS/cost codes → QBO products and services                               │
│                                                                             │
│  QBO → Procore:                                                             │
│  • Job costs (once a day, or on demand)                                     │
│  • Subcontractor invoice payments                                           │
│  • Vendors                                                                  │
│                                                                             │
│  DOES NOT SYNC: commitments (subcontracts and POs), commitment change       │
│  orders, budgets, prime contract change orders, negative invoices.          │
│  Enter those in QBO yourself if you need them there.                        │
│                                                                             │
│  LIMITS: one QBO company per Procore company; new projects only;            │
│  single-tier cost codes are not supported.                                  │
│                                                                              │
│  SETUP STEPS (menus vary; follow Procore's current guide):                  │
│  ─────────────────────────────────────────────────────────────────────────  │
│  1. Ask Procore to enable the QuickBooks Online connector                   │
│  2. Name an Accounting Approver                                             │
│  3. Authenticate with QBO credentials                                       │
│  4. Match vendors, then export cost codes to QBO services                   │
│  5. Map each exported service to the correct QBO account                    │
│  6. Test with one new project before rolling out                            │
│                                                                              │
│  BEST PRACTICES:                                                             │
│  ────────────────                                                            │
│  • Procore for commitments, budgets and approvals                           │
│  • QBO for posted costs, payments and financials                            │
│  • Refresh job costs before month-end reports                               │
│  • Review sync log for errors                                               │
│  • Maintain consistent naming (vendors, cost codes)                         │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

Source: [Procore: Things to Know about the QuickBooks Online connector](https://support.procore.com/products/online/user-guide/company-level/erp-integrations/qbo/things-to-know).

### Buildertrend Integration

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    BUILDERTREND + QBO INTEGRATION                            │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  WHAT SYNCS:                                                                 │
│  ───────────                                                                 │
│  Buildertrend → QBO:                                                        │
│  • Bills (when created for a job, ready for payment, or paid;               │
│    you choose the trigger)                                                  │
│  • Customer invoices, deposits and credit memos                             │
│  • Time clock entries                                                       │
│                                                                             │
│  Buildertrend's help pages do not list purchase orders as syncing.          │
│  Confirm with Buildertrend before relying on it.                            │
│                                                                             │
│  MAPPING: each Buildertrend cost code must be linked to a QBO product       │
│  or service.                                                                │
│                                                                              │
│  SETUP STEPS:                                                                │
│  ─────────────                                                               │
│  1. In Buildertrend: Settings → Integrations                                │
│  2. Select QuickBooks Online                                                │
│  3. Connect and authenticate                                                 │
│  4. Link cost codes to QBO products and services                            │
│  5. Configure sync preferences                                               │
│  6. Test with sample transaction                                            │
│                                                                              │
│  IDEAL FOR:                                                                  │
│  ───────────                                                                 │
│  • Residential builders                                                      │
│  • Remodelers                                                                │
│  • Custom home builders                                                      │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

Source: [Buildertrend: QuickBooks Online Integration Overview](https://buildertrend.com/help-article/quickbooks-online-integration-overview/).

### CoConstruct Integration

**Do not choose CoConstruct for a new setup.** Buildertrend has owned it since 2021. It is reported to be closed to new customers, with existing customers being moved to Buildertrend, and one November 2026 report says no new projects can be created after March 31, 2027 ([Projul migration guide](https://projul.com/blog/coconstruct-shutdown-migration-guide/), a competitor's page; confirm dates with Buildertrend).

If you still use it:

- Ask Buildertrend for your account's migration date in writing.
- Export and store contracts, change orders, selections, invoices and job cost reports before access ends.
- Finish or cut over jobs at a month-end, then tie open A/R, A/P and job costs to QBO before you disconnect the sync.

### Integration Comparison

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    PROJECT MANAGEMENT COMPARISON                             │
├───────────────┬──────────────┬──────────────┬──────────────┬────────────────┤
│               │ Procore      │ Buildertrend │ Knowify      │ JobTread       │
├───────────────┼──────────────┼──────────────┼──────────────┼────────────────┤
│ Often used by │ Commercial   │ Residential  │ Trade        │ Residential    │
│               │ Large GCs    │ Remodelers   │ contractors  │ Smaller firms  │
├───────────────┼──────────────┼──────────────┼──────────────┼────────────────┤
│ QBO Sync      │ Yes          │ Yes          │ Yes          │ Yes            │
├───────────────┼──────────────┼──────────────┼──────────────┼────────────────┤
│ Reported      │ By quote     │ By quote     │ $149-$399/mo │ About $199/mo  │
│ price         │              │              │ Job costing  │ with 1 user,   │
│ (Dec 2026)    │              │              │ from $399    │ + $20/user     │
└───────────────┴──────────────┴──────────────┴──────────────┴────────────────┘
```

Prices are from third-party reviews ([Knowify](https://fervorstudio.ca/news/knowify-review-pricing-alternatives/), [JobTread](https://projul.com/blog/best-job-costing-software-for-contractors/)), not vendor quotes. Ask each vendor exactly which records sync and in which direction.

---

## Time Tracking Integrations

### QuickBooks Time (TSheets)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    QUICKBOOKS TIME + QBO                                     │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  This is the NATIVE time tracking solution owned by Intuit.                 │
│                                                                              │
│  FEATURES:                                                                   │
│  ─────────                                                                   │
│  • Mobile app for field workers                                              │
│  • GPS tracking and geofencing                                               │
│  • Photo clock-in                                                            │
│  • Job/customer/class assignment                                            │
│  • Overtime calculation                                                      │
│  • PTO tracking                                                              │
│  • Direct sync to QBO Payroll                                               │
│  • Scheduling                                                                │
│                                                                              │
│  SYNC DETAILS:                                                               │
│  ─────────────                                                               │
│  QB Time → QBO:                                                              │
│  • Time entries (hours, job, class)                                         │
│  • Employee data                                                             │
│  • Overtime calculations                                                     │
│                                                                              │
│  QBO → QB Time:                                                              │
│  • Customers/Jobs                                                            │
│  • Classes                                                                   │
│  • Service items                                                             │
│                                                                              │
│  SETUP:                                                                      │
│  ──────                                                                      │
│  1. Go to All apps → Apps → Find Apps → QuickBooks Time                     │
│  2. Subscribe and connect                                                    │
│  3. Sync customers and jobs                                                  │
│  4. Configure job costing settings                                          │
│  5. Invite employees to mobile app                                          │
│  6. Set up approval workflow                                                │
│                                                                              │
│  PRICING (as reported, December 2026; confirm with Intuit):                 │
│  ─────────────────────────────────────────────────────────────────────────  │
│  • Time Premium: $20/mo + $10/user                                          │
│  • Time Elite: $40/mo + $12/user                                            │
│  • Time tracking is bundled with Workforce Premium and Elite payroll.       │
│    Sources conflict on whether Time is still sold on its own.               │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

Price source (secondary): [QuickBooks Time pricing, HRPresso](https://hrpresso.com/blog/quickbooks-time-pricing).

### BusyBusy (Construction-Specific)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    BUSYBUSY + QBO                                            │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Built specifically for construction, includes:                              │
│                                                                              │
│  FEATURES:                                                                   │
│  ─────────                                                                   │
│  • GPS time tracking                                                         │
│  • Facial recognition clock-in                                              │
│  • Equipment time tracking                                                   │
│  • Material tracking                                                         │
│  • Safety checklists                                                         │
│  • Field notes and photos                                                    │
│  • Cost code tracking                                                        │
│                                                                              │
│  SYNC TO QBO (per the vendor):                                              │
│  ─────────────────────────────────────────────────────────────────────────  │
│  • Regular, overtime, double time and PTO hours                             │
│  • Projects and employees                                                   │
│  • Confirm cost code and equipment-hour sync before you buy                 │
│                                                                              │
│  IDEAL FOR:                                                                  │
│  ───────────                                                                 │
│  • Contractors wanting construction-specific features                       │
│  • Equipment tracking alongside time                                        │
│  • Field documentation needs                                                │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Estimating Software Integrations

### Buildxact

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    BUILDXACT + QBO                                           │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Cloud-based estimating for residential builders                            │
│                                                                              │
│  SYNC CAPABILITIES (confirm current list with vendor):                      │
│  ──────────────────                                                          │
│  Buildxact → QBO:                                                            │
│  • Estimates (as QBO Estimates)                                             │
│  • Invoices                                                                  │
│  • Purchase orders                                                           │
│  • Supplier invoices                                                         │
│                                                                              │
│  QBO → Buildxact:                                                            │
│  • Customers                                                                 │
│  • Suppliers                                                                 │
│  • Chart of accounts                                                         │
│                                                                              │
│  WORKFLOW:                                                                   │
│  ─────────                                                                   │
│  1. Create estimate in Buildxact (with takeoffs)                            │
│  2. Win job - convert to project                                            │
│  3. Sync customer and estimate to QBO                                       │
│  4. Create invoices in Buildxact                                            │
│  5. Sync invoices to QBO for AR tracking                                    │
│  6. Bills/POs sync to QBO for AP                                            │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Estimating Integration Best Practices

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    ESTIMATING INTEGRATION TIPS                               │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  1. MAP COST CODES CORRECTLY                                                 │
│     • Estimating cost codes → QBO products/services → accounts              │
│     • Use consistent structure                                               │
│     • Document mapping                                                       │
│                                                                              │
│  2. SYNC ESTIMATES, NOT JUST INVOICES                                        │
│     • Estimate in QBO = budget reference                                    │
│     • Compare actual vs estimate                                            │
│                                                                              │
│  3. HANDLE CHANGE ORDERS                                                     │
│     • Update estimate in estimating software                                │
│     • Sync revised contract value to QBO                                    │
│                                                                              │
│  4. VERIFY TOTALS                                                            │
│     • Monthly reconcile: Estimating total = QBO total                       │
│     • Check for sync errors                                                  │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Payment Processing Integrations

### QuickBooks Payments

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    QUICKBOOKS PAYMENTS                                       │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Native payment processing within QBO                                        │
│                                                                              │
│  LIST RATES (December 2026; your own rate may differ):                      │
│  ─────────────────────────────────────────────────────────────────────────  │
│  • ACH/Bank Transfer: 1%, with NO cap for accounts opened on or after       │
│    September 6, 2023 (some older accounts keep a $10-$20 cap)               │
│  • Credit card, online/invoiced: 2.99%                                      │
│  • Credit card, keyed in: 3.5%                                              │
│  • Payment link and Pay Now button on invoices                              │
│                                                                              │
│  AUTOMATIC RECORDING:                                                        │
│  ────────────────────                                                        │
│  When customer pays via link:                                               │
│  • Payment recorded automatically                                            │
│  • Deposit created                                                           │
│  • Invoice marked paid                                                       │
│  • No manual entry needed                                                    │
│                                                                              │
│  CONSTRUCTION CONSIDERATION:                                                 │
│  ────────────────────────────                                                │
│  Fee on a $50,000 draw:                                                     │
│    ACH at 1%:             $500  (or your cap, if you have one)              │
│    Card at 2.99%:       $1,495                                              │
│    Paper check or a wire                                                    │
│    outside the system:  no percentage fee (bank wire fees may apply)        │
│                                                                             │
│  RECOMMENDATION: Take large draws by check, wire or bank-to-bank ACH.       │
│  Keep cards for small change orders and service calls.                      │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

Sources: [payment rates](https://quickbooks.intuit.com/community/payments-3/what-fees-does-quickbooks-payments-charge-for-online-credit-card-and-ach-payments-in-quickbooks-online-18487) and [ACH cap change](https://quickbooks.intuit.com/learn-support/en-us/payments/ach-fees-used-to-be-10-how-do-we-go-back-to-that/00/1582243) (Intuit community answers). Check your own rate under Settings → Account and settings → Payments.

### Bill.com Integration

The brand is now BILL.

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    BILL + QBO                                                │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  AP automation and approval workflow                                         │
│                                                                              │
│  FEATURES:                                                                   │
│  ─────────                                                                   │
│  • Receive bills electronically                                              │
│  • OCR scanning of paper bills                                               │
│  • Approval workflows                                                        │
│  • Payment scheduling                                                        │
│  • ACH and check payments                                                    │
│  • International payments                                                    │
│                                                                              │
│  SYNC WITH QBO:                                                              │
│  ──────────────                                                              │
│  • Bills sync to QBO                                                         │
│  • Payments sync to QBO                                                      │
│  • Vendor records sync                                                       │
│  • Chart of accounts sync                                                    │
│                                                                              │
│  IDEAL FOR:                                                                  │
│  ───────────                                                                 │
│  • Multi-person approval requirements                                       │
│  • High volume of bills                                                      │
│  • Remote teams                                                              │
│  • Audit trail needs                                                         │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Document Management

### Receipt/Document Capture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    DOCUMENT CAPTURE OPTIONS                                  │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  QBO RECEIPT CAPTURE (Built-in)                                              │
│  ──────────────────────────────                                              │
│  • Mobile app photo capture                                                  │
│  • Email receipts to QBO                                                     │
│  • Basic OCR                                                                 │
│  • Attach to transactions                                                    │
│  • Included with QBO subscription                                           │
│                                                                              │
│  HUBDOC (owned by Xero, NOT Intuit)                                         │
│  ─────────────────────────────────────────────────────────────────────────  │
│  • Document capture and OCR data extraction                                 │
│  • Syncs to Xero and QuickBooks Online                                      │
│  • Separate subscription; NOT included with QBO                             │
│    (reported at about $12/month)                                            │
│                                                                              │
│  DEXT (formerly Receipt Bank)                                               │
│  ─────────────────────────────                                               │
│  • Professional-grade capture                                                │
│  • Multi-currency                                                            │
│  • Approval workflows                                                        │
│  • Accountant tools                                                          │
│  • Additional subscription                                                   │
│                                                                              │
│  CONSTRUCTION USE:                                                           │
│  ─────────────────                                                           │
│  • Capture field receipts (material purchases)                              │
│  • Subcontractor invoices                                                    │
│  • Equipment receipts                                                        │
│  • Expense reports                                                           │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

Hubdoc source: [Capterra listing](https://www.capterra.com/p/165724/Hubdoc/).

### Document Storage

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    DOCUMENT STORAGE OPTIONS                                  │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  QBO ATTACHMENTS (Built-in)                                                  │
│  ──────────────────────────                                                  │
│  • Attach to any transaction                                                │
│  • Limited organization                                                      │
│  • Per-file size limit (20 MB per Intuit community answers)                 │
│                                                                              │
│  SMARTVAULT                                                                  │
│  ──────────                                                                  │
│  • Document management integration                                           │
│  • Client portal                                                             │
│  • Organized folders                                                         │
│  • Version control                                                           │
│                                                                              │
│  GOOGLE DRIVE / DROPBOX                                                      │
│  ─────────────────────────                                                   │
│  • Manual organization                                                       │
│  • Link files in QBO notes                                                   │
│  • No direct integration                                                     │
│                                                                              │
│  RECOMMENDED STRUCTURE:                                                      │
│  ──────────────────────                                                      │
│  /Jobs                                                                       │
│    /2026-001 Smith Residence                                                │
│      /Contract                                                               │
│      /Pay Applications                                                       │
│      /Lien Waivers                                                           │
│      /Insurance                                                              │
│      /Photos                                                                 │
│    /2026-002 Johnson Remodel                                                │
│      /...                                                                    │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Data Import/Export Best Practices

### Importing Data to QBO

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    DATA IMPORT BEST PRACTICES                                │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  WHAT CAN BE IMPORTED:                                                       │
│  ─────────────────────                                                       │
│  • Chart of Accounts                                                         │
│  • Customers                                                                 │
│  • Vendors                                                                   │
│  • Products/Services                                                         │
│  • Bank transactions                                                         │
│  • Invoices                                                                  │
│  • Bills                                                                     │
│                                                                              │
│  Navigation: ⚙️ → Import data → [Select type]                               │
│                                                                              │
│  IMPORT TIPS:                                                                │
│  ─────────────                                                               │
│  1. PREPARE DATA CAREFULLY                                                   │
│     • Clean up source data first                                            │
│     • Remove duplicates                                                      │
│     • Standardize naming                                                     │
│     • Verify formats (dates, numbers)                                       │
│                                                                              │
│  2. USE QBO TEMPLATES                                                        │
│     • Download sample file first                                            │
│     • Match column headers exactly                                          │
│     • Use proper field formats                                              │
│                                                                              │
│  3. IMPORT IN SMALL BATCHES                                                  │
│     • Start with 10-20 records                                              │
│     • Verify import success                                                  │
│     • Then import larger batches                                            │
│                                                                              │
│  4. VERIFY AFTER IMPORT                                                      │
│     • Run reports to confirm data                                           │
│     • Check totals match source                                             │
│     • Spot-check individual records                                         │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Exporting Data from QBO

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    DATA EXPORT OPTIONS                                       │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  REPORT EXPORT:                                                              │
│  ──────────────                                                              │
│  From any report: Export → Excel or PDF                                     │
│                                                                              │
│  LIST EXPORT:                                                                │
│  ─────────────                                                               │
│  From list pages: Export (if available)                                     │
│                                                                              │
│  FULL EXPORT:                                                               │
│  ─────────────────────────────────────────────────────────────────────────  │
│  • ⚙️ → Export data: choose reports and lists, set the date range,          │
│    then Export to Excel                                                     │
│  • Attachments and the audit log may not be included; save them             │
│    separately                                                               │
│                                                                              │
│  THIRD-PARTY EXPORT TOOLS:                                                   │
│  ──────────────────────────                                                  │
│  • SaasAnt (Transaction export)                                             │
│  • Transaction Pro (Bulk export)                                            │
│  • Zed Axis (Advanced export)                                               │
│                                                                              │
│  EXPORT USES:                                                                │
│  ─────────────                                                               │
│  • Keep your own copy (this is not a restorable backup)                     │
│  • Analysis in Excel                                                         │
│  • Share with CPA/Bonding                                                   │
│  • WIP schedule preparation                                                  │
│  • Custom reporting                                                          │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Common Data Pitfalls

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    INTEGRATION PITFALLS TO AVOID                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ❌ DUPLICATE RECORDS                                                        │
│     Cause: Syncing same record multiple times                               │
│     Prevention: Check for existing before import                            │
│     Fix: Merge duplicates in QBO                                            │
│                                                                              │
│  ❌ MISMATCHED ACCOUNTS                                                      │
│     Cause: Poor account mapping                                              │
│     Prevention: Document mapping, test first                                │
│     Fix: Reclassify transactions                                            │
│                                                                              │
│  ❌ MISSING CLASS/JOB                                                        │
│     Cause: Integration doesn't pass job info                                │
│     Prevention: Verify job fields sync                                      │
│     Fix: Assign the project/class manually                                  │
│                                                                              │
│  ❌ SYNC TIMING ISSUES                                                       │
│     Cause: Data changed in both systems                                     │
│     Prevention: Designate "source of truth"                                 │
│     Fix: Reconcile and re-sync                                              │
│                                                                              │
│  ❌ DATE FORMAT ERRORS                                                       │
│     Cause: Different date formats between systems                           │
│     Prevention: Standardize to MM/DD/YYYY                                   │
│     Fix: Correct in source data                                             │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Troubleshooting Integration Issues

### Common Problems and Solutions

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    TROUBLESHOOTING GUIDE                                     │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  PROBLEM: Integration won't connect                                          │
│  ───────────────────────────────────                                         │
│  Steps:                                                                      │
│  1. Verify QBO login credentials                                            │
│  2. Check if connected in Apps → My Apps                                    │
│  3. Disconnect and reconnect                                                │
│  4. Clear browser cache                                                      │
│  5. Try different browser                                                    │
│  6. Contact app support                                                      │
│                                                                              │
│  PROBLEM: Data not syncing                                                   │
│  ─────────────────────────────                                               │
│  Steps:                                                                      │
│  1. Check sync status in app                                                │
│  2. Review error logs                                                        │
│  3. Verify field mapping                                                    │
│  4. Check for required fields                                               │
│  5. Force manual sync                                                        │
│  6. Check both system's data                                                │
│                                                                              │
│  PROBLEM: Duplicate entries                                                  │
│  ──────────────────────────                                                  │
│  Steps:                                                                      │
│  1. Stop sync immediately                                                    │
│  2. Identify duplicate records                                              │
│  3. Check whether either copy is paid, deposited, reconciled or in a        │
│     closed period. Remove the unlinked copy, and involve your CPA if        │
│     the period is closed                                                    │
│  4. Check app sync settings                                                 │
│  5. Re-enable with correct settings                                         │
│                                                                              │
│  PROBLEM: Incorrect amounts                                                  │
│  ──────────────────────────                                                  │
│  Steps:                                                                      │
│  1. Compare source to QBO                                                   │
│  2. Check for rounding differences                                          │
│  3. Verify tax handling                                                     │
│  4. Check currency settings                                                 │
│  5. Correct in source, re-sync                                              │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Integration Health Check

```
MONTHLY INTEGRATION REVIEW:

□ Check each integration's sync status
□ Review error logs for past month
□ Reconcile totals between systems
□ Verify new items synced correctly
□ Test sample transactions end-to-end
□ Update mappings if COA changed
□ Check for software updates
```

---

## Quick Reference

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    INTEGRATION QUICK REFERENCE                               │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  TO FIND APPS:                                                               │
│  Apps → Find Apps (or apps.intuit.com)                                      │
│                                                                              │
│  TO VIEW CONNECTED APPS:                                                     │
│  Apps → My Apps                                                              │
│                                                                              │
│  TO DISCONNECT AN APP:                                                       │
│  Apps → My Apps → [App] → Settings → Disconnect                             │
│                                                                              │
│  TOP CONSTRUCTION INTEGRATIONS:                                              │
│  • Time Tracking: QuickBooks Time                                           │
│  • Project Mgmt: Procore, Buildertrend, JobTread, Knowify                   │
│  • Payments: QuickBooks Payments                                            │
│  • Documents: QBO receipt capture (built in), Dext, Hubdoc                  │
│                                                                              │
│  BEFORE CONNECTING:                                                          │
│  • Document your requirements                                               │
│  • Map accounts and fields                                                  │
│  • Test with sample data                                                    │
│  • Train users on workflow                                                  │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Next Steps

With integrations configured:
- [Time Tracking Guide](../workflows/03-time-tracking-payroll.md) - Detailed time setup
- [Recording Transactions](../basics/03-recording-transactions.md) - Transaction workflows
- [Reporting Guide](../reporting/01-essential-reports.md) - Using integrated data

---

*[Back to Main Guide](../../README.md)*
