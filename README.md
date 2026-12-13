# US Public Business Datasets: Free Sample CSVs + Live Exporters

Free sample CSV files and one-click live exporters for US public business records: **Texas TABC bar and restaurant alcohol sales**, **NYC restaurant inspections with phone numbers**, **NY tobacco and vape retailers**, **NY retail food stores with square footage**, and **NY Lottery retailer sales**.

Every sample row was pulled live from the official government open-data source (Socrata APIs) on December 12, 2026. Nothing is made up or edited. When you need the full, fresh list with your own filters (city, ZIP, county, date, sales minimums), run the matching exporter on Apify and download CSV, JSON or Excel.

## Datasets

| Dataset | What you get | Sample (25 rows) | Full live export | Price | Source |
|---|---|---|---|---|---|
| **Texas Bar & Restaurant Alcohol Sales (TABC Mixed Beverage Receipts)** | Monthly liquor, beer, wine and cover-charge receipts per permit, total receipts, business and taxpayer address, county, date the location opened | [CSV](samples/texas-mixed-beverage-sales-sample.csv) | [Run Full Live Export on Apify](https://apify.com/litinup/texas-mixed-beverage-sales) | $5 per 1,000 rows | Texas Comptroller, data.texas.gov |
| **NYC Restaurant Inspections & Grades (with phone numbers + new openings)** | Restaurant name, phone number, cuisine, borough, address, inspection date, grade, score, violation list, lat/long, plus a mode for brand-new permits not yet inspected | [CSV](samples/nyc-restaurant-inspections-sample.csv) | [Run Full Live Export on Apify](https://apify.com/litinup/nyc-restaurant-inspections) | $4 per 1,000 rows | NYC Dept. of Health, data.cityofnewyork.us |
| **NY Tobacco & Vape Retailers (registered dealers)** | Business, legal and DBA name, sells tobacco / sells vape flags, address, lat/long, registration ID, suspension dates, "only new since last run" mode | [CSV](samples/ny-tobacco-vape-retailers-sample.csv) | [Run Full Live Export on Apify](https://apify.com/litinup/ny-tobacco-vape-retailers) | $5 per 1,000 rows | NYS Dept. of Taxation, data.ny.gov |
| **NY Retail Food Stores (with square footage)** | Store and owner name, license number, establishment type, square footage, address, county, lat/long, "only new since last run" mode | [CSV](samples/ny-retail-food-stores-sample.csv) | [Run Full Live Export on Apify](https://apify.com/litinup/ny-retail-food-stores) | $4 per 1,000 rows | NYS Dept. of Agriculture & Markets, data.ny.gov |
| **NY Lottery Retailers & Sales per Store** | Retailer name, ID, business type, address, draw-game sales by game (Powerball, Mega Millions, Lotto, Numbers, Win 4, Take 5, Quick Draw and more), payouts, date range | [CSV](samples/ny-lottery-retailers-sample.csv) | [Run Full Live Export on Apify](https://apify.com/litinup/ny-lottery-retailers) | $5 per 1,000 rows | NYS Gaming Commission, data.ny.gov |

## Preview: Texas bar and restaurant alcohol sales

Top monthly mixed beverage receipts for the period ending 2026-11-30, straight from the sample file:

| Bar / restaurant | City | ZIP | Period end | Total receipts | Liquor | Beer | Wine |
|---|---|---|---|---|---|---|---|
| BILLY BOB'S TEXAS | FORT WORTH | 76164 | 2026-11-30 | $893,620 | $525,407 | $364,081 | $4,132 |
| KIRBY ICE HOUSE WOODLANDS | THE WOODLANDS | 77380 | 2026-11-30 | $684,332 | $428,205 | $235,211 | $20,916 |
| THE SILO | DALLAS | 75207 | 2026-11-30 | $682,781 | $593,989 | $80,647 | $8,145 |
| NICK & SAM'S STEAK & FISH HOUSE | DALLAS | 75201 | 2026-11-30 | $570,308 | $248,614 | $11,483 | $310,211 |
| THE HENRY | DALLAS | 75201 | 2026-11-30 | $498,221 | $381,249 | $18,431 | $98,541 |

[Download the 25-row sample](samples/texas-mixed-beverage-sales-sample.csv) | **[Run Full Live Export on Apify](https://apify.com/litinup/texas-mixed-beverage-sales)**

## Preview: NYC restaurant inspections with phone numbers

Recent DOHMH inspections, one row per inspection, with the restaurant phone number:

| Restaurant | Phone | Cuisine | Borough | Inspected | Grade | Score | Critical violations |
|---|---|---|---|---|---|---|---|
| STARBUCKS | (718) 492-8021 | Coffee/Tea | Brooklyn | 2026-12-10 | A | 7 | 1 |
| BAKU PALACE | (718) 615-4700 | Russian | Brooklyn | 2026-12-09 | A | 7 | 1 |
| FUEL | (718) 743-3333 | American | Brooklyn | 2026-12-09 | A | 9 | 1 |
| CANTEEN | (718) 789-2133 | American | Brooklyn | 2026-12-09 | A | 5 | 0 |
| CALI AJI CON SABOR RESTAURANT | (718) 476-8935 | Latin American | Queens | 2026-12-09 | A | 13 | 1 |

[Download the 25-row sample](samples/nyc-restaurant-inspections-sample.csv) | **[Run Full Live Export on Apify](https://apify.com/litinup/nyc-restaurant-inspections)**

## Who uses this

- **Beverage, food and hospitality distributors:** rank Texas bars by actual monthly liquor, beer and wine sales and call on the biggest accounts first.
- **Sales prospecting:** NYC restaurant lists with phone numbers, cuisine and borough for POS, payroll, delivery, linen, pest control, grease trap and cleaning vendors. The new-openings mode catches restaurants before their first inspection.
- **Territory sizing:** count tobacco/vape shops, grocery and convenience stores (with square footage) or lottery retailers per ZIP or county before you hire reps or plan routes.
- **Commercial vendors:** equipment, signage, ATM, security camera, insurance and payment processing sellers who target convenience stores, delis and bars.
- **Compliance and research:** track health grades, critical violations, dealer suspensions and lottery sales over time.

## Get the full data automatically

**Apify API (one call, CSV back):**

~~~bash
curl -X POST "https://api.apify.com/v2/acts/litinup~texas-mixed-beverage-sales/run-sync-get-dataset-items?format=csv&token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"cities":["AUSTIN"],"periodFrom":"2026-09-01","minTotalReceipts":50000,"maxItems":500}' > austin-bars.csv
~~~

Swap the Actor name (`litinup~nyc-restaurant-inspections`, `litinup~ny-tobacco-vape-retailers`, `litinup~ny-retail-food-stores`, `litinup~ny-lottery-retailers`) and use the input fields shown on each Apify page.

**Make / n8n / Zapier:** use the official Apify app or node, choose "Run an Actor", pick the Actor above, paste your input JSON, then send the dataset rows to Google Sheets, your CRM or email. Set a weekly schedule, and the NY Actors with "only new since last run" will only send records you have not seen yet.

## Sample file notes

- Samples are the first 25 records each exporter returned with default settings on December 12, 2026. Live runs return current data.
- Nested fields (NYC violation lists) are stored as JSON text inside the CSV. NY Lottery per-game sales are flattened into `sales_*Usd` columns.
- All data comes from public government open-data portals. Check each source's terms before reuse.
