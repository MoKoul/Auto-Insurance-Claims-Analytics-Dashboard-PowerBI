# Auto Insurance Claims Analytics Dashboard (Power BI)

An interactive Power BI dashboard that analyses 1,000 auto insurance claims to show **where claim cost comes from, what drives it, and which claims deserve fraud review**.

![Overview page](screenshots/01_overview.png)

---

## Business problem

Claims are an insurer's largest cost. A claims or fraud analyst has to answer three questions:

1. Where is the money going (incident type, severity, state, vehicle)?
2. What does a typical claim look like, and how is cost distributed?
3. Which claims look suspicious, and how much do they cost?

This dashboard answers those questions and ends with recommendations a claims manager could act on.

## Headline numbers

| Metric | Value |
|---|---|
| Claims analysed | 1,000 |
| Total claim cost | $52.8M |
| Average claim | $52.76K |
| Fraud-flagged claims | 247 (24.7%) |
| Cost of fraud-flagged claims | $14.9M (28.2% of total) |

## Dashboard pages

| Page | What it shows |
|---|---|
| **Overview** | KPIs, weekly claim cost and volume, cost by incident type, severity mix, cost by state |
| **Claim Analysis** | Claim cost components (injury / property / vehicle), average cost by severity, incident type x severity heatmap, time-of-day pattern, top vehicle makes, claim size distribution |
| **Fraud Analysis** | KPIs, fraud rate by severity, incident type and insured hobby; fraud vs. non-flagged claim cost; claim amount vs. customer tenure; fraud cost share |

There are slicers for **incident state, incident type and age group** across all pages.

![Claim Analysis page](screenshots/02_claim_analysis.png)
![Fraud Analysis page](screenshots/03_fraud_analysis.png)

---

## Key findings

1. **Collisions are the cost.** Single-vehicle and multi-vehicle collisions are about $26M each, roughly 98% of all claim cost. Theft and parked-car claims average only $5-6K and about $0.9M.
2. **Geography follows volume.** NY, SC and WV carry about 75% of claim cost.
3. **No meaningful signal in** time of day (239-271 claims per window), vehicle make (top makes within $4.0-4.5M) or weekly trend (stable at $5.7-6.9M after a partial first week). 

4. **Claim size is bimodal.** 177 claims (17.7%) are under $10K, 766 (76.6%) are above $40K, and only 57 fall in between. 263 claims (26.3%) exceed $70K.
5. **Vehicle damage is about 70% of collision claim cost** (about $19M of about $27M per collision type), with injury and property claims at about $4M each. 
6. **Incident type matters more than the severity label.** Collisions average $61-66K versus $5-6K for theft and parked car. Within a single incident type, average cost changes by only about 2-5% between severity levels. The headline severity averages mostly reflect the mix of incident types. Total Loss averaging slightly below Major Damage ($62K vs $64K) is a data oddity worth noting.
7. **Fraud-flagged claims are more expensive.** They are 24.7% of claims but 28.2% of cost: about $60K per flagged claim versus about $50K for the rest (roughly 20% higher).
8. **Major Damage is the fraud hotspot.** It accounts for 167 of 247 flagged claims (67.6%), and about 60% of Major Damage claims are flagged.


## Recommendations

| # | Recommendation | Evidence |
|---|---|---|
| 1 | **Fraud triage rule:** automatically route Major Damage claims to special investigation (SIU) review. | 60% flagged; 68% of all flagged claims |
| 2 | **Two-speed claims handling:** fast-track low-value theft and parked-car claims; keep senior adjusters on claims above $40K. | 17.7% of claims under $10K; 76.6% above $40K |
| 3 | **Control vehicle repair cost** (preferred repair network, parts benchmarking, estimate audits on large claims). | Vehicle damage is about 70% of collision cost |



## Data

- **Source:** public Kaggle dataset `insurance_claims.csv` (auto insurance claims with a fraud flag).
- **Size:** 1,000 claims, 39 columns, roughly two months of incidents (January-February 2015).

### Data preparation (Power Query)

- Removed the empty `_c39` column.
- Set data types (dates, text IDs, decimals) and renamed inconsistent columns (`policy_deductable`, `capital-gains`).
- Replaced `?` placeholders in `collision_type`, `property_damage` and `police_report_available` with explicit labels.
- Corrected the "Suburu" spelling to "Subaru".
- Checked for duplicate policy numbers.

### Model

- A single `Claims` fact table plus a `Calendar` date table (related on `incident_date`).


## Files

```
├── Claim_Analytics.pbix
├── Claim_Analytics.pdf
├── data/insurance_claims.csv
├── screenshots/
└── README.md
```

## License
This project is licensed under the MIT License.
