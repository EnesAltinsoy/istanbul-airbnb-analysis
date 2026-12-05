# Istanbul Airbnb Market Analysis

**Short-Term Rental Market in Istanbul: What Drives Price, Location and Host Profile?**

A data analytics project that cleans, analyses and visualises 27,232 Airbnb listings in Istanbul to explain what moves the nightly price, where listings concentrate, and how hosts and demand differ across the city.

**Team:** Enes Altınsoy · Rahman Kaya

**Tools:** Python (pandas, NumPy, matplotlib) in Jupyter notebooks · Power BI Desktop

## Dashboard

The Power BI dashboard has four pages: **Overview**, **Price**, **Hosts** and **Demand**.

- Power BI file: [`dashboard/istanbul_airbnb_dashboard_GUNCEL_V2.pbix`](dashboard/istanbul_airbnb_dashboard_GUNCEL_V2.pbix) (download and open with Power BI Desktop)
- PDF export of all four pages: [`dashboard/istanbul_airbnb_dashboard.pdf`](dashboard/istanbul_airbnb_dashboard.pdf)

*Publish to web is disabled by our university's Power BI administrator, so the dashboard is shared here as a .pbix file, a PDF export and screenshots, and shown live during the presentation.*

### Overview: where are the listings?
![Overview](dashboard/page1_overview.png)

### Price: what drives the price? (Q1, Q2, Q3)
![Price](dashboard/page2_price.png)

### Hosts: who are the hosts? (Q4)
![Hosts](dashboard/page3_hosts.png)

### Demand: when do guests come? (Q5)
![Demand](dashboard/page4_demand.png)

## Dataset

| File | Content | Size |
|---|---|---|
| `data/raw/listings.csv.gz` | Detailed listings: price, location, room type, amenities, host, ratings | 27,232 rows × 90 columns |
| `data/raw/reviews.csv` | One row per review (listing id, date), May 2011 – Sep 2026 | 624,804 rows |
| `data/raw/neighbourhoods.geojson` | District boundaries of Istanbul | 39 districts |

**Source:** [Inside Airbnb](https://insideairbnb.com/get-the-data/), Istanbul, Marmara, Turkey — snapshot of 25 September 2026.
**Licence:** [Creative Commons Attribution 4.0](http://creativecommons.org/licenses/by/4.0/). Data © Inside Airbnb.

## Research questions and answers

| # | Question | Answer |
|---|---|---|
| Q1 | Which districts have the most listings and the highest prices? | Beyoglu, Fatih and Sisli hold 56% of listings. Per guest, **Adalar (2,500 TL)** and **Uskudar (2,039 TL)** are the most expensive; Beylikduzu leads per night only because its listings are large houses. Both sides of the city have similar prices. |
| Q2 | How do room type and capacity affect the price? | Capacity is the strongest driver (Spearman 0.56): the median rises from 2,229 TL for one guest to over 10,000 TL for eight or more. Entire homes cost about 57% more than private rooms. Distance to the centre has almost no effect (0.11). |
| Q3 | Does a sea or Bosphorus view increase the price? | Yes: about **+30%** for comparable listings (matched comparison +33%, regression +30%, 95% CI +27% to +34%). The raw gap of +53% is inflated by size and location. A city-skyline view adds nothing. |
| Q4 | Do superhosts charge more or get better ratings? | Both: median 5,462 vs. 4,000 TL and rating 4.82 vs. 4.47. Part of the price gap comes from superhosts renting more entire homes (86% vs. 65%). |
| Q5 | When is demand highest? | **August to October** (October 1.24× an average month); February is the quietest (0.67×). Reviews grew 8.4× from 2019 to 2025. |

## Data cleaning (`notebooks/02_cleaning_transformation.ipynb`)

| Step | Result |
|---|---|
| 1. Drop empty and unused columns | 90 → 49 columns |
| 2. Fix data types | price ("$4,736.32" → 4736, currency is TL), bathrooms, yes/no fields, dates |
| 3. Label short-term vs. monthly | 10,176 monthly listings (28+ nights) analysed separately |
| 4. Listings without a price | 2,679 kept, excluded from price statistics |
| 5. Price outliers (1st–99th percentile per segment) | 494 prices removed |
| 6. New variables | 23 columns (side, distance to centre, price per guest, host type, view flags…) |

No listing was deleted. Price statistics use the **16,178 short-term listings with a valid price** (median 4,479 TL per night, 1,378 TL per guest).

## Repository structure

```
istanbul-airbnb-analysis/
├── data/
│   ├── raw/                 original Inside Airbnb files (unchanged)
│   └── processed/           clean listings, monthly demand, seasonality index, cleaning log
├── notebooks/
│   ├── 01_data_overview.ipynb             Part 1 – getting to know the data
│   ├── 02_cleaning_transformation.ipynb   Part 2 – cleaning, new variables, Q1, Q2, Q4
│   └── 03_analysis_findings.ipynb         Part 3 – Q3, Q5 and summary of all answers
├── dashboard/               Power BI file, PDF export and screenshots
├── reports/
│   └── figures/             charts exported from the notebooks
├── requirements.txt
└── README.md
```

## How to run

```bash
pip install -r requirements.txt
jupyter notebook notebooks/
```

Run the notebooks in order. Each notebook reads from `data/` and writes its charts to `reports/figures/`. The notebooks are saved with their outputs, so they can also be read on GitHub without running them.

## Limitations

- Prices are listing (asking) prices, not prices actually paid.
- Reviews are a proxy for demand; not every guest writes a review.
- The view flag depends on hosts listing the amenity or mentioning the Bosphorus in the title.
- The data is a single snapshot (September 2026).
