<img src="gett_logo.png" width="140" alt="Gett logo">

# Why Do Orders Fail? A Look at Failed Orders at Gett (UK)

When a customer opens the app and asks for a ride, most of the time it just works. This project is about the times it doesn't. I wanted to understand why orders fail, when it happens, and where the operations team could step in to win some of that demand back.

The short answer: **the trouble starts before a driver is ever matched.** The trip itself is rarely what goes wrong.

## What I found

- **Matching is the bottleneck.** Of 10,716 failed orders, 68% were cancelled by the customer and 32% were rejected by the system. But about 74% of all failures happened before any driver was assigned.
- **People don't wait long when nothing is happening.** With no driver matched, the median customer cancels after about 85 seconds. Once a driver is on the way, they hang on longer (median 110 seconds).
- **Two different problems at two different times.** Failures peak at 08:00 and again between 21:00 and midnight. At night, the share of system rejections climbs from 27.6% to 38.1%, which points to thinner driver supply.
- **Some orders never got a chance.** 3,106 failed orders (29%) never received a single driver offer. And rejected orders that did get offers were shown to around 5 drivers each, with nobody accepting.

From this I put together six practical recommendations, like aiming for a confirmed match within about 90 seconds and testing a night-shift incentive. They are all in the results PDF.

## What's in this repo

| File | What it is |
|---|---|
| `Insights_Failed_Orders_notebook.ipynb` | The full analysis: data audit, cleaning, charts and findings |
| `Failed_Orders_Results_and_Recommendations.pdf` | A short summary of the results, charts and recommendations |
| `<your-report-name>.pdf` | The full written report |
| `data_orders.csv` | Failed orders (10,716 rows) |
| `data_offers.csv` | Driver offer log (334,363 rows covering 97,967 orders) |

## How to run it

1. Download the repo into one folder.
2. Install the libraries: `pip install pandas matplotlib seaborn jupyter`
3. Open the notebook in Jupyter and run the cells from top to bottom.

The notebook reads the CSV files by name, so keep them next to it.

## What this data can and can't tell us

I'd rather be upfront about the limits:

- The orders file only contains **failed** orders, so I couldn't measure a true failure rate. The 7.8% figure (about 10.6% if you count orders that were never dispatched) is an estimate based on the overlap with the dispatch log.
- There are times of day but no dates, so no weekday vs. weekend comparison and no seasonality.
- Busy hours naturally have more failures. Without total orders per hour, I can say when failures are most *numerous*, not when they are most *likely*.
- There's no driver-level or pickup-location data, so the recommendations are well-supported ideas to test, not guaranteed fixes.

## Tools

Python, pandas, matplotlib, seaborn, Jupyter.

## About me

I'm Youssef, an electrical engineer working in aircraft maintenance, and I've been building my data analysis skills on the side. I'd love to hear what you think.
