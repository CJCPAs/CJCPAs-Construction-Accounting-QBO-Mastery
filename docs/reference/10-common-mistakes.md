# Common Mistakes in Construction Bookkeeping

*Educational only, provided "as is." Not professional advice. See the [full disclaimer](../../README.md#%EF%B8%8F-important-disclaimer).*

## Overview

Certain mistakes come up again and again in construction company books. This chapter catalogs common errors, explains why they're problematic, and provides actionable fixes. Dollar amounts in the examples are illustrations.

---

## Category 1: Setup Mistakes

### Mistake #1: Using QBO Simple Start or Essentials

**The Problem:**
These subscription levels lack essential features:
- No Project tracking
- No Class tracking
- No budgeting
- No inventory

**Why It's Critical:**
Without these features, QBO cannot give you job costing. You're flying blind on project profitability.

**The Fix:**
Upgrade to QBO Plus (minimum) or QBO Advanced. Advanced adds phase budgets, change orders, AIA-style progress billing and a WIP over/under-billing report, included since August/September 2026 ([Intuit update](https://www.firmofthefuture.com/product-update/quickbooks-online-advanced-august-2026-updates/)). Plus allows only 40 classes and locations combined, so use Projects for jobs and classes for divisions or types of work.

**Cost-Benefit:**
```
List price per month (December 2026):
  Simple Start $38 | Essentials $85 | Plus $140 | Advanced $340
Upgrade to Plus costs $55 more than Essentials, $102 more than Simple Start
Compare that with one job that loses money without anyone noticing
```

Check current prices at [quickbooks.intuit.com/pricing](https://quickbooks.intuit.com/pricing/).

---

### Mistake #2: Using Cash Basis Accounting for Job Costing

**The Problem:**
Cash basis recognizes transactions when cash moves, not when work is performed.

**Why It's Critical:**
```
Cash Basis Reality:
January: Buy $50K materials (cash expense)
February: Do work, no billing yet
March: Bill customer $150K (cash income)

Cash Basis Income Statement:
January: Revenue $0, Expense $50K = Loss ($50K)
February: Revenue $0, Expense $0 = Break even
March: Revenue $150K, Expense $0 = Profit $150K

Actual Job Profitability: $100K (need accrual to see this)
```

**The Fix:**
1. Set QBO to Accrual basis for internal reporting
2. Work with CPA on tax method choice. Many small contractors may still file on the cash method (the average gross receipts limit is $32 million for tax years beginning in 2026, per [Rev. Proc. 2025-32](https://www.irs.gov/pub/irs-drop/rp-25-32.pdf))
3. Always run job cost reports on accrual basis

---

### Mistake #3: No Naming Convention for Projects/Jobs

**The Problem:**
Jobs named inconsistently:
- "Smith project"
- "123 Main Street"
- "smith"
- "SMITH KITCHEN"

**Why It's Critical:**
- Hard to find jobs in searches
- Sorting doesn't work
- Duplicates get created
- Reports are messy

**The Fix:**
Establish and document a naming convention:
```
Recommended: YYYY-###-ClientName-Description
Example: 2026-015-Johnson-KitchenRemodel
```

Train all users. Update existing jobs if practical.

---

### Mistake #4: Not Using Projects (Relying Only on Customers)

**The Problem:**
Using Customer names as jobs instead of QBO's Project feature.

**Why It's Critical:**
Projects provide:
- Single dashboard for all job activity
- Time tracking association
- Profitability reports
- Estimates and progress invoices grouped by project

Without Projects, you lose these features.

**The Fix:**
Enable Projects (Settings → Account and settings → Advanced → Projects). Create a project under the customer for each job. Once Projects is on, it cannot be turned off.

---

## Category 2: Transaction Entry Mistakes

### Mistake #5: Not Assigning Transactions to Projects

**The Problem:**
Expenses entered without Customer/Project assignment.

**Why It's Critical:**
```
Bill Entered Without Project Assignment:
Vendor: ABC Lumber
Amount: $5,000
Customer: [blank]

Result:
- $5,000 shows in total COGS
- Job A job cost report: $0 lumber
- Job profitability overstated by $5,000
```

**The Fix:**
1. Require the Customer/Project field by policy and train staff (QBO does not force it)
2. Run weekly "Transaction List by Customer" and review the transactions with no customer
3. Correct any unassigned transactions
4. Review before month-end close

---

### Mistake #6: Using Wrong Expense Accounts

**The Problem:**
Transactions coded to incorrect accounts:
- Labor expense coded to Materials
- Subcontractor expense coded to Supplies
- Job costs coded to Overhead

**Why It's Critical:**
- Job cost reports by category are wrong
- Cost analysis is meaningless
- Estimating has bad data

**The Fix:**
1. Review Chart of Accounts with all data entry staff
2. Create clear Products/Services with correct default accounts
3. Monthly review of account balances for anomalies
4. Training for anyone entering transactions

---

### Mistake #7: Not Tracking Retention Separately

**The Problem:**
Retention buried in regular AR/AP or not tracked at all.

**Why It's Critical:**
```
Invoice: $100,000
Retention: $10,000
Customer pays: $90,000

Wrong Way (no retention tracking):
AR shows: $10,000 outstanding (but it's retention, not delinquent!)
AR aging looks bad, collection efforts wasted

Right Way:
Trade AR: $0 (fully collected)
Retention AR: $10,000 (separate account, expected at job completion)
```

**The Fix:**
1. Create separate Retention Receivable and Retention Payable accounts
2. Use negative line item on invoices for retention withheld
3. Track by project for release at completion
4. For GAAP statements, retention that still depends on further work or acceptance is part of the net contract asset or liability, not a receivable (see [GAAP Principles](./12-gaap-principles.md#retainage-under-gaap))

---

### Mistake #8: Billing Unapproved Change Orders

**The Problem:**
Including pending change orders on progress billings.

**Why It's Critical:**
- Customer may reject the CO
- You've recorded revenue you may not collect
- Creates disputes
- Overstates AR

**The Fix:**
1. Only bill APPROVED change orders (signed documentation required)
2. Track pending CO costs separately
3. Train PMs on approval-before-work policy

---

### Mistake #9: Ignoring Equipment Costs in Job Costing

**The Problem:**
Not allocating owned equipment costs to jobs.

**Why It's Critical:**
```
Job A uses your excavator for 3 weeks
Job A costs show: $0 equipment

Reality:
Equipment depreciation: $3,000
Insurance: $500
Maintenance: $200
Total real cost: $3,700

Job A is actually $3,700 less profitable than it appears
```

**The Fix:**
1. Calculate internal equipment rates
2. Track equipment usage by job
3. Allocate monthly via journal entry or internal bills
4. Include in estimating for future jobs

---

### Mistake #10: Entering Bills as Expenses

**The Problem:**
Using "Expense" form instead of "Bill" for vendor invoices.

**Why It's Critical:**
- Can't track AP aging
- No due dates for payment management
- Duplicates when bill arrives
- Vendor payment history fragmented

**The Fix:**
Use "Expense" only for immediate payments (debit/credit card, petty cash).
Use "Bill" for anything that will be paid later.

---

## Category 3: Reporting Mistakes

### Mistake #11: Not Running WIP Analysis

**The Problem:**
Never calculating Work in Progress or over/under billing.

**Why It's Critical:**
- Don't know true earned revenue
- Financial statements may be materially wrong
- Bonding company requires WIP
- Can't identify billing problems

**The Fix:**
1. Build WIP schedule (see Chapter 4)
2. Run monthly, minimum quarterly
3. Train PM's on cost-to-complete updates
4. Make adjusting entries for CIE/BIE

---

### Mistake #12: No Job Profitability Review

**The Problem:**
Never running or reviewing job-level profit reports.

**Why It's Critical:**
```
Without Review:
Job A losing $20K? → Don't know
Job B at 5% margin? → Don't know
Job C has scope creep? → Don't know

You find out when:
- Bank account is empty
- Bonding company reviews your financials
- Tax time reveals losses
```

**The Fix:**
1. Run Project Profitability report weekly
2. Review any job below target margin
3. PM's explain variances
4. Action items for troubled jobs

---

### Mistake #13: Using Wrong Report Date Range

**The Problem:**
Using contract-to-date numbers where current-period numbers belong, or the reverse.

**Why It's Critical:**
```
WIP schedule needs CONTRACT-TO-DATE (job inception to today):
Job A started 3 years ago. Billed to date $500K, this year $50K.
Run it for "This Year" only and % complete, earned revenue and
over/under billing are all wrong.

Income statement needs the CURRENT PERIOD:
Current-year revenue = earned to date - earned through prior year-end
```

**The Fix:**
1. Match report period to analysis need
2. For WIP: use All Dates (project start to the as-of date), accrual basis
3. For monthly analysis: use specific month
4. Document report parameters

---

### Mistake #14: Not Reconciling WIP to GL

**The Problem:**
WIP schedule numbers don't match QBO data.

**Why It's Critical:**
- Two sets of books (which is right?)
- Audit nightmare
- Bank/bonding company questions
- Can't trust either report

**The Fix:**
1. Build WIP from QBO data
2. Reconcile WIP totals to GL balances
3. Document any differences
4. Investigate and fix discrepancies

---

## Category 4: Process Mistakes

### Mistake #15: No Month-End Close Process

**The Problem:**
Month-end happens whenever, if ever.

**Why It's Critical:**
- Data entry catches up weeks later
- Reports are never "final"
- Trends not visible
- Decision-making delayed

**The Fix:**
1. Establish close calendar (e.g., books closed by 10th)
2. Create close checklist (see Chapter 11)
3. Make specific person responsible
4. Review and sign off

---

### Mistake #16: Bookkeeper Has No Construction Experience

**The Problem:**
Generic bookkeeper unfamiliar with construction accounting.

**Why It's Critical:**
- Doesn't understand WIP
- Codes labor to wrong accounts
- Ignores retention
- Misses change orders

**The Fix:**
1. Provide construction-specific training (this guide!)
2. Consider construction accounting specialist
3. CPA oversight from construction-focused firm
4. Regular training updates

---

### Mistake #17: PM's Don't Update Cost Estimates

**The Problem:**
Project managers don't provide updated cost-to-complete estimates.

**Why It's Critical:**
```
Original Budget: $800K cost, $200K profit
PM doesn't update despite scope changes

Reality:
Estimated total cost at completion is now: $950K
Expected profit is now: $50K

WIP still shows $200K total profit because the estimate wasn't updated
→ Expected job profit is overstated by $150K, and % complete and earned
  revenue are overstated every month until it is fixed
```

**The Fix:**
1. Monthly PM meetings to update estimates
2. Make it mandatory, not optional
3. Track historical estimate accuracy
4. Hold PM's accountable for major variances

---

### Mistake #18: Ignoring Bonding Requirements

**The Problem:**
Not maintaining records bonding company needs.

**Why It's Critical:**
- Delayed bond approvals
- Lower bonding capacity
- Higher premiums
- Lost bid opportunities

**The Fix:**
1. Know what your surety requires
2. Maintain WIP schedule
3. Keep job documentation organized
4. Provide financials timely

---

## Category 5: Cash Management Mistakes

### Mistake #19: Not Billing Promptly

**The Problem:**
Progress billing submitted late or inconsistently.

**Why It's Critical:**
```
Contract allows billing on 25th of month
You bill on 10th of next month = 15 days late
Net 30 payment terms
Net 30 runs from the invoice date either way, so cash arrives 15 days later

On $100K billing:
Interest cost @ 5% for 15 days: $205 ($100,000 × 5% × 15 ÷ 365)
Repeated every month for a year: about $2,466
Working capital tied up unnecessarily
```

**The Fix:**
1. Calendar all billing dates
2. Prepare billing package in advance
3. Submit on or before deadline
4. Track days from work to billing

---

### Mistake #20: Paying Subs Before Getting Paid

**The Problem:**
Paying subcontractors before receiving corresponding payment from customer.

**Why It's Critical:**
- You're financing the job
- Cash flow stress
- Risk if customer doesn't pay
- Less control if sub paperwork (lien waivers, insurance) is not in hand

**The Fix:**
1. Align sub payment terms with expected customer receipt, and bill the owner on time
2. Have a construction attorney review "pay when paid" or "pay if paid" clauses. Some states will not enforce "pay if paid", and a clause does not override a prompt payment law
3. Know your payment deadlines. Federal-aid work requires paying subs, and releasing their retainage, within 30 days ([49 CFR 26.29](https://www.ecfr.gov/current/title-49/subtitle-A/part-26/subpart-B/section-26.29)); states set their own, often shorter. Texas public work: 10 days after you are paid
4. Tie retention release to what the contract and law require. Do not assume you may hold a sub's retention until you receive yours
5. Monitor cash conversion cycle

---

### Mistake #21: Not Tracking Accounts Receivable Aging

**The Problem:**
No one follows up on unpaid invoices.

**Why It's Critical:**
```
AR Aging Ignored:
Invoice from 90 days ago: $50,000
No one noticed → No follow up → Now 180 days
The older the invoice gets, the harder it is to collect,
and lien or bond claim deadlines may pass
```

**The Fix:**
1. Run AR aging weekly
2. Assign collection responsibility
3. Call at 30 days overdue
4. Escalate at 60 days
5. Consider collection action at 90 days, but check lien and bond claim deadlines from the day work starts; some expire sooner than 90 days

---

### Mistake #22: Mixing Owner Personal and Business

**The Problem:**
Owner uses business accounts for personal expenses (or vice versa).

**Why It's Critical:**
- Distorts job costs if charged to jobs
- Tax problems
- Bonding company concerns
- Potential legal issues (piercing corporate veil)

**The Fix:**
1. Strict separation of accounts
2. Pay all personal expenses from a personal account. If one slips through, code it to owner draw/distribution or a due-from-owner account, not a job. Ask your CPA which applies; S corporation owners who work in the business also need reasonable wages
3. Monthly owner draw review
4. Educate owner on risks

---

## Mistake Severity Matrix

| Mistake | Financial Impact | Frequency | Fix Difficulty |
|---------|------------------|-----------|----------------|
| No project tracking | HIGH | Very Common | Medium |
| Cash basis job costing | HIGH | Common | Easy |
| Unassigned expenses | HIGH | Very Common | Easy |
| No WIP analysis | HIGH | Common | Medium |
| No retention tracking | MEDIUM | Common | Medium |
| Equipment not allocated | MEDIUM | Very Common | Medium |
| Billing unapproved COs | HIGH | Common | Easy |
| Late billing | MEDIUM | Very Common | Easy |
| Wrong expense accounts | MEDIUM | Common | Easy |
| No month-end close | MEDIUM | Very Common | Medium |

---

## Self-Assessment Checklist

Rate your company (0-2 points each):

**Setup**
- [ ] Using QBO Plus or Advanced
- [ ] Accrual basis for internal reports
- [ ] Consistent naming convention
- [ ] Projects feature enabled

**Transaction Entry**
- [ ] All expenses assigned to projects
- [ ] Correct accounts used
- [ ] Retention tracked separately
- [ ] Only approved COs billed

**Reporting**
- [ ] WIP analysis performed monthly
- [ ] Job profitability reviewed weekly
- [ ] Reports reconcile to GL

**Process**
- [ ] Month-end close by 10th
- [ ] PM's update estimates monthly
- [ ] Bonding requirements maintained

**Cash Management**
- [ ] Customers billed on time
- [ ] AR aging monitored weekly
- [ ] Business/personal separate

**Scoring (17 items, 34 points maximum):**
- 28-34 points: Excellent - fine-tuning only
- 19-27 points: Good - address gaps
- 10-18 points: Fair - significant improvement needed
- 0-9 points: Poor - major overhaul required

---

*[← Previous: Chart of Accounts](../templates/09-chart-of-accounts.md) | [Next: Month-End Close Checklist →](../checklists/11-month-end-close.md)*
