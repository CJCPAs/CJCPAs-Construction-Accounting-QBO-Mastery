# Company Settings for Construction Contractors

## Overview

Properly configuring QuickBooks Online settings is **critical** for construction accounting. This guide walks through every setting that matters for contractors, explaining what each does and why it matters.

> ⚠️ **Disclaimer**: This guide is for informational purposes only. Consult with a qualified CPA before implementing. See full [disclaimer](../../README.md#%EF%B8%8F-important-disclaimer).

---

## Table of Contents

1. [Accessing Account Settings](#accessing-account-settings)
2. [Company Tab Settings](#company-tab-settings)
3. [Sales Tab Settings](#sales-tab-settings)
4. [Expenses Tab Settings](#expenses-tab-settings)
5. [Payments Tab Settings](#payments-tab-settings)
6. [Advanced Tab Settings](#advanced-tab-settings)
7. [Construction-Specific Configurations](#construction-specific-configurations)
8. [Settings Checklist](#settings-checklist)

---

## Accessing Account Settings

**Navigation Path:**
```
⚙️ Gear Icon (upper right) → Account and settings
```

The tabs you see depend on your plan. The main ones for contractors are:
1. Company
2. Sales
3. Expenses
4. Payments
5. Advanced

---

## Company Tab Settings

### Company Name Section

```
┌─────────────────────────────────────────────────────────────────────────────┐
│  COMPANY NAME SETTINGS                                                       │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Company name: [Your legal business name]                                    │
│  └── Use your exact legal name as registered                                 │
│      Example: "Smith Construction, LLC"                                      │
│                                                                              │
│  Legal name: [If different from company name]                                │
│  └── Often same as company name                                              │
│      Used on official tax documents                                          │
│                                                                              │
│  EIN: [XX-XXXXXXX]                                                           │
│  └── Federal Employer Identification Number                                  │
│      Required for W-9/1099 reporting                                         │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Company Type

Pick the entity you actually are for tax. Choosing one here does not change your tax status with the IRS.

**Recommended for Contractors:**
```
Company type: [Select your legal structure]
Options:
- Sole Proprietor
- Partnership
- LLC - Single Member
- LLC - Multi Member
- S Corporation
- C Corporation
- Other/None

Tax form: [Auto-selected based on type]
```

**WHY THIS MATTERS:**
```
┌─────────────────────────────────────────────────────────────────────────────┐
│  TAX IMPLICATIONS                                                            │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Your company type affects:                                                  │
│  • How QBO categorizes owner transactions                                    │
│  • Which tax reports are available                                           │
│  • Default equity account structure                                          │
│  • 1099 vendor reporting requirements                                        │
│                                                                              │
│  Example: S-Corp vs LLC                                                      │
│  ─────────────────────────────────────────────────────────────────────────  │
│  S-Corp: Owner payments → Payroll (reasonable salary)                       │
│          Distributions → Shareholder distributions                          │
│                                                                              │
│  LLC:     Depends on how the LLC is taxed:                                  │
│           Single member (default) → Owner's draw, no W-2 to the owner       │
│           Multi-member (default) → Partner draws/guaranteed payments, no W-2│
│           Elected S or C corporation → Follow the corporation rules,        │
│           including payroll for owners who work in the business             │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Contact Info

```
Company email: [office@yourcompany.com]
└── Used for customer communications

Customer-facing email: [billing@yourcompany.com]
└── Appears on invoices and statements

Phone: [Main office number]

Website: [www.yourcompany.com]
```

### Address

```
┌─────────────────────────────────────────────────────────────────────────────┐
│  ADDRESS SETTINGS                                                            │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Company address: [Physical office address]                                  │
│  └── Appears on invoices, estimates, purchase orders                        │
│                                                                              │
│  Legal address: [Registered agent address if different]                      │
│  └── Used for official/legal correspondence                                  │
│                                                                              │
│  FOR CONTRACTORS:                                                            │
│  ─────────────────────────────────────────────────────────────────────────  │
│  • Use professional address (avoid P.O. boxes on customer-facing docs)      │
│  • Include contractor's license number in address block if required         │
│  • Consider separate billing address for payment processing                 │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Sales Tab Settings

### Customize Look and Feel

**Step-by-Step Setup:**

1. **Logo Upload**
   ```
   Upload: Your company logo
   Format: PNG or JPG
   Size: 500KB max, at least 500x500 pixels recommended
   ```

2. **Invoice Template**
   ```
   Style: Modern, Classic, or Airy
   Color: Match your brand colors
   Font: Professional, readable
   ```

3. **Custom Fields Display**
   ```
   Show custom fields on forms: ✅ Yes
   Position: Below header
   ```

### Sales Form Content

```
┌─────────────────────────────────────────────────────────────────────────────┐
│  SALES FORM CONTENT SETTINGS                                                 │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Preferred invoice terms: Net 30                                             │
│  └── CONSTRUCTION NOTE: Many contracts specify payment terms;                │
│      verify against your contract before defaulting                          │
│                                                                              │
│  Preferred delivery method: Email                                            │
│  └── Primary method for sending invoices                                     │
│                                                                              │
│  Shipping: OFF                                                               │
│  └── Typically not needed for construction                                   │
│                                                                              │
│  Custom fields on forms:                                                     │
│  └── ☑️ Project                                                              │
│  └── ☑️ Pay App Number                                                       │
│  └── ☑️ Contract Number                                                      │
│                                                                              │
│  Custom transaction numbers: ON                                              │
│  └── Allows manual invoice numbering                                        │
│      Use: PAY-2026-001-03 (Job-Year-Draw#)                                  │
│                                                                              │
│  Service date: ON                                                            │
│  └── Critical for construction - shows work period                          │
│                                                                              │
│  Discount: ON only if you give real discounts                               │
│  └── Do NOT use this field for retainage. It reduces revenue. Use a         │
│      "Retainage Withheld" item mapped to Retention Receivable               │
│                                                                              │
│  Deposit: ON                                                                 │
│  └── For recording deposits received                                        │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Products and Services

```
┌─────────────────────────────────────────────────────────────────────────────┐
│  PRODUCTS AND SERVICES SETTINGS                                              │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Show Product/Service column on sales forms: ON                              │
│  └── Required for line-item billing                                          │
│                                                                              │
│  Show SKU column: OFF                                                        │
│  └── Not typically needed for construction                                   │
│                                                                              │
│  Track quantity and price/rate: ON                                           │
│  └── Essential for progress billing                                          │
│                                                                              │
│  Track inventory quantity on hand: OFF                                       │
│  └── Most contractors don't track materials inventory                        │
│      Exception: If you stock common materials                                │
│                                                                              │
│  CONSTRUCTION PRODUCTS TO CREATE:                                            │
│  ─────────────────────────────────────────────────────────────────────────  │
│  • Progress Billing (Service) → Income:Contract Revenue                     │
│  • Change Order (Service) → Income:Contract Revenue                         │
│  • Retainage Withheld (Service) → Asset:11200 Retention Receivable          │
│  • Retainage Released (Service) → Asset:11200 Retention Receivable          │
│                                                                             │
│  ⚠️ Money a CUSTOMER holds back from you is an ASSET. Retention PAYABLE     │
│     (liability) is only for money YOU hold back from subs, entered on bills.│
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Messages

**Default Invoice Message:**
```
Thank you for your business. Payment is due within 30 days.
Please reference Invoice #{number} with your payment.

Questions? Contact [Your Name] at [Phone] or [Email].
```

**Default Estimate Message:**
```
This estimate is valid for 30 days from the date shown above.
Please contact us to schedule your project.
```

### Statements

```
Show aging table at bottom of statement: ON
└── Shows 0-30, 31-60, 61-90, 90+ day aging

Statement type: Balance Forward
└── Shows running balance (preferred for construction)
```

### Reminders

```
┌─────────────────────────────────────────────────────────────────────────────┐
│  REMINDER SETTINGS                                                           │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Automatic invoice reminders: ON (with caution)                             │
│                                                                              │
│  First reminder: 3 days before due                                           │
│  Second reminder: On due date                                                │
│  Third reminder: 7 days after due                                            │
│                                                                              │
│  ⚠️ CONSTRUCTION CAUTION:                                                   │
│  Many construction projects have specific billing cycles tied to            │
│  pay application schedules. Generic reminders may not align with            │
│  contract terms. Review your contracts before enabling auto-reminders.      │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Online Delivery

```
Email delivery options:
☑️ Email invoices as PDFs
☑️ Email estimates as PDFs
☑️ Include a summary of amounts

PDF options:
☑️ Attach invoice PDF
File naming: Invoice_{number}_{customer}
```

---

## Expenses Tab Settings

### Bills and Expenses

```
┌─────────────────────────────────────────────────────────────────────────────┐
│  EXPENSE SETTINGS                                                            │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Show Items table on expense and purchase forms: ON                          │
│  └── Allows item-based expense tracking                                      │
│                                                                              │
│  Track expenses and items by customer: ON ✅ (CRITICAL)                      │
│  └── ESSENTIAL for job costing!                                              │
│      Allows assigning costs to jobs/customers                                │
│                                                                              │
│  Make expenses and items billable: ON                                        │
│  └── Mark costs as billable to customers                                     │
│      Used for T&M and cost-plus contracts                                    │
│                                                                              │
│  Default bill payment terms: Net 30                                          │
│  └── Can override per vendor                                                 │
│                                                                              │
│  Use purchase orders: ON ✅                                                   │
│  └── Essential for construction cost control                                 │
│      Links POs to bills for verification                                     │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Purchase Orders

```
┌─────────────────────────────────────────────────────────────────────────────┐
│  PURCHASE ORDER SETTINGS                                                     │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Use purchase orders: ON                                                     │
│                                                                              │
│  Custom transaction numbers: ON                                              │
│  └── Format: 2026-001-P15 (Year-Job-PO Sequence)                             │
│                                                                              │
│  Custom fields:                                                              │
│  └── ☑️ Job/Project Name                                                    │
│  └── ☑️ Requested By                                                        │
│  └── ☑️ Ship To (Job Site Address)                                          │
│                                                                              │
│  Default message:                                                            │
│  "This Purchase Order is subject to the terms and conditions of             │
│   our subcontract/purchase agreement. Please confirm receipt."              │
│                                                                              │
│  WHY POs MATTER FOR CONSTRUCTION:                                            │
│  ─────────────────────────────────────────────────────────────────────────  │
│  • Controls spending before it happens                                       │
│  • Documents authorization for job costs                                     │
│  • Enables three-way matching (PO → Receipt → Bill)                         │
│  • Provides audit trail for cost overruns                                   │
│  • Often expected by owners, lenders and auditors                           │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Payments Tab Settings

### Payment Settings

```
┌─────────────────────────────────────────────────────────────────────────────┐
│  PAYMENT PROCESSING                                                          │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Accept payments online:                                                     │
│  ☑️ Bank transfer (ACH): ON                                                 │
│  ☑️ Credit cards: ON (consider fees)                                        │
│  ☑️ PayPal: Optional (check current availability and fees)                  │
│                                                                              │
│  CONSTRUCTION CONSIDERATIONS:                                                │
│  ─────────────────────────────────────────────────────────────────────────  │
│                                                                              │
│  Credit Card Fees (list rates, December 2026):                              │
│  • Online/invoiced card: 2.99%; keyed in: 3.5%                              │
│  • On a $50,000 draw at 2.99%: $1,495 in fees!                              │
│  • Many contractors don't accept CC for large draws                         │
│  • Surcharges are limited by state law and card rules; ask first            │
│                                                                             │
│  ACH (Bank Transfer):                                                       │
│  • 1%, with NO cap for accounts opened on or after September 6, 2023        │
│  • On a $50,000 draw: $500 (some older accounts have a $10-$20 cap)         │
│  • Check, wire or bank-to-bank ACH avoids the percentage fee                │
│  • Clearing time varies                                                     │
│                                                                              │
│  Recommended Setup:                                                          │
│  • ACH: Yes, but take large draws by check, wire or direct bank ACH         │
│  • Credit Card: Yes (for small change orders, service)                      │
│  • Set threshold: "Credit cards accepted for amounts under $5,000"          │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

Fee sources: [payment rates](https://quickbooks.intuit.com/community/payments-3/what-fees-does-quickbooks-payments-charge-for-online-credit-card-and-ach-payments-in-quickbooks-online-18487), [ACH cap change](https://quickbooks.intuit.com/learn-support/en-us/payments/ach-fees-used-to-be-10-how-do-we-go-back-to-that/00/1582243) (Intuit community answers). Your own rates are shown in your QBO account.

---

## Advanced Tab Settings

### Accounting

```
┌─────────────────────────────────────────────────────────────────────────────┐
│  ACCOUNTING SETTINGS                                                         │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  First month of fiscal year: January                                         │
│  └── Most contractors use calendar year                                      │
│      Verify with your tax preparer                                           │
│                                                                              │
│  First month of income tax year: January                                     │
│  └── Usually matches fiscal year                                             │
│                                                                              │
│  Accounting method: Accrual ✅                                               │
│  └── CRITICAL for construction! This sets the default for reports; your     │
│      tax return method is a separate choice                                 │
│                                                                              │
│  Close the books: ON                                                         │
│  └── Password protect closed periods                                         │
│      Prevents accidental changes to prior periods                            │
│                                                                              │
│  Tax form: Based on company type                                             │
│  └── C-Corp: Form 1120                                                       │
│      S-Corp: Form 1120-S                                                     │
│      Multi-member LLC/Partnership (default): Form 1065                      │
│      Sole Prop/Single-member LLC (default): Schedule C                      │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### WHY Accrual Method for Construction

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    CASH VS ACCRUAL FOR CONSTRUCTION                          │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  CASH BASIS:                                                                 │
│  • Revenue recorded when payment received                                    │
│  • Expenses recorded when payment made                                       │
│  • ❌ Does NOT show true job profitability                                   │
│  • ❌ Cannot calculate WIP or overbilling                                    │
│                                                                              │
│  ACCRUAL BASIS:                                                              │
│  • QBO records revenue when you invoice; month-end WIP entries adjust it    │
│    to what you have earned                                                  │
│  • Expenses recorded when incurred (bill received)                          │
│  • ✅ Shows job profitability once WIP is adjusted                           │
│  • ✅ Needed for WIP schedules and percentage-of-completion                  │
│  • ✅ Usually expected for bonding/bank financing                            │
│                                                                              │
│  GAAP REQUIREMENT:                                                           │
│  ─────────────────────────────────────────────────────────────────────────  │
│  GAAP financial statements use the accrual basis for contractors of any     │
│  size. If a bank, surety or contract asks for GAAP statements, you need it. │
│                                                                             │
│  TAX IS SEPARATE:                                                           │
│  For tax years beginning in 2026, the cash method and other small-business  │
│  tax methods generally need average gross receipts of $32 million or less   │
│  over the 3 prior tax years ($33 million for 2027).                         │
│                                                                              │
│  Note: You can maintain books on accrual and file taxes on cash             │
│  (with CPA guidance) for eligible contractors.                               │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

Sources: [Rev. Proc. 2025-32](https://www.irs.gov/pub/irs-drop/rp-25-32.pdf) (2026), [Rev. Proc. 2026-35](https://www.irs.gov/pub/irs-drop/rp-26-35.pdf) (2027).

### Categories (Classes and Locations)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│  CATEGORIES SETTINGS                                                         │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Track classes: ON ✅                                                        │
│  └── Used for divisions and types of work. Use Projects for jobs: QBO Plus  │
│      allows only 40 classes and locations combined                          │
│                                                                              │
│  Assign classes:                                                             │
│  └── ○ One to entire transaction                                            │
│  └── ● One to each row in transaction ✅                                    │
│      (Allows one bill to be split across types of work)                     │
│                                                                              │
│  Warn me when a transaction isn't assigned a class: ON ✅                   │
│  └── A reminder only; staff can still save without a class                  │
│                                                                              │
│  Track locations: ON (if multi-site)                                         │
│  └── Label as: Locations / Business / Divisions                             │
│      One location applies to the whole transaction                          │
│                                                                              │
│  See: [Classes and Locations Guide](./01-classes-locations-tracking.md)     │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Automation

```
┌─────────────────────────────────────────────────────────────────────────────┐
│  AUTOMATION SETTINGS                                                         │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Pre-fill forms with previously entered content: ON                          │
│  └── Auto-fills based on past entries                                        │
│                                                                              │
│  Automatically apply credits: OFF                                            │
│  └── For construction, manually control credit application                   │
│      Prevents incorrect credit application across jobs                       │
│                                                                              │
│  Automatically invoice unbilled activity: OFF                                │
│  └── Don't auto-generate invoices                                            │
│      Control billing cycle manually                                          │
│                                                                              │
│  Automatically apply bill payments: OFF if you hold or schedule sub payments│
│  └── Otherwise a payment may be matched to the wrong bill or job            │
│                                                                              │
│  Copy estimates to invoices: ON                                              │
│  └── Enables creating invoice from estimate                                  │
│      Useful for fixed-price contracts                                        │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Projects

```
┌─────────────────────────────────────────────────────────────────────────────┐
│  PROJECT SETTINGS (QBO Plus/Advanced)                                        │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Organize all job-related activity in one place: ON ✅                      │
│  └── Enables Project feature. Once on, it cannot be turned off              │
│                                                                              │
│  Sub-customers:                                                              │
│  └── ● Bill with parent                                                     │
│  └── ○ Bill separately                                                      │
│      (Choose based on your billing structure)                                │
│                                                                              │
│  CONSTRUCTION USE:                                                           │
│  ─────────────────────────────────────────────────────────────────────────  │
│  Projects provide:                                                           │
│  • Project dashboard with P&L                                               │
│  • Time tracking by project                                                  │
│  • Task management                                                           │
│  • All transactions in one view                                              │
│                                                                              │
│  RECOMMENDATION: Use Projects AND Classes                                   │
│  • Projects: One per job, for job costs, time tracking and WIP data         │
│  • Classes: Divisions or types of work, for rollup reporting                │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Time Tracking

```
┌─────────────────────────────────────────────────────────────────────────────┐
│  TIME TRACKING SETTINGS                                                      │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Add Service field to timesheets: ON                                         │
│  └── Specify service type for each time entry                               │
│                                                                              │
│  Make Single-Time Activity Billable: ON                                      │
│  └── For T&M contracts                                                       │
│                                                                              │
│  First day of work week: Monday                                              │
│  └── Matches typical construction schedules                                  │
│                                                                              │
│  CONSTRUCTION TIME TRACKING:                                                 │
│  ─────────────────────────────────────────────────────────────────────────  │
│  Time entries should capture:                                                │
│  • Employee                                                                  │
│  • Customer/Job                                                              │
│  • Service type (Labor category)                                             │
│  • Hours worked                                                              │
│  • Billable status                                                           │
│  • Description                                                               │
│                                                                              │
│  Integrates with: QuickBooks Workforce, QuickBooks Time (formerly TSheets), │
│  Clockify and others                                                        │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Currency

```
Home currency: USD (United States Dollar)
Multi-currency: OFF (unless doing international work)
```

### Other Preferences

```
┌─────────────────────────────────────────────────────────────────────────────┐
│  OTHER SETTINGS                                                              │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Date format: MM/DD/YYYY (US standard)                                       │
│                                                                              │
│  Number format: 123,456.00 (US standard)                                     │
│                                                                              │
│  Customer label: Customers (or "Clients")                                    │
│                                                                              │
│  Warn if duplicate check number: ON ✅                                       │
│  └── Prevents duplicate check numbers                                        │
│                                                                              │
│  Warn if duplicate bill number: ON ✅                                        │
│  └── Catches duplicate vendor bills                                          │
│                                                                              │
│  Sign me out if inactive for: 1 hour                                         │
│  └── Security setting                                                        │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Construction-Specific Configurations

### Sales Tax Settings

```
┌─────────────────────────────────────────────────────────────────────────────┐
│  SALES TAX FOR CONSTRUCTION                                                  │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Navigate: All apps → Sales Tax → Sales tax settings                        │
│                                                                              │
│  CONSTRUCTION TAX RULES (Vary by State):                                     │
│  ─────────────────────────────────────────────────────────────────────────  │
│                                                                              │
│  Model 1: Contractor Pays Tax on Materials, Labor Not Taxed                 │
│  • Contractor pays sales tax on materials purchased                         │
│  • Setup: Don't charge sales tax on invoices                                │
│  • Common for real property improvements in many states                     │
│                                                                             │
│  Model 2: Tax on the Contract                                               │
│  • Tax applies to gross receipts from the contract                          │
│  • Materials may be bought with a resale or similar certificate             │
│  • Setup: Charge or recover tax on invoices                                 │
│  • Examples: Hawaii and New Mexico (gross receipts/excise taxes)            │
│                                                                             │
│  Model 3: Mixed/Complex                                                     │
│  • Different rules for residential vs commercial                            │
│  • Different rules for new construction vs repair                           │
│  • Examples: Texas, California, New York, others                            │
│                                                                             │
│  TEXAS IS NOT "LABOR EXEMPT" ACROSS THE BOARD:                              │
│  • Repair and remodeling of NONRESIDENTIAL property is taxable on the full  │
│    price, labor and materials                                               │
│  • New construction labor and residential labor are not taxed; tax still    │
│    applies to materials                                                     │
│                                                                              │
│  ⚠️ CRITICAL: Consult with a tax professional for your specific state!     │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

Texas source: [Comptroller Publication 94-116](https://comptroller.texas.gov/taxes/publications/94-116.php). See also [Sales and Use Tax](../compliance/01-sales-use-tax.md).

### Default Accounts Setup

**Products/Services Default Accounts** (numbers match the guide's [Chart of Accounts](../templates/09-chart-of-accounts.md)):

```
┌─────────────────────────────────────────────────────────────────────────────┐
│  PRODUCT/SERVICE → ACCOUNT MAPPING                                           │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  REVENUE ITEMS:                                                              │
│  Product/Service Name        │  Income Account                              │
│  ────────────────────────────┼────────────────────────────────────────────  │
│  Progress Billing            │  40000 Contract Revenue                      │
│  Change Order Revenue        │  40600 Change Order Revenue                  │
│  T&M Labor                   │  42000 T&M Revenue                           │
│  Service/Repairs             │  41000 Service Revenue                       │
│                                                                              │
│  RETAINAGE ITEMS:                                                            │
│  Product/Service Name        │  Account                                     │
│  ────────────────────────────┼────────────────────────────────────────────  │
│  Retainage Withheld          │  11200 Retention Receivable (ASSET)          │
│  Retainage Released          │  11200 Retention Receivable (ASSET)          │
│  Sub Retainage (on bills)    │  20200 Retention Payable (Liability)         │
│                                                                              │
│  COST ITEMS (for bill entry):                                                │
│  Category                    │  Expense Account                             │
│  ────────────────────────────┼────────────────────────────────────────────  │
│  Materials                   │  51000 Direct Materials                      │
│  Subcontractor               │  52000 Subcontractors                        │
│  Equipment Rental            │  54200 Equipment - Rental                    │
│  Labor (if not payroll)      │  50100 Labor - Wages                         │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### User Roles Setup

```
┌─────────────────────────────────────────────────────────────────────────────┐
│  USER ROLES FOR CONSTRUCTION COMPANY                                         │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Navigate: ⚙️ → Manage Users                                                │
│                                                                              │
│  RECOMMENDED ROLES:                                                          │
│  ─────────────────────────────────────────────────────────────────────────  │
│                                                                              │
│  Owner: Primary Admin     Controller: Company Admin                         │
│  • Full access to all features                                               │
│  • Can manage users and settings                                             │
│  • Can close books                                                           │
│                                                                              │
│  Bookkeeper: Standard User - All Access                                     │
│  • Full access to transactions and reports                                  │
│  • Have someone else reconcile the bank or review it each month             │
│                                                                              │
│  AP Clerk: Custom role - Bills Only (QBO Advanced ONLY)                     │
│  • Enter and edit bills                                                      │
│  • Create purchase orders                                                    │
│  • View vendors                                                              │
│  • No check writing                                                          │
│  • No report access                                                         │
│  On lower plans, "Limited - Vendors" users CAN pay bills and write checks.  │
│  Use bank-level approval instead.                                           │
│                                                                              │
│  Project Manager: Reports only, or Custom - View + Time (Advanced)          │
│  • View job reports                                                          │
│  • Enter time                                                                │
│  • View expenses by job                                                      │
│  • No transaction entry                                                      │
│                                                                              │
│  See: [User Roles Guide](../security/01-user-roles-permissions.md)          │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Settings Checklist

Use this checklist when setting up QBO for a new construction company:

### Company Settings

- [ ] Company name and legal name correct
- [ ] EIN entered
- [ ] Company type selected
- [ ] Fiscal year start month set
- [ ] Address and contact info complete

### Sales Settings

- [ ] Logo uploaded
- [ ] Invoice template customized
- [ ] Default terms set (Net 30)
- [ ] Custom transaction numbers ON
- [ ] Service date field ON
- [ ] Discount field reviewed (not used for retainage)
- [ ] Products and services created:
  - [ ] Progress Billing
  - [ ] Change Order
  - [ ] Retainage Withheld (mapped to Retention Receivable)
  - [ ] Retainage Released (mapped to Retention Receivable)

### Expense Settings

- [ ] Track expenses by customer ON
- [ ] Make expenses billable ON
- [ ] Use purchase orders ON
- [ ] Default bill payment terms set

### Advanced Settings

- [ ] Accounting method: Accrual
- [ ] Track classes ON
- [ ] Class assignment: One per row
- [ ] Class warning ON
- [ ] Projects enabled (Plus/Advanced)
- [ ] Time tracking configured
- [ ] Close the books enabled

### Sales Tax

- [ ] Sales tax settings reviewed
- [ ] Tax rates configured per jurisdiction
- [ ] Products marked taxable/non-taxable correctly

### User Management

- [ ] User roles defined
- [ ] Users invited with appropriate access
- [ ] Accountant invited (if applicable)

---

## Next Steps

With settings configured, proceed to:
- [Chart of Accounts Setup](../templates/09-chart-of-accounts.md)
- [Job Costing Setup](../tutorials/03-job-costing-setup.md)
- [Connecting Bank Accounts](../basics/01-connecting-bank-accounts.md)

---

*[Back to Main Guide](../../README.md)*
