
# Nescafé Instant Coffee Pricing Strategy

## Overview
Pricing and promotion analysis for the instant coffee category of a grocery retailer: estimate how demand responds to price, test whether national-brand promotions actually make money once cannibalization is counted, and recommend a strategy that maximizes category gross margin dollars without hurting shopper value perception.

The category covers three SKUs: Nescafé Clásico ($5.99), Nescafé Gold ($8.99) and a Private Label alternative ($3.99). The analysis uses a synthetic dataset calibrated to published grocery scanner-data benchmarks, so the project is a decision-support framework to validate with real point-of-sale data, not a set of validated retail results.

## Business problem
National-brand promotions drive shopper traffic and lend the aisle credibility, but they can pull deal-seeking shoppers away from Private Label, which earns almost twice the gross margin rate. Finance has limited visibility into whether Clásico promotions create incremental margin dollars or just shift volume between SKUs and dilute category profit.

Instant coffee is also a growing format. The report cites National Coffee Association figures showing past-day instant coffee consumption rising from 6% of coffee drinkers in 2021 to 11% in 2025.

The central question:

**How should the retailer price and promote three instant coffee SKUs to maximize category gross margin while keeping the category attractive to shoppers?**

## Objectives
1. Check whether current shelf prices fit each SKU's demand profile
2. Measure whether Clásico promotions are profitable once Private Label cannibalization is included
3. Test whether Gold has the pricing power to support a price increase
4. Compare alternative strategies on category gross margin
5. Test whether the promotion calendar is justified on long-run customer value

## Data
No retailer-level scanner data is publicly available, so the dataset is generated in the notebook (fixed random seed) to mimic real grocery data. Parameters are calibrated to benchmarks from the Dominick's Finer Foods database (University of Chicago Kilts Center).

| Dimension | Detail |
|---|---|
| Size | 10 stores × 104 weeks × 3 SKUs = 3,120 store-week-SKU rows |
| Store effects | Store volume factor drawn from a log-normal distribution |
| Seasonality | Cosine cycle peaking in winter (±12%) plus a 10% holiday lift in weeks 51–52 |
| Promotions | Clásico ~20% of weeks at 15–25% off; Gold ~12%; Private Label ~8%, staggered by store |
| Elasticities | Planted own-price elasticities of −2.1 (Clásico), −1.6 (Gold), −2.5 (Private Label) |
| Cross-price effect | Clásico promotions reduce Private Label volume (cross-elasticity 0.45) |
| Costs | COGS of 72% / 68% / 55% of regular price, plus shrink |

Because the elasticities and the cross-price effect are assumptions built into the data, the results show how the method behaves under those assumptions. They are not evidence about any real store.

## Approach
1. **Demand estimation**: Log-log OLS by SKU (statsmodels) on own price, competitor price, holiday and seasonality, so the price coefficient reads directly as elasticity.
2. **Optimal price benchmark**: Lerner condition, P* = MC / (1 + 1/ε), used as a directional ceiling rather than a target.
3. **Promotion ROI**: Clásico margin change at five discount depths (10–30%) net of Private Label margin lost to cannibalization.
4. **Willingness-to-pay**: Median WTP from the inverse demand curve, plus an Economic Value to Customer (EVC) build-up from the Private Label reference price, adding brand, quality and convenience premiums.
5. **Scenario comparison**: Five strategies compared on weekly and annual category gross margin, with a rate / mix / volume decomposition.
6. **Store segmentation**: Premium, Mainstream and Price-Sensitive stores inferred from Gold share and promotion lift, with segment-level elasticities and constrained price recommendations.
7. **Customer lifetime value**: Store-SKU CLV with and without the promotion calendar, compared against the annual cost of the promotions.
8. **Non-linear pricing**: 2-pack quantity discount, Clásico + Private Label bundle and a Subscribe and Save model for Gold.

## Final outcomes
- **Estimated elasticities:** Gold is the least price-sensitive at −1.60, Clásico falls in between at −1.96 and Private Label is the most sensitive at −2.41. Estimates sit close to the planted values, which confirms the estimation code works.
- **Clásico promotions are margin-negative at every depth tested.** A 20% discount adds about 191 units a week but loses about $292 of Clásico margin and about $105 of Private Label margin from roughly 58 cannibalized units, a net of about −$187 per week.

| Discount depth | Net margin impact per week |
|---|---|
| 10% off | −$58 |
| 15% off | −$111 |
| 20% off | −$187 |
| 25% off | −$295 |
| 30% off | −$446 |

- **Gold has pricing headroom.** Median WTP is about $13.01 for Gold and $7.38 for Clásico, and the Lerner benchmark is far above the current Gold shelf price. A conservative $1.00 increase to $9.99 is recommended instead of the theoretical $16.30.
- **Scenario comparison:** The combined strategy lifts annual category gross margin by $8,597 and the margin rate from 33.0% to 35.9%, with weekly units down about 2.4%.

| Scenario | Annual gross margin | Change vs. status quo | Margin rate |
|---|---|---|---|
| A: Status quo | $92,178 | n/a | 33.0% |
| B: Cut Clásico promo frequency from 20% to 10% of weeks | $93,258 | +$1,080 | 33.8% |
| C: Raise Gold from $8.99 to $9.99 | $98,153 | +$5,974 | 34.5% |
| D: 50% vendor funding on Clásico promos | $95,266 | +$3,087 | 34.1% |
| E: Combined (B + C + D) | $100,775 | +$8,597 | 35.9% |

- **Gold price is the largest single lever**, and the levers overlap, since B and D both act on Clásico promotions, so the combined gain is smaller than the sum of the individual gains.
- **Promotion calendar fails the CLV test:** The model estimates $4,424 per year in direct promotion cost and a further $7,417 reduction in store CLV, a CLV-to-cost ratio of −1.68×. This supports requiring vendor co-funding.
- **Non-linear pricing:** A Clásico 2-pack at $5.69 per jar adds about $68 of weekly margin and a Clásico + Private Label bundle adds about $29 at the best tested price. Neither is part of the core recommendation because the three main levers are simpler to execute.

### Recommendations
1. Cut Clásico promotion frequency from 20% to 10% of weeks.
2. Require at least 50% vendor funding for the remaining Clásico promotions.
3. Raise Nescafé Gold from $8.99 to $9.99.
4. Protect the Private Label price gap at $3.99, with a later test of $4.19.

### Pilot design
Run Scenario E in a controlled 8–12 week pilot with test and control stores from each segment. Track category gross margin dollars and rate, units by SKU, Private Label unit share, Gold unit retention and basket size and trip frequency. Roll out chain-wide if margin improves without a material drop in total units, Private Label share or Gold retention.

## Limitations
- **Synthetic data:** Results depend on the planted elasticities and cross-price effect and need validation on real point-of-sale data.
- **Illustrative segments:** Gold share spans only about 11.4% to 12.1% across stores, which is within sampling noise, so the segments are not statistically established groups.
- **Assumption-driven CLV and EVC:** The CLV comparison relies on assumed retention effects, and EVC relies on assumed differentiation values rather than survey data. A choice-based conjoint study would sharpen both.
- **Missing effects:** Basket-level traffic effects and competitor responses are not modeled.
- **Average elasticities:** Estimates are averages across stores, and real sensitivity varies by neighborhood and local competition.

## Tech stack
Python · pandas · NumPy · statsmodels (log-log OLS) · Matplotlib · price elasticity · Lerner pricing · willingness-to-pay / EVC · scenario analysis · customer lifetime value

## Project files
| File | Description |
|---|---|
| `Nescafe_Pricing_Strategy.ipynb` | Data generation, demand estimation, promotion ROI, scenarios, WTP/EVC, segmentation, CLV and non-linear pricing |
| `Nescafe_Pricing_Strategy_Report.pdf` | Written report with executive summary, results and recommendations |
| `nescafe_data.csv` | Synthetic dataset produced by the notebook |

## Future work
- Validate elasticities and cross-price effects on real scanner data (IRI, Nielsen, Dominick's)
- Basket-level analysis of whether Clásico promotions drive incremental store trips
- Vendor trade-spend records to replace assumed funding levels
- Member-level purchase history to separate loyal buyers from deal seekers
- Choice-based conjoint study for willingness-to-pay
- Store-level price optimization and competitor-response modeling
