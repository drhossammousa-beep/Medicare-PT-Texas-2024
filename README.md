# Medicare Physical Therapy Services in Texas (2024)

**What do physical therapists in private practice deliver to Medicare patients in Texas, and where does the money go?**

An analysis of real CMS claims data for 3,549 Texas physical therapists, classifying 49 billed services by clinical intervention type to examine service mix, payment, and how passive and active treatments are used.


![Dashboard overview](screenshots/overview.png)

## Data
- **Source:** CMS, [*Medicare Physician & Other Practitioners – by Provider and Service*](https://data.cms.gov/provider-summary-by-type-of-service/medicare-physician-other-practitioners/medicare-physician-other-practitioners-by-provider-and-service), 2024 data year (Medicare Part B fee-for-service claims).
- **Filters:** provider type *Physical Therapist in Private Practice*, state = Texas.
- **Size:** 18,527 rows, 3,549 providers, 49 service codes (HCPCS/CPT).
- **Grain:** one row = **one provider × one service code** for the year (checked: no duplicate provider–service pairs).

| File | Description |
|---|---|
| `data/Medicare_PT_2024_Texas.csv` | Input data (Texas PT rows, 14 columns) |
| `data/Medicare_PT_2024_Texas_Final.csv` | Output: input + intervention classification, payment totals and price-outlier flag |
| `data/Medicare_PT_2024_Texas_Providers.csv` | Output: one row per provider, services per intervention category |
| `Medicare_PT_Texas_Analysis.py` | Analysis notebook (exported from Google Colab) |
| `Medicare_PT_Texas_2024.pbix` | Power BI dashboard |
| `screenshots/` | Images of the three dashboard pages |

## Process

### 1. Inspection and validation
- Checked shape, data types, missing values and duplicates, and confirmed the grain.
- Converted provider IDs (NPI) to text, since they are identifiers, not quantities.
- Confirmed each service code has exactly one description.
- **Financial consistency:** Medicare payment ≤ allowed amount ≤ submitted charge. 2 rows have an allowed amount above the submitted charge, which can legitimately occur, so they were kept.
- **Logical check:** beneficiary-days never exceed total services.
- No zero or negative values. The minimum beneficiary count is 11, because CMS suppresses any provider–service pair with fewer than 11 beneficiaries.

### 2. Outlier detection
Prices differ by service: an evaluation is paid far more than 15 minutes of exercise. A single IQR across all rows therefore flagged about 4,000 rows, mostly normal evaluations. The IQR was instead calculated **within each service code**, which flagged **723 rows (3.9%)** with unusual prices for that service. Outliers were flagged, not removed.

### 3. Clinical classification of interventions
Each of the 49 codes was classified by a physical therapist (the author) into an intervention type and category:

| Category | Intervention types |
|---|---|
| **Active** | Therapeutic exercises (exercise, neuromuscular re-education, aquatic, group), Functional training (functional activities, gait, self-care, wheelchair, orthotic, cognitive, sensory), Biofeedback |
| **Passive** | Manual therapy (manual techniques, massage), Device-based treatment (electrical stimulation, ultrasound, traction, compression device, paraffin, whirlpool, diathermy, contrast baths), Kinesio taping, Compression bandage, Vestibular repositioning |
| **Diagnostic** | Assessment / Reassessment (evaluations, re-evaluation, functional capacity testing), EMG / Nerve conduction |
| **Other** | Remote therapeutic monitoring and telephone care, Wound care |

> Manual therapy is classified as passive here. This is debated, so key results are shown both with and without it.

### 4. Payment calculations
The `Avg_` columns are **averages per service**, so they cannot be summed or averaged directly. Totals were calculated as `Tot_Srvcs × average amount` before aggregating. For example, the true average payment per service is **$19.27**, whereas a simple mean of the average-payment column gives $28.87, because it gives a provider with 11 services the same weight as one with 5,000.

## Dashboard (Power BI)
Built from `data/Medicare_PT_2024_Texas_Final.csv`. Payment figures use `Total_Payment`, `Total_Allowed` and `Total_Submitted`, never averages of the `Avg_` columns, and therapists are counted with a distinct count of NPI.

| Page | Question | Contents |
|---|---|---|
| Overview | What is delivered? | Therapists, services, payment and payment per service; share of services vs share of payment by category; services by intervention type |
| Medicare Payment Analysis | Where does the money go? | Billed, allowed and paid totals; payment per service by category; share of billed charges paid by intervention type; top 10 services by payment |
| Who delivers the care, and where | Who provides it? | Therapists, cities and remote-monitoring users; therapists by intervention category; top 10 cities by number of therapists |

<details>
<summary>Screenshots of the other pages</summary>

![Medicare Payment Analysis](screenshots/payment.png)
![Who delivers the care, and where](screenshots/providers.png)

</details>

## Key findings

**Overview:** 3,549 providers delivered **7.93 million** services, and Medicare paid **$152.8M**, an average of **$19.27 per service**.

**1. Care is overwhelmingly active**

| Category | Share of services | Share of payment | Payment per service |
|---|---|---|---|
| Active | 83.6% | 82.8% | $19.09 |
| Passive | 14.3% | 10.0% | $13.48 |
| Diagnostic | 2.1% | 7.1% | $65.59 |
| Other | 0.1% | 0.1% | $31.19 |

Therapeutic exercises alone are 58% of all services. Device-based treatments are only about 3%. This pattern is consistent with clinical guidelines that favor active, exercise-based care. Diagnoses are not included in the data, so it cannot show whether any individual treatment was clinically appropriate.

**2. Evaluations carry more weight in payment than in volume.** Diagnostic services are 2.1% of services but 7.1% of payment, because each evaluation is paid once per visit at about $66, versus about $19 for a 15-minute treatment unit.

**3. Passive treatment is used alongside active care, not instead of it** (provider level, whole year)

| | Including manual therapy | Excluding manual therapy |
|---|---|---|
| Providers using any passive treatment | 2,633 | 671 |
| Passive treatment with no active treatment | 2 | 0 |
| More passive than active services | 53 | 3 |

The conclusion depends heavily on how manual therapy is classified. Either way, almost no provider bills passive treatment without active treatment. The data is aggregated per provider, so individual patients' treatment combinations cannot be seen.

**4. Older modalities have nearly disappeared.** Whirlpool, paraffin, diathermy and contrast baths were each billed by only 1–2 providers in the whole state. The largest passive modality is unattended electrical stimulation (G0283), used by 491 providers.

**5. Workload is concentrated.** The busiest 10% of providers (354) delivered **37.7%** of all services.

**6. Billed charges are list prices, not lost revenue.** Medicare paid about 28% of submitted charges overall, from 18% for device-based treatments to 65% for biofeedback (3 providers). This reflects providers' list prices against Medicare's fixed fee schedule, not the clinical value of each intervention. Medicare paid about 77% of the allowed amount across all types, consistent with 80% coinsurance less the 2% sequestration reduction.

**7. Remote therapeutic monitoring is barely used.** Only **50 of 3,549** providers billed remote monitoring codes.

## Limitations
- **Medicare Part B fee-for-service only:** mostly patients aged 65+, excluding Medicare Advantage and private insurance.
- **Suppression:** provider–service pairs with fewer than 11 beneficiaries are not published, so rare services are undercounted.
- **No diagnoses or patient-level data:** clinical appropriateness and per-patient treatment combinations cannot be assessed.
- **Bundled services are invisible:** services Medicare does not pay separately, such as hot/cold packs (97010), do not appear. This means passive treatment is likely under-represented: the 14.3% passive share reflects paid services only, not everything delivered in a session.
- **One state, one year:** Texas, 2024.
- The intervention classification reflects one clinician's judgement. Manual therapy in particular could reasonably be classified differently.

## Tools
Python (pandas) · Google Colab · Power BI (DAX) · Claude (AI assistant)

**How AI was used:** Claude helped with parts of the code (Python and DAX). The clinical classification of interventions, the interpretation of results, and the Power BI dashboard are the author's own.
