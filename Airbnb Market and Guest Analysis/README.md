# Airbnb Market and Guest Sentiment Analysis: California (Python)

## Overview
Python analysis of Airbnb listings and reviews across eight major California cities. The project cleans and engineers features on 64,897 listings and 3.67 million reviews, profiles pricing, occupancy and revenue, and applies lightweight sentiment analysis to find which guest experiences move reviews up or down.

The output is a launch playbook for a new host: what success looks like, which operational risks to fix first and when demand peaks.

## Business problem
A new Airbnb operator needs to be data-driven from day one. Pricing alone does not explain performance, and guest reviews hold signals about service quality, amenities and location accuracy that rarely make it into a pricing model.

The central question:

**Which pricing, operational and guest-experience levers drive profitable growth for a new California host?**

## What success looks like
| Level | Measures |
|---|---|
| Key indicator | Profitable growth, measured by RevPAR |
| Leading indicators | Higher 5-star rate and conversion; fewer cleanliness, comfort and noise complaints |
| Operational health | First response under 15 minutes, fast issue resolution, optimized pricing |

## Data
Source: [Inside Airbnb](https://insideairbnb.com), eight major California cities. Reviews span 2008–2025 and listings are active in 2025.

| Table | Raw rows | Cleaned rows | Contents |
|---|---|---|---|
| Listings | 80,739 | 64,897 | Host info, property type, price, location, availability, review counts |
| Neighborhoods | 589 | 581 | Neighborhood name and grouping |
| Reviews | 3,715,598 | 3,671,697 | Review date, reviewer details, comments |

The raw files are not included in this repository; download them from Inside Airbnb.

## Approach
1. **Data preparation**
   - **Listings:** missing categorical values filled with "Unknown" and missing licenses with "No License"; numeric types corrected; coordinates validated; dates parsed; prices stripped of `$` and commas, log-transformed and z-score normalized; outliers beyond ±3 standard deviations removed; 15,842 duplicate listing IDs removed.
   - **Neighborhoods:** missing groups set to "Unknown", rows missing a neighborhood dropped, text standardized, duplicates removed.
   - **Reviews:** loaded in chunks for memory efficiency; rows missing listing or reviewer IDs dropped; placeholder and empty comments filtered; HTML tags removed; invalid or future dates dropped; duplicate review IDs removed.
2. **Feature engineering**
   - **Listings:** days since last review, five price tiers (Budget to Luxury) and four review-activity tiers (Low to Very High).
   - **Reviews:** review year, month and quarter; comment length in words and characters; comment length category (Short to Very Long).
3. **Market visualization**: Price distribution by tier, occupancy by property type, revenue versus occupancy, price and revenue by type, top neighborhoods and booking activity by year.
4. **Sentiment analysis**: Lightweight NLP on about 1.5 million reviews. A term's impact is the change in sentiment when the term is mentioned versus when it is not, which gives a directional read on what drives good and bad stays.

## Final outcomes
- **Host behavior is the biggest lever:** Friendly and responsive hosts dominate positive reviews. Recommended standards are a response time under 15 minutes, a warm and proactive tone, and a standard guest journey (pre-arrival message, clear check-in, mid-stay check, fast issue resolution).
- **Expectation gaps drive negatives:** Location mentions skew slightly negative, so listings should state real walking times and distances instead of vague claims. Air conditioning appears in roughly 70% of reviews, so AC reliability and parking clarity are priority amenity fixes, along with a kitchen checklist.
- **Operational risks:** Cleanliness and location accuracy carry the heaviest negative sentiment. Recommended controls are cleanliness QA with photo proof, AC and temperature standards, a noise policy and a mid-stay check in peak season.
- **Pricing and seasonality:** Prices are right-skewed (mean about $245 versus median about $165). May–September demand supports a roughly 15–20% price premium, and the 35–45% occupancy range at $165–$245 average daily rate is flagged as a sweet spot.
- **Reported impact ranges:** Responsive communication and quality service are associated with 75–85% positive sentiment and a 65–78% revenue uplift, while cleanliness and location-accuracy issues are associated with a 22–35% revenue drag.
- **Measurement plan:** Track first-response time, resolution time, rating uplift, re-book rate, ADR, occupancy and RevPAR, plus drops in cleanliness, comfort, noise, parking and AC complaints. A/B test pricing bundles and the pre-check-in information pack.

These relationships come from observational review data, so treat the impact ranges as associations rather than proven causal effects.

## Future data to add
- **Amenities:** what each listing offers and what guests use or ask for most.
- **Guest behavior:** origin, party size, length of stay and booking lead time, to predict demand.
- **Cancellation patterns:** reasons, timing, policies and fees, to reduce last-minute cancellations.

## Tech stack
Python · pandas · NumPy · data cleaning at scale (chunked loading) · feature engineering · sentiment analysis · data visualization

