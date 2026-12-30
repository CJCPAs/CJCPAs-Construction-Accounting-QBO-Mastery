# Introduction to Construction Bookkeeping in QuickBooks Online

## Welcome to the Construction Accounting Guide

This guide is designed to help you develop confidence in construction bookkeeping by understanding not just *how* to do things in QuickBooks Online, but *why* each process matters for your construction business's financial health.

> ⚠️ **Disclaimer**: This guide is for informational and educational purposes only and does not constitute professional accounting, tax, or legal advice. Please consult with a qualified CPA or professional advisor before implementing any accounting practices. See full disclaimer in the [README](../README.md#%EF%B8%8F-important-disclaimer).

---

## Table of Contents

1. [Introduction (You Are Here)](#introduction-to-construction-bookkeeping-in-quickbooks-online)
2. [Getting Started with QBO for Construction](./02-getting-started.md)

### QBO Basics
- [Connecting Bank Accounts](./basics/01-connecting-bank-accounts.md)
- [Connecting Credit Cards](./basics/02-connecting-credit-cards.md)
- [Recording Transactions](./basics/03-recording-transactions.md)
- [Vendor Setup & AP Management](./basics/04-vendor-setup-ap.md)
- [Invoice Tie-Out & Reconciliation](./basics/05-invoice-tieout.md)

### Core Tutorials
3. [Job Costing Setup](./tutorials/03-job-costing-setup.md)
4. [WIP Schedules & Percentage-of-Completion](./tutorials/04-wip-schedules.md)
5. [Progress Billing & Applications for Payment](./tutorials/05-progress-billing.md)
6. [Retention Tracking](./tutorials/06-retention-tracking.md)
7. [Equipment Allocation](./tutorials/07-equipment-allocation.md)
8. [Change Order Management](./tutorials/08-change-orders.md)
- More tutorials: [Contract Types](./tutorials/09-contract-types.md), [Cash Flow Forecasting](./tutorials/10-cash-flow-forecasting.md), [Budget vs. Actual](./tutorials/11-budget-vs-actual.md)

### Templates & Reference
9. [Chart of Accounts Templates](./templates/09-chart-of-accounts.md)
10. [Common Mistakes to Avoid](./reference/10-common-mistakes.md)
11. [Month-End Close Checklist](./checklists/11-month-end-close.md)
12. [GAAP Principles Reference](./reference/12-gaap-principles.md)

For the complete chapter list, see the [README](../README.md).

---

## Why Construction Accounting is Different

Construction accounting isn't like regular business bookkeeping. Here's why:

### 🏗️ Long-Term Contracts
Unlike a retail store that sells products the same day, construction projects span months or years. This creates unique challenges:
- **Revenue Recognition**: When do you "earn" the money?
- **Cost Matching**: How do you match costs to the revenue they generate?
- **Cash Flow vs. Profit**: Cash received ≠ Revenue earned

### 📊 The Matching Principle
**The Idea**: Report a job's costs and the revenue those costs earn in the same accounting period, regardless of when you bill or get paid.

**Under current GAAP**: For contracts recognized over time, ASC 606 has you measure progress and book revenue to match it. Job costs are generally expensed as the work is performed, not parked on the balance sheet until you bill.

**In Plain English**: If you install $50,000 of materials on a job in January but bill the customer in March, the cost *and* the revenue it earned both belong in January. If the materials are still sitting in your own warehouse, they are inventory, not job cost yet.

### 🔄 Multiple Revenue Recognition Methods

| Method | Where It Applies | Key Principle |
|--------|-------------|---------------|
| **Over time (percentage of completion, "POC")** | GAAP (ASC 606) for most construction contracts; also the default federal tax method for long-term contracts | Revenue recognized as work progresses |
| **Cost-to-Cost** | The most common way to measure POC | % Complete = Costs Incurred ÷ Total Estimated Costs |
| **Point in time** | GAAP, only when a contract meets none of the ASC 606 over-time criteria (a spec home sold at closing, for example) | Revenue recognized when control transfers |
| **Completed Contract** | **Tax returns only**, for contractors and contracts that qualify | Income recognized when the contract is complete |

> **Completed contract is not a GAAP option under ASC 606**, even for short or small jobs. It survives as a federal *tax* method: broadly, for contractors whose average gross receipts for the three prior years are $32 million or less (2026 tax years; $33 million for 2027) on contracts expected to finish within two years, and for home construction contracts. Rules for residential contracts widened for contracts entered into in tax years beginning after July 4, 2025. See [IRC §460](https://www.law.cornell.edu/uscode/text/26/460), [Rev. Proc. 2025-32](https://www.irs.gov/pub/irs-drop/rp-25-32.pdf) (2026) and [Rev. Proc. 2026-35](https://www.irs.gov/pub/irs-drop/rp-26-35.pdf) (2027), and ask your CPA which methods you may use. Many contractors keep GAAP books on one method and file taxes on another.

---

## What Makes This Guide Different

### Every HOW Links to a WHY

Throughout this guide, you'll see this pattern:

> **HOW**: Set up a Project for each job, and Classes for divisions or types of work
> 
> **WHY**: Projects in QBO give you job-level profit/loss reporting, which is essential for calculating percentage of completion and identifying unprofitable projects before they drain your cash flow.

### Real-World Examples

We use realistic construction scenarios:
- Residential home builder completing 20 homes/year
- Commercial contractor with $2M+ projects
- Specialty subcontractor (electrical, plumbing, HVAC)

### Contractor-Friendly Language

No accounting jargon without explanation. When we use terms like "over/under billing," we'll explain:
- What it means in plain English
- Why it matters to your bonding company
- How it affects your cash flow

---

## Prerequisites

Before starting this guide, you should have:

- [ ] QuickBooks Online Plus or Advanced subscription (Simple Start and Essentials lack required features)
- [ ] Basic understanding of construction project workflows
- [ ] Access to your company's historical project data (helpful but not required)
- [ ] 2-3 hours for initial setup (tutorials are broken into 15-30 minute sections)

---

## How to Use This Guide

### 🎯 For Complete Beginners
Start at [Getting Started](./02-getting-started.md) and work through each section in order.

### 🔧 For Specific Problems
Use the table of contents to jump to your specific need:
- Struggling with job profitability? → [Job Costing Setup](./tutorials/03-job-costing-setup.md)
- Bank wants WIP schedule? → [WIP Schedules](./tutorials/04-wip-schedules.md)
- Retention tracking chaos? → [Retention Tracking](./tutorials/06-retention-tracking.md)

### 📋 For Month-End Cleanup
Go directly to [Month-End Close Checklist](./checklists/11-month-end-close.md)

---

## Key Terminology

Before diving in, let's establish common language:

| Term | Definition | Why It Matters |
|------|------------|----------------|
| **Job Costing** | Tracking all costs associated with a specific project | Determines if jobs are profitable |
| **WIP (Work in Progress)** | Contracts under way. The WIP schedule compares revenue earned to amounts billed, job by job | Critical for accurate financial statements |
| **Retention/Retainage** | Percentage of payment withheld until agreed conditions are met, often project completion. Many states cap it | Affects cash flow and AR management |
| **Progress Billing** | Billing in stages as work is completed | Drives cash flow. Billing is **not** revenue recognition; the WIP schedule reconciles the two |
| **Change Order** | Modification to original contract scope/price | Must be tracked separately for profitability analysis |
| **Over-Billing** | Billing more than revenue earned (contract liability) | Helps cash now, but the work is still owed |
| **Under-Billing** | Billing less than revenue earned (contract asset) | Can mean slow billing, unapproved changes, or an estimate that hides a cost overrun |

---

## The Big Picture: What We're Building

By the end of this guide, QBO plus a few spreadsheets will support the system below. Simple Start, Essentials and Plus have no native WIP report or retainage tracking, so those pieces are built manually; QBO Advanced added construction reports, including WIP over/under billing, in [August-September 2026](https://www.firmofthefuture.com/product-update/quickbooks-online-advanced-august-2026-updates/).

```
┌─────────────────────────────────────────────────────────────────┐
│                    CONSTRUCTION ACCOUNTING SYSTEM                │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌──────────────┐     ┌──────────────┐     ┌──────────────────┐ │
│  │  Job Costing │────▶│  WIP Report  │────▶│  Progress Billing│ │
│  │   (Actual    │     │  (% Complete │     │  (AIA Forms,     │ │
│  │    Costs)    │     │   Analysis)  │     │   Invoicing)     │ │
│  └──────────────┘     └──────────────┘     └──────────────────┘ │
│         │                    │                      │           │
│         ▼                    ▼                      ▼           │
│  ┌──────────────┐     ┌──────────────┐     ┌──────────────────┐ │
│  │  Equipment   │     │   Retention  │     │  Change Orders   │ │
│  │  Allocation  │     │   Tracking   │     │  (Approved &     │ │
│  │   (by Job)   │     │  (AR & AP)   │     │   Pending)       │ │
│  └──────────────┘     └──────────────┘     └──────────────────┘ │
│                              │                                   │
│                              ▼                                   │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │              FINANCIAL STATEMENTS                         │  │
│  │  • Job Profitability Reports                              │  │
│  │  • Over/Under Billing Analysis                            │  │
│  │  • Cash Flow Projections                                  │  │
│  │  • Bonding Company Reports                                │  │
│  └───────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Ready to Start?

Let's begin with [Getting Started with QBO for Construction](./02-getting-started.md) to ensure your QuickBooks Online is properly configured for construction accounting.

---

> **💡 Pro Tip**: Bookmark this page. As you work through the guide, use this as your central navigation hub to jump between topics.

---

*Next: [Getting Started with QBO for Construction →](./02-getting-started.md)*
