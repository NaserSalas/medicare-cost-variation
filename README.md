# Why Do Medicare Costs Vary? Service Mix vs. Price

**A PySpark analysis of 9.8 million Medicare Part B claims records (CMS, 2024)**

[One-page policy brief (PDF)](docs/Medicare_Mix_vs_Price_Policy_Brief.pdf)

States that look expensive on Medicare's raw cost per service...

![Mix vs price](fig1_mix_vs_price.png)

## Key findings

- **Mix, not price, drives state differences.** Across all 50 states and DC, using standardized payments (which remove Medicare's geographic pay adjustments), service mix shifts cost per service by more than $2 in 34 states. Price does so in only 5, all of them *below* expectation. A state's gap from the national average correlates 0.98 with its mix effect and about 0 with its price effect. On actual payments, price matters in 22 states, mostly because of those geographic adjustments.
- **The "most expensive" states pay about the expected price.** Idaho, Wisconsin and DC top the raw ranking ($45 to $49 per service), but their service baskets cost 27% to 41% more than average while their prices are within 4% of expected.
- **About $2.9B (3.0%) of the $97.2B paid is estimated excess from high-utilization outliers.** California holds $716M of it, 5.6% of its own payments versus 2.2% for the median state.
- **Excess is concentrated.** Three office and hospital visit codes (99214, 99213, 99232) hold about a third of it.

![Excess concentration](fig2_excess_concentration.png)

## Why it matters

Payers and policymakers use cross-state cost comparisons to decide where to audit and what to renegotiate. Ranking states on raw cost per service would send reviewers to states that pay slightly *less* than expected for the procedures they perform. A mix-adjusted price index, combined with utilization outliers, gives a better-aimed starting point.

## Data

[CMS Medicare Physician & Other Practitioners by Provider and Service, 2024](https://data.cms.gov/): 3.1 GB, 9,781,673 rows (one row per provider × procedure code × place of service). The analysis uses 11 of 28 columns and the 9,761,004 rows for the 50 states and DC. Fee-for-service Part B only.

## Methods

**Mix/price decomposition.** For each procedure (HCPCS code × place of service), the national price is its services-weighted average payment. A state's *expected* cost per service applies national prices to the state's own service mix.

- Mix effect = expected cost − national average
- Price effect = actual cost − expected cost
- Gap = mix effect + price effect (verified to sum exactly)

Run on both actual and standardized (geographically adjusted) payments.

**High-utilization outliers.** Each provider-procedure record is compared with peers sharing the same state, HCPCS code and place of service (groups of 20+ providers). A record is flagged if its services per beneficiary exceed Q3 + 3×IQR **and** are at least 2× the peer median. Estimated excess = (services per beneficiary − peer median) × beneficiaries × average payment.

## Tools

Bash/gawk (cleaning) · HDFS · MapReduce · Hive · Impala · **PySpark** · Tableau

## Repository

```
src/        PySpark notebook/script: decomposition + outlier analysis
(root)    charts used above
docs/       one-page policy brief
```

## My role

Team project for *Big Data and Cloud Computing* (WashU Olin, Fall 2026) with Akaash Ganatra, Manish Verma and Ajay Verma. **I built the PySpark high-utilization outlier analysis and an independent mix/price decomposition**, which matched the team's mix-adjusted index to three decimals. The code in `src/` is mine.

## Limitations

One year of fee-for-service data; associations, not causation; no quality or outcome measures (a higher price may reflect better care). Outliers are statistical flags relative to peers, **not evidence of fraud or overpayment**.
