# 🏙️ NYC Airbnb Market Analysis: What Drives Price and Demand?

![Power BI](https://img.shields.io/badge/Power%20BI-Interactive%20Dashboard-F2C811?logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Measures%20%26%20Columns-9A1B25)
![Power Query](https://img.shields.io/badge/Power%20Query-Data%20Cleaning-E04A52)
![Dataset](https://img.shields.io/badge/Data-Kaggle-F2646B)

A **Power BI** project that explores 48,884 Airbnb listings in New York City (2019) and answers one question: **what drives the price of a listing, and what drives demand for it?** The dashboard compares the five boroughs, the three room types and 221 neighbourhoods.

![Dashboard](powerbi/Airbnb_NYC_Market_Analysis_Dashboard.png)

---

## 🎯 Business Question

A host setting a nightly price, or an investor choosing where to buy, needs to know what really moves price and demand. This project finds:

- 📍 How much does location (borough and neighbourhood) change the price?
- 🏠 How much does room type matter?
- 💰 Is the average price a fair picture of the market?
- 🔥 Where is demand highest, and does a higher price reduce it?

---

## 🔑 Key Findings

| # | Finding | Evidence |
|---|---|---|
| 1 | **Location sets the price** | Median nightly price: Manhattan **$150**, Brooklyn $90, Queens $75, Staten Island $75, Bronx $65 |
| 2 | **Two boroughs hold the market** | Manhattan (44.3%) and Brooklyn (41.1%) have **85.4%** of all listings |
| 3 | **Room type matters most** | Entire homes have a median of **$160**, 2.3 times a private room ($70); shared rooms are $45 |
| 4 | **The average is misleading** | Mean **$152.76** against a median of **$106**; only 2.5% of listings cost $500 or more |
| 5 | **Most listings are mid-priced** | 59% of listings cost between $60 and $180 a night |
| 6 | **Demand is not where prices are highest** | Reviews per month: Staten Island 1.58, Queens 1.57, Bronx 1.47, Brooklyn 1.05, Manhattan 0.98 |
| 7 | **Price barely changes review rate** | Correlation between price and reviews per month is **-0.06** |
| 8 | **Short stays are reviewed most** | 1.51 reviews a month for 1 to 2 night minimums, against 0.31 for 30+ nights |
| 9 | **Many listings look inactive** | 35.9% have **0 available days** in the year, and 20.6% have never been reviewed |
| 10 | **Professional hosts matter** | 13.8% of hosts have more than one listing, and they run **33.9%** of all listings |

The most expensive neighbourhood (with at least 100 listings) is **Tribeca** at a median of $295; the cheapest is **Borough Park** at $53.50.

---

## 🧰 Tools and Workflow

| Stage | Tool | What was done |
|---|---|---|
| 1️⃣ Clean | **Power Query** | Data types, free listings removed, blanks in `reviews_per_month` set to 0 |
| 2️⃣ Calculate | **DAX** | Calculated columns (`Price Band`, `Stay Type`, `Stay Order`) and measures (median, average, shares, reviews per month) |
| 3️⃣ Visualise | **Power BI Desktop** | One-page dark red dashboard with 4 slicers, 5 KPI cards and 6 visuals |

---

## 📦 Dataset

- **Source:** New York City Airbnb Open Data, Kaggle (author: Dgomonov)
- **Licence:** CC0 1.0 (public domain), as shown on the Kaggle dataset page
- **Size:** 48,895 rows and 16 columns (`id, name, host_id, host_name, neighbourhood_group, neighbourhood, latitude, longitude, room_type, price, minimum_nights, number_of_reviews, last_review, reviews_per_month, calculated_host_listings_count, availability_365`)
- **Period:** Airbnb listings in New York City in 2019 (the latest review is dated 8 July 2019). Prices are nightly prices in US dollars.

The raw file is not stored in this repository. Download it from the Kaggle dataset page.

---

## 🧹 Data Cleaning

Cleaning was done in **Power Query**.

1. Loaded the CSV using **`QuoteStyle.Csv`**. With the default setting, listing names that contain quotes or line breaks split one listing into two rows, which gave 49,080 rows and 184 errors. With the correct setting the file loads as **48,895 rows with 0 errors**.
2. Set data types: whole numbers for `price`, `minimum_nights`, `number_of_reviews`, `availability_365`; decimals for `reviews_per_month`, `latitude`, `longitude`; date for `last_review`; text for `id` and `host_id`.
3. Removed listings with a **price of $0** (11 rows), because a free listing is not a real price.
4. Replaced blank `reviews_per_month` with **0**, because no reviews means no reviews per month. `last_review` was left blank.

| | Rows |
|---|---|
| Raw data | 48,895 |
| Removed (price of $0) | 11 |
| **Clean data** | **48,884** |

**Price outliers were kept.** Prices run from $10 to $10,000, but rows were not removed. The dashboard uses the **median** as the main price measure, so a few luxury listings cannot distort it, and the average is shown next to it for comparison.

---

## 📉 The Dashboard

Files: [`powerbi/Airbnb_NYC_Market_Analysis.pbix`](powerbi/Airbnb_NYC_Market_Analysis.pbix), [`powerbi/Airbnb_NYC_Market_Analysis_Dashboard.pdf`](powerbi/Airbnb_NYC_Market_Analysis_Dashboard.pdf) and [`powerbi/Airbnb_NYC_Market_Analysis_Dashboard.png`](powerbi/Airbnb_NYC_Market_Analysis_Dashboard.png)

| Section | What it shows |
|---|---|
| **4 slicers** | Borough, room type, price range and minimum stay |
| **5 KPI cards** | Total listings 48,884 · Median price $106 · Average price $152.76 · Total reviews 1,137,628 · Largest market Manhattan (44.3%) |
| **Market size by borough** | Table with data bars: listings and share of the market |
| **Average and median price** | Columns for the average, a line for the median, by borough |
| **Room type mix** | Donut chart: entire home, private room and shared room |
| **Price vs demand** | Scatter chart: each dot is a neighbourhood (reviews per month against median price, sized by listings) |
| **Reviews by minimum stay** | Bar chart of reviews per month for 1-2, 3-6, 7-29 and 30+ night minimums |
| **Key business insights** | Four findings written for a host or investor |

Every slicer filters all visuals, so you can ask questions such as *"What is the median price of a private room in Queens for stays under 3 nights?"*

### 🧮 Key DAX

```dax
Price Band =
SWITCH(TRUE(),
    AB_NYC_2019[price] < 50, "1. Under $50",
    AB_NYC_2019[price] < 100, "2. $50-99",
    AB_NYC_2019[price] < 150, "3. $100-149",
    AB_NYC_2019[price] < 250, "4. $150-249",
    AB_NYC_2019[price] < 500, "5. $250-499",
    "6. $500+")

Stay Type =
SWITCH(TRUE(),
    AB_NYC_2019[minimum_nights] <= 2, "1-2 nights",
    AB_NYC_2019[minimum_nights] <= 6, "3-6 nights",
    AB_NYC_2019[minimum_nights] <= 29, "7-29 nights",
    "30+ nights")

Listings = COUNTROWS(AB_NYC_2019)
Hosts = DISTINCTCOUNT(AB_NYC_2019[host_id])
Median Price = MEDIAN(AB_NYC_2019[price])
Avg Price = AVERAGE(AB_NYC_2019[price])
Total Reviews = SUM(AB_NYC_2019[number_of_reviews])
Reviews per Month = AVERAGE(AB_NYC_2019[reviews_per_month])
Listings Share = DIVIDE([Listings], CALCULATE([Listings], ALLSELECTED(AB_NYC_2019)))
Entire Home Share = DIVIDE(CALCULATE([Listings], AB_NYC_2019[room_type] = "Entire home/apt"), [Listings])
Multi-listing Share = DIVIDE(CALCULATE([Listings], AB_NYC_2019[calculated_host_listings_count] > 1), [Listings])
Listings Bar = IF(ISINSCOPE(AB_NYC_2019[neighbourhood_group]), [Listings])
```

`Stay Type` is sorted by a helper column, `Stay Order`, so "30+ nights" does not appear before "7-29 nights".

---

## 🗂️ Repository Structure

```
powerbi-airbnb-nyc-market-analysis/
├── README.md
└── powerbi/
    ├── Airbnb_NYC_Market_Analysis.pbix
    ├── Airbnb_NYC_Market_Analysis_Dashboard.pdf
    └── Airbnb_NYC_Market_Analysis_Dashboard.png
```

## ▶️ How to Reproduce

1. Download `AB_NYC_2019.csv` from the Kaggle dataset page.
2. In Power BI Desktop, use Get data, Text/CSV, then **Transform data**. In the `Source` step change `QuoteStyle.None` to `QuoteStyle.Csv`.
3. Apply the cleaning steps above, then **Close & Apply**. The data should show 48,884 rows.
4. Add the calculated columns and measures above, or open the `.pbix` directly.

---

## ⚠️ Limitations

- The data covers **one year (2019)**. Prices and demand have changed since, so the results describe 2019, not today.
- **Reviews are a demand signal, not bookings.** The data has no booking records, so reviews per month shows how often guests review, not how often a listing is booked.
- `availability_365` shows how many days a host left open, so 0 can mean a fully booked listing or an inactive one. It is not used as a demand measure.
- Price is the **listed** nightly price, not the price guests actually paid, and it excludes cleaning and service fees.
- Prices are not adjusted for size, number of bedrooms or quality, which the dataset does not include.
- Neighbourhood medians are only shown on the scatter chart. Some small neighbourhoods have very few listings, so their medians are less reliable.
- The correlation of -0.06 is a rank (Spearman) correlation across all listings and shows association, not cause.

---

## 👩‍💻 Author

**Imanathul Reyyan**
BSc Applied Data Analytics, University of Colombo

🔗 [LinkedIn](https://www.linkedin.com/in/imanathul-reyyan) · 🌐 [Portfolio](https://imanathulreyyan.github.io)

*Data: New York City Airbnb Open Data, Dgomonov, Kaggle.*
