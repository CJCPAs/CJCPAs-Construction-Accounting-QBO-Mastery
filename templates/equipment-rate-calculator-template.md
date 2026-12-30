# Equipment Rate Calculator Template

## Instructions

Use this template to calculate internal equipment rates for job costing. This ensures equipment costs are accurately allocated to projects and helps determine whether to own vs. rent equipment.

---

## Equipment Inventory

### Equipment List

| Equip # | Description | Year | Make/Model | Purchase Date | Purchase Price | Current Hours/Miles | Condition |
|---------|-------------|------|------------|---------------|----------------|---------------------|-----------|
| E-001 | Backhoe | 2020 | CAT 420F2 | 03/15/2020 | $95,000 | 2,450 hrs | Good |
| E-002 | Skid Steer | 2021 | Bobcat S650 | 06/01/2021 | $52,000 | 1,800 hrs | Excellent |
| E-003 | Dump Truck | 2019 | Ford F-750 | 11/20/2019 | $68,000 | 85,000 mi | Good |
| E-004 | Excavator | 2022 | CAT 320 | 02/15/2022 | $185,000 | 1,200 hrs | Excellent |
| E-005 | Pickup Truck | 2023 | Ford F-250 | 01/10/2023 | $65,000 | 22,000 mi | Excellent |
| E-006 | Air Compressor | 2018 | Ingersoll Rand | 08/01/2018 | $12,000 | 3,500 hrs | Fair |
| E-007 | Generator | 2021 | Generac | 04/15/2021 | $8,500 | 800 hrs | Excellent |
| | | | | | | | |

---

## Rate Calculation Worksheet

### Equipment: E-001 Backhoe (CAT 420F2)

```
EQUIPMENT RATE CALCULATION

EQUIPMENT INFORMATION
═══════════════════════════════════════════════════════════════════════════════
Equipment #:           E-001
Description:           Backhoe
Make/Model:            CAT 420F2
Year:                  2020
Purchase Price:        $95,000
Estimated Life:        10,000 hours
Annual Usage Est.:     500 hours
───────────────────────────────────────────────────────────────────────────────

OWNERSHIP COSTS (Annual)
═══════════════════════════════════════════════════════════════════════════════

1. DEPRECIATION
   Method: Straight-Line over useful life
   ────────────────────────────────────────────────────────────────────────────
   Purchase Price:                              $95,000
   Less: Salvage Value (10%):                  ($9,500)
   Depreciable Amount:                          $85,500
   Useful Life (hours):                          10,000

   Hourly Depreciation:     $85,500 ÷ 10,000 = $8.55/hour

   Annual Depreciation (500 hrs):               $4,275

2. INTEREST/FINANCING
   ────────────────────────────────────────────────────────────────────────────
   Loan Amount:                                 $75,000
   Interest Rate:                                  6.5%
   Annual Interest (Year 1 approx):             $4,875

   OR Opportunity Cost Method:
   Average Investment: ($95,000 + $9,500) ÷ 2 = $52,250
   Interest Rate:                                  6.5%
   Annual Interest Cost:                        $3,396

3. INSURANCE
   ────────────────────────────────────────────────────────────────────────────
   Equipment Insurance (annual):                $1,200

4. PROPERTY TAXES
   ────────────────────────────────────────────────────────────────────────────
   Tax Rate:                                      1.5%
   Assessed Value:                              $65,000
   Annual Tax:                                    $975

5. STORAGE
   ────────────────────────────────────────────────────────────────────────────
   Monthly Storage Cost:                          $150
   Annual Storage:                              $1,800

───────────────────────────────────────────────────────────────────────────────
TOTAL ANNUAL OWNERSHIP COSTS:                  $11,646
  (Uses $3,396 opportunity cost. With loan interest of $4,875: $13,125)
───────────────────────────────────────────────────────────────────────────────

OPERATING COSTS (Per Hour)
═══════════════════════════════════════════════════════════════════════════════

1. FUEL
   ────────────────────────────────────────────────────────────────────────────
   Fuel Consumption:                           3.5 gal/hr
   Fuel Price:                                 $3.50/gal
   Hourly Fuel Cost:                           $12.25/hr

2. MAINTENANCE & REPAIRS
   ────────────────────────────────────────────────────────────────────────────
   Oil/Filters (per 250 hrs): $350 ÷ 250 =     $1.40/hr
   Scheduled Maintenance:                       $2.00/hr
   Repair Reserve (3% of purchase/1000 hrs):   $2.85/hr
   Tires/Tracks Reserve:                        $1.50/hr
   ────────────────────────────────────────────────────────────────────────────
   Total Maintenance/Repair:                    $7.75/hr

───────────────────────────────────────────────────────────────────────────────
TOTAL HOURLY OPERATING COSTS:                  $20.00/hr
───────────────────────────────────────────────────────────────────────────────

RATE CALCULATION
═══════════════════════════════════════════════════════════════════════════════

Ownership Costs:
  $11,646/year ÷ 500 hrs/year =                $23.29/hr

Operating Costs:                                $20.00/hr
                                              ──────────
COST RATE (use this for job costing and WIP):   $43.29/hr

OPTIONAL MARKUP (bidding and customer billing only):
Add: Overhead Markup (15%):                      $6.49/hr
Add: Profit Margin (10%):                        $4.33/hr
                                              ──────────
CALCULATED BILLING RATE:                        $54.11/hr

ROUNDED BILLING RATE:                           $54.00/hr

═══════════════════════════════════════════════════════════════════════════════

COMPARISON TO MARKET:
  Local Rental Rate:                            $450/day (8 hrs) = $56.25/hr
  Our Billing Rate:                             $54.00/hr

  ✓ Rate is competitive with rental market
  (Our rate includes fuel. Most rental rates do not, so ask.)

═══════════════════════════════════════════════════════════════════════════════
```

> **Do not put markup in job cost.** Charging your own jobs more than your equipment costs creates profit that no customer has paid. It overstates job cost, distorts cost-to-cost % complete, and must be removed from GAAP statements. Use the $43.29 cost rate for job cost. A related equipment company that leases to you is a different case; see [Multi-Entity Structures](../docs/advanced/01-multi-entity-structures.md).

---

## Quick Rate Calculator

### Hourly Equipment Rate Formula

```
QUICK RATE FORMULA

Billing Rate = cost rate + markup. Cost Rate = the first two lines only.

Billing Rate =
    (Annual Ownership Costs ÷ Annual Hours)
  + Hourly Operating Costs
  + Markup

WHERE:

Annual Ownership Costs =
  + Depreciation
  + Interest/Financing
  + Insurance
  + Property Tax
  + Storage

Hourly Operating Costs =
  + Fuel
  + Maintenance
  + Repairs
  + Consumables

Markup = for example 15-25% for overhead and profit (billing only)
```

### Simplified Calculation Table

| Equipment | Purchase Price | Annual Hours | Ownership $/hr | Operating $/hr | Markup | Billing Rate |
|-----------|----------------|--------------|----------------|----------------|--------|---------------|
| E-001 Backhoe | $95,000 | 500 | $23.29 | $20.00 | 25% | $54.00/hr |
| E-002 Skid Steer | $52,000 | 600 | $12.50 | $12.00 | 25% | $31.00/hr |
| E-003 Dump Truck | $68,000 | 18,000 mi | $0.35/mi | $0.45/mi | 25% | $1.00/mi |
| E-004 Excavator | $185,000 | 400 | $58.00 | $28.00 | 25% | $108.00/hr |
| E-005 Pickup Truck | $65,000 | 15,000 mi/yr | $0.25/mi | $0.30/mi | 25% | $0.69/mi |
| E-006 Compressor | $12,000 | 400 | $6.00 | $4.00 | 25% | $13.00/hr |
| E-007 Generator | $8,500 | 300 | $5.50 | $8.00 | 25% | $17.00/hr |

Cost rate for job costing = Ownership + Operating (for example, $43.29 for E-001).

---

## Own vs. Rent Analysis

### Decision Framework

```
OWN VS. RENT ANALYSIS WORKSHEET

Equipment Type: _________________________________
Current Rental Rate: $_________/day  $_________/week  $_________/month

STEP 1: Estimate Annual Usage
────────────────────────────────────────────────────────────────────────────────
  Days needed this year:              _____ days
  Days needed next year (est):        _____ days
  Days needed Year 3 (est):           _____ days
  Average Annual Days:                _____ days

STEP 2: Calculate Rental Cost
────────────────────────────────────────────────────────────────────────────────
  Annual Rental Cost: _____ days × $_____/day = $_____________

STEP 3: Calculate Ownership Cost
────────────────────────────────────────────────────────────────────────────────
  Purchase Price:                               $_____________
  Financing Cost (5 years):                     $_____________
  Insurance (annual):                           $_____________
  Maintenance (annual):                         $_____________
  Storage (annual):                             $_____________
  ─────────────────────────────────────────────────────────────
  5-Year Total Ownership Cost:                  $_____________
    (purchase + financing + 5 × each annual cost)
  Less: Estimated Resale Value:                ($_____________)
  ─────────────────────────────────────────────────────────────
  Net 5-Year Cost:                              $_____________
  Annual Equivalent:                            $_____________

STEP 4: Compare
────────────────────────────────────────────────────────────────────────────────
  Annual Rent Cost:                             $_____________
  Annual Own Cost:                              $_____________

  DIFFERENCE:                                   $_____________

  □ OWN - If ownership cost is lower
  □ RENT - If rental cost is lower

STEP 5: Consider Intangibles
────────────────────────────────────────────────────────────────────────────────
  □ Availability when needed (own advantage)
  □ Maintenance hassle (rent advantage)
  □ Cash flow impact (rent advantage)
  □ Tax benefits of ownership
  □ Storage space requirements
  □ Utilization risk if work decreases

RECOMMENDATION: □ OWN    □ RENT    □ RENT UNTIL USAGE INCREASES
```

### Break-Even Analysis

```
BREAK-EVEN UTILIZATION

Equipment: _________________________________

Break-Even Days = Annual FIXED Ownership Cost
                  ÷ (Daily Rental Rate - Your Own Daily Running Cost)

Leave out fuel from both sides if you pay it either way.

Example:
  Annual Fixed Ownership Cost:  $15,000
  Daily Rental Rate:            $450
  Own repairs/wear per day:     $50
  Break-Even Days:              $15,000 ÷ $400 = 37.5, or 38 days/year

If you use the equipment MORE than 38 days/year → OWN
If you use the equipment LESS than 38 days/year → RENT
```

---

## Rate Card Template

### Company Equipment Rate Card

```
═══════════════════════════════════════════════════════════════════════════════
                        [COMPANY NAME]
               EQUIPMENT BILLING RATES (INCLUDE MARKUP)
                    Effective: _______________
═══════════════════════════════════════════════════════════════════════════════

HEAVY EQUIPMENT
───────────────────────────────────────────────────────────────────────────────
Equipment                    Hourly Rate    Daily Rate    Weekly Rate
───────────────────────────────────────────────────────────────────────────────
Backhoe (E-001)             $54.00         $405.00       $1,785.00
Skid Steer (E-002)          $31.00         $235.00       $1,050.00
Excavator (E-004)           $108.00        $815.00       $3,600.00

VEHICLES
───────────────────────────────────────────────────────────────────────────────
Equipment                    Per Mile       Daily Rate    Weekly Rate
───────────────────────────────────────────────────────────────────────────────
Dump Truck (E-003)          $1.00          $250.00       $1,100.00
Pickup Truck (E-005)        $0.69          $85.00        $375.00

SMALL EQUIPMENT
───────────────────────────────────────────────────────────────────────────────
Equipment                    Hourly Rate    Daily Rate    Weekly Rate
───────────────────────────────────────────────────────────────────────────────
Air Compressor (E-006)      $13.00         $95.00        $425.00
Generator (E-007)           $17.00         $125.00       $550.00

═══════════════════════════════════════════════════════════════════════════════
NOTES:
- Rates do NOT include an operator. Charge operator labor separately
- Rates include fuel. If you bill fuel separately, take it out of the rate
- For job cost and WIP, charge the cost rate, not these rates
- Minimum charge: 4 hours or daily rate, whichever is less
- Damage is responsibility of project (report immediately)
═══════════════════════════════════════════════════════════════════════════════
```

---

## Equipment Utilization Tracking

### Monthly Utilization Report

| Equipment | Avail Hours | Hours Used | Utilization % | At Billing Rate | At Cost Rate | Markup |
|-----------|-------------|------------|---------------|---------|------|--------|
| E-001 Backhoe | 176 | 120 | 68% | $6,480 | $5,195 | $1,285 |
| E-002 Skid Steer | 176 | 95 | 54% | $2,945 | $2,328 | $617 |
| E-003 Dump Truck | 4,000 mi | 2,800 mi | 70% | $2,800 | $2,240 | $560 |
| E-004 Excavator | 176 | 45 | 26% | $4,860 | $3,870 | $990 |
| E-005 Pickup | 2,500 mi | 1,800 mi | 72% | $1,242 | $990 | $252 |
| E-006 Compressor | 176 | 80 | 45% | $1,040 | $800 | $240 |
| E-007 Generator | 176 | 60 | 34% | $1,020 | $810 | $210 |
| **TOTALS** | | | **53% avg** | **$20,387** | **$16,233** | **$4,154** |

The cost column uses budgeted rates. Ownership cost does not fall when a machine sits idle, so compare it to actual ownership and operating cost each quarter.

**Target Utilization: 60%+ for owned equipment** (illustrative; set your own)

---

## QBO Integration

### Setting Up Equipment in QBO

```
CHART OF ACCOUNTS

Numbers match construction-coa-general-contractor.csv.

Fixed Assets:
  15300 - Vehicles
  15350 - Accumulated Depreciation - Vehicles
  15400 - Equipment - Heavy
  15450 - Accumulated Depreciation - Heavy Equipment
  15500 - Equipment - Small Tools
  15550 - Accumulated Depreciation - Small Equipment

Cost of Goods Sold (job cost):
  54100 - Equipment - Owned Charges
  54200 - Equipment - Rental (external rentals)
  54300 - Equipment - Fuel (Job)

Equipment cost pool (overhead until charged to jobs):
  62400 - Equipment Maintenance - Shop
  62500 - Depreciation - Vehicles
  62600 - Depreciation - Equipment
  62900 - Equipment Costs Applied to Jobs (contra; credit balance)

Income (only when you bill a CUSTOMER for equipment):
  40400 - Equipment Revenue
```

### Recording Equipment Charges to Jobs

**Internal charge to a job (journal entry):**

```
Debit:  54100 Equipment - Owned Charges (Project: [job])   $XXX
Credit: 62900 Equipment Costs Applied to Jobs (no project)  $XXX
```

Example: 40 hours × $43.29 = $1,731.60. Total company expense does not change; the cost moves from overhead to the job.

**Billing a customer for equipment (T&M jobs):**

Create a Product/Service for each piece of equipment:
- Name: "E-001 Backhoe"
- Type: Service
- Rate: $54.00/hour
- Income Account: 40400 Equipment Revenue

### Tracking Equipment by Project

1. Keep a usage log: machine, project, date, hours
2. Each month, post the journal entry above with the project on the debit line
3. Do not create an invoice for an internal charge. It would bill the customer and record false revenue
4. Run Project profitability or "Profit and Loss by Customer" to see equipment cost per job

---

## Annual Rate Review Checklist

```
ANNUAL EQUIPMENT RATE REVIEW

Date: ____________

□ Update fuel prices (current average: $_____/gal)
□ Review actual maintenance costs vs. estimates
□ Adjust depreciation for actual usage
□ Update insurance premiums
□ Check current rental market rates
□ Review utilization percentages
□ Identify underutilized equipment (consider selling)
□ Identify equipment to be replaced
□ Calculate new rates
□ Distribute updated rate card
□ Update QBO Product/Service rates

APPROVED BY: _________________ DATE: _________
```

---

## Formulas for Excel/Google Sheets

### Hourly Depreciation
```
= (Purchase_Price - Salvage_Value) / Useful_Life_Hours
```

### Annual Ownership Cost
```
= Depreciation + Interest + Insurance + Tax + Storage
```

### Billing Rate (drop the markup for the job cost rate)
```
= (Annual_Ownership / Annual_Hours + Hourly_Operating) * (1 + Markup%)
```

### Break-Even Days
```
= Annual_Fixed_Ownership_Cost / (Daily_Rental_Rate - Own_Daily_Running_Cost)
```

### Utilization Percentage
```
= Hours_Used / Available_Hours * 100
```

---

## Best Practices

1. **Review rates annually** - Costs change, update rates accordingly
2. **Track actual costs** - Compare estimates to reality
3. **Monitor utilization** - Low utilization = consider renting instead
4. **Charge all jobs** - Every project should bear equipment cost
5. **Compare to market** - Stay competitive with rental rates
6. **Include all costs** - Don't forget insurance, storage, financing
7. **Document decisions** - Keep records of own vs. rent analysis

---

*Template designed for use with QBO Construction Accounting Guide*

---

*Template only, provided "as is." It is not professional or legal advice and may not meet the rules that apply to you. Adapt it and have a qualified professional review it. See the [full disclaimer](../README.md#%EF%B8%8F-important-disclaimer). Remove this line from your own copy.*
