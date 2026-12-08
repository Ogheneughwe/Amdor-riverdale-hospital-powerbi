<div align="center">

<img src="assets/amdor_logo.png" alt="AMDOR Analytics" width="230">

# Riverdale Hospital Analysis

### One dashboard for patients, conditions, admissions, insurance and revenue across five years

![Power BI](https://img.shields.io/badge/Power%20BI-Desktop-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Measures-0A66C2?style=for-the-badge)
![Healthcare](https://img.shields.io/badge/Domain-Healthcare-1B5E20?style=for-the-badge)
![Data](https://img.shields.io/badge/Admissions-10%2C000-63A537?style=for-the-badge)

**AMDOR Analytics Power BI project 2 &nbsp;·&nbsp; Hospital performance &nbsp;·&nbsp; Admissions from October 2018 to October 2023**

[**Question**](#the-question) &nbsp;•&nbsp; [**Key results**](#key-results) &nbsp;•&nbsp; [**Dashboard**](#the-dashboard) &nbsp;•&nbsp; [**Method**](#method) &nbsp;•&nbsp; [**Recommendations**](#recommendations) &nbsp;•&nbsp; [**Limits**](#limits)

</div>

## The question

Riverdale Hospital holds patient, admission, insurance and billing records, but leaders had no single view of them.

**Who are the hospital's patients, which conditions and admission types drive demand, who pays, and how is revenue moving?**

## Key results

Figures below were checked against `data/healthcare_dataset.csv` (10,000 admissions).

| Measure | Value |
|---|---|
| Total patients | **9,378** distinct patients (4.9K female, 4.7K male) |
| Total revenue | **$255.2M** (sum of billing amounts, $255.17M) |
| Total doctors | 9,416 distinct doctor names |
| Insurance providers | 5 |
| Most common condition | **Asthma** (1,699 patients), then cancer (1,692) and hypertension (1,678) |
| Admission types | Urgent 3.3K, Emergency 3.3K, Elective 3.2K, almost evenly split |
| Insurance spread | Cigna 2,008, Blue Cross 2,007, Aetna 1,990, UnitedHealthcare 1,949, Medicare 1,898 |
| Most common medication | Penicillin (2,046), then Lipitor (1,979) and Aspirin (1,948) |

Demand is balanced across genders, admission types and insurers. Condition, insurer and medication counts are distinct patients in each group, so a patient admitted for more than one reason is counted in each group and the groups add to more than 9,378.

### Revenue by year, from the data

| Year | Admissions | Revenue |
|---|---|---|
| 2018 (from 30 Oct) | 303 | $7.5M |
| 2019 | 1,973 | $50.1M |
| 2020 | 2,044 | $52.8M |
| 2021 | 2,063 | $52.4M |
| 2022 | 2,001 | $51.7M |
| 2023 (to 30 Oct) | 1,616 | $40.7M |

Full years are flat at about $50M to $53M. The dashboard's cards show +18.2% to +19.0% against last year, which these totals do not reproduce. See [Limits](#limits).

## The dashboard

One report page with a **Year** slicer (2018 to 2023). It is arranged in four bands: headline measures, patient demographics, conditions and doctors, and admissions with insurance, then the revenue timeline and a written conclusion.

<div align="center">
<img src="assets/riverdale_dashboard.png" alt="Riverdale Health Analysis Power BI dashboard" width="820">
</div>

### What the visuals show

- **Demographics:** the 26 to 85 age groups each hold about 1,430 to 1,490 patient records. The 18 to 25 group is smaller (1,173) and also covers fewer years of age. Blood types are evenly spread (1,222 to 1,261 each).
- **Conditions:** asthma, cancer, hypertension, arthritis, obesity and diabetes are all within about 5% of each other (1,617 to 1,699 records).
- **Doctors:** the busiest doctor, Michael Johnson, has 7 patients. Seven others have 5 and the rest have 4.
- **Admissions and insurance:** all five insurers and all three admission types carry a similar load.
- **Revenue:** daily revenue moves in a steady band from 2019 to 2023, with no single dramatic break. Annual totals are flat, not growing (see above).

## Method

```mermaid
flowchart LR
    A[Hospital records CSV] --> B[Power Query: clean types, dates, categories]
    B --> C[Data model]
    C --> D[DAX measures: patients, doctors, revenue, year on year]
    D --> E[One-page dashboard with Year slicer]
    E --> F[Conclusion and recommendations]
```

1. **Load and clean** the hospital records in Power Query, setting data types and standardising categories.
2. **Measure** patient count, distinct doctors, insurers and revenue in DAX, with a previous-year comparison.
3. **Visualise** in four themed bands, so each question has its own panel.
4. **Interpret** the results in a written conclusion and recommendations on the page.

## Recommendations

- **Plan for even demand.** Urgent, emergency and elective admissions are about equal, so staff and bed capacity should not lean on one type.
- **Protect the payer mix.** No insurer dominates. Keep all five relationships strong and look for new insurers to widen access.
- **Target chronic care.** Asthma, cancer, hypertension, arthritis, obesity and diabetes each affect a similar number of patients. Preventive programmes could reduce repeat cases.
- **Serve the middle and senior ages.** Most patient records fall between 36 and 85, so senior and chronic-disease services deserve attention.
- **Check the growth measures.** Annual revenue is flat at about $50M to $53M, so confirm how the year-on-year cards are calculated before quoting growth. Then look for ways to lift revenue per admission.
- **Keep the dashboard live.** Refresh it on a schedule and review it with clinical leads.

## Limits

- **The year-on-year cards look wrong.** They show +18.2% (doctors), +18.4% (patients) and +19.0% (revenue). Annual totals from the CSV are flat, and 2018 and 2023 are part years (30 October to 31 December 2018 and 1 January to 30 October 2023), which distorts any comparison with them. The card logic in the `.pbix` should be reviewed.
- **The written conclusion on the dashboard conflicts with the charts.** It lists hypertension, diabetes and asthma as the most common conditions, but the chart shows asthma, cancer, hypertension. It also calls 18.2% revenue growth. This README follows the charts.
- The data looks synthetic. Distributions are very even, so the conclusions are for practice, not clinical decision making.
- 9,416 doctor names serve 10,000 admissions, so each doctor has 4 to 7 patients. Workload conclusions from the doctor chart are weak.
- Revenue is the billing amount recorded. Costs and profit are not part of this dataset.

## Files

| File | Purpose |
|---|---|
| `Riverdale Hospital Analysis.pbix` | The Power BI report (open in Power BI Desktop) |
| `Riverdale Hospital Analysis.pdf` | Export of the dashboard |
| `data/healthcare_dataset.csv` | Source data: 10,000 admissions, 14 columns |
| `assets/` | Screenshot used in this README and the logo |

## Author

**Ogheneughwe Godwin AKISE**, Data Scientist and Analyst

[LinkedIn](https://www.linkedin.com/in/ogheneughwe-akise) · [GitHub](https://github.com/Ogheneughwe) · [X](https://x.com/ogheneughwe)
