<div align="center">

<img src="assets/amdor_logo.png" alt="AMDOR Analytics" width="230">

# Riverdale Hospital Analysis

### One dashboard for patients, conditions, admissions, insurance and revenue across five years

![Power BI](https://img.shields.io/badge/Power%20BI-Desktop-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Measures-0A66C2?style=for-the-badge)
![Healthcare](https://img.shields.io/badge/Domain-Healthcare-1B5E20?style=for-the-badge)
![Data](https://img.shields.io/badge/Records-about%2010K-63A537?style=for-the-badge)

**AMDOR Analytics Power BI project 2 &nbsp;·&nbsp; Hospital performance &nbsp;·&nbsp; 2019 to 2023**

[**Question**](#the-question) &nbsp;•&nbsp; [**Key results**](#key-results) &nbsp;•&nbsp; [**Dashboard**](#the-dashboard) &nbsp;•&nbsp; [**Method**](#method) &nbsp;•&nbsp; [**Recommendations**](#recommendations) &nbsp;•&nbsp; [**Limits**](#limits)

</div>

## The question

Riverdale Hospital holds patient, admission, insurance and billing records, but leaders had no single view of them.

**Who are the hospital's patients, which conditions and admission types drive demand, who pays, and how is revenue moving?**

## Key results

| Measure | Value | Against last year |
|---|---|---|
| Total patients | **9.38K** (4.9K female, 4.7K male) | +18.4% |
| Total revenue | **$255.2M** | +19.0% |
| Total doctors (distinct names in the data) | 9.42K | +18.2% |
| Insurance providers | 5 | No change |
| Most common condition | **Asthma** (1,699 patient records) | Cancer 1,692 and hypertension 1,678 follow |
| Admission types | Urgent 3.3K, Emergency 3.3K, Elective 3.2K | Demand is almost evenly split |
| Insurance spread | Cigna 2,008, Blue Cross 2,007, Aetna 1,990, UnitedHealthcare 1,949, Medicare 1,898 | No single payer dominates |
| Most common medication | Penicillin (2,046) | Lipitor 1,979 and Aspirin 1,948 follow |

Headline measures show the hospital growing on every count. Demand is balanced across genders, admission types and insurers.

## The dashboard

One report page with a **Year** slicer (2019 to 2023). It is arranged in four bands: headline measures, patient demographics, conditions and doctors, and admissions with insurance, then the revenue timeline and a written conclusion.

<div align="center">
<img src="assets/riverdale_dashboard.png" alt="Riverdale Health Analysis Power BI dashboard" width="820">
</div>

### What the visuals show

- **Demographics:** the 26 to 85 age groups each hold about 1,430 to 1,490 patient records. The 18 to 25 group is smaller (1,173) and also covers fewer years of age. Blood types are evenly spread (1,222 to 1,261 each).
- **Conditions:** asthma, cancer, hypertension, arthritis, obesity and diabetes are all within about 5% of each other (1,617 to 1,699 records).
- **Doctors:** the busiest doctor, Michael Johnson, has 7 patients. Seven others have 5 and the rest have 4.
- **Admissions and insurance:** all five insurers and all three admission types carry a similar load.
- **Revenue:** daily revenue moves in a steady band from 2019 to 2023, with no single dramatic break.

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
- **Keep revenue growth honest.** Revenue grew 19.0%. Check that growth comes from steady service lines and efficient billing, not one-off spikes.
- **Keep the dashboard live.** Refresh it on a schedule and review it with clinical leads.

## Limits

- Counts in the demographic, condition and insurance visuals are patient records (about 9.9K), while the headline shows 9.38K patients. Some patients appear more than once.
- The data looks synthetic. Distributions are very even, so the hospital-style conclusions are for practice, not clinical decision making.
- Doctor volumes are small (4 to 7 patients each). Workload conclusions from them are weak.
- The dashboard's written conclusion lists hypertension, diabetes and asthma as the most common conditions. The chart shows asthma first, then cancer and hypertension. This README follows the chart.
- The conclusion also describes the 18.2% growth as revenue growth. On the cards, 18.2% belongs to doctors and revenue is +19.0%. This README follows the cards.
- Revenue is shown as recorded. Costs and profit are not part of this dataset.

## Files

| File | Purpose |
|---|---|
| `Riverdale Hospital Analysis.pdf` | Export of the dashboard |
| `assets/riverdale_dashboard.png` | Screenshot used in this README |
| `assets/amdor_logo.png` | Logo |

The Power BI file (`.pbix`) and the source CSV can be added to this repository to let others open the report.

## Author

**Ogheneughwe Godwin AKISE**, Data Scientist and Analyst

[LinkedIn](https://www.linkedin.com/in/ogheneughwe-akise) · [GitHub](https://github.com/Ogheneughwe) · [X](https://x.com/ogheneughwe)
