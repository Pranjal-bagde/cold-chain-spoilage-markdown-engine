# Cold-Chain Spoilage & Inventory Markdown Engine

An end-to-end Data Analytics and Data Science project that predicts when fresh food and medical supplies might spoil during transport, and recommends early discounts so stores can sell them before they go to waste.

---

## Why This Project Is Important
Fresh products like dairy, fruits, vegetables, meat and cold-storage medicines must stay within strict temperature limits while traveling from warehouses to stores. 
* **Prevents Financial Loss:** If a delivery truck gets too warm or items sit unsold on store shelves too long, the products spoil and the company loses money.
* **Reduces Waste:** Spotting high-risk batches early helps stores discount items in time so customers buy them instead of throwing them away.
* **Smarter Decisions:** Instead of guessing when to offer discounts, managers get clear, data-backed recommendations on which products need a markdown and how much to discount them.

---

## Project Objectives
1. **Check and Organize Data:** Audit raw shipment, temperature, and sales records for errors and store them neatly in a database.
2. **Measure Risk:** Calculate how many hours each shipment spent outside its safe temperature range and track how fast items are selling in stores.
3. **Predict Spoilage Early:** Use Machine Learning to predict which batches are likely to spoil, and Deep Learning to spot unusual cooling problems in temperature sensors.
4. **Recommend Discounts:** Build an interactive dashboard that tells store managers which items to discount (`15%`, `30%`, or `50%`) to save money and reduce waste.

---

## Tools & Technologies Used
* **Excel:** Used first to check raw data for missing values, errors, and basic profit/discount math.
* **SQL (PostgreSQL):** Used to connect tables (products, shipments, temperature logs, store sales) and calculate total heat exposure and sales speed.
* **Python:** Used for data cleaning, building predictive models, and testing discount rules.
* **Machine Learning:** Used to predict the chance of a batch spoiling based on travel time, temperature spikes, and store sales.
* **Deep Learning / AI:** Used to scan hourly temperature readings and detect early signs of cooling failure.
* **Power BI:** Used to create an easy-to-read dashboard showing money saved, risky delivery routes, and store discount alerts.

---

## How We Will Build It (Step-by-Step)
1. **Setup & Documentation:** Create the GitHub folders and write clear project documentation.
2. **Data Check & Database (Excel & SQL):** Clean the raw records in Excel, set up relational tables in SQL, and calculate key risk metrics.
3. **Analysis & Baseline Model (Python):** Explore what causes spoilage most often and build a simple starting model.
4. **Machine Learning & Deep Learning:** Train models to predict spoilage risk and catch unusual temperature patterns, then check how accurate they are.
5. **Discount Rules:** Create simple rules that suggest the right discount percentage based on spoilage risk and remaining shelf life.
6. **Dashboard & Final Presentation (Power BI):** Build the final interactive dashboard, add screenshots here, and share the completed project.

---

## Folder Structure
* `data/` — Raw and cleaned datasets
* `excel/` — Data check sheets and discount calculations
* `sql/` — Database table setup and SQL queries
* `notebooks/` — Python analysis, Machine Learning, and Deep Learning work
* `powerbi/` — Power BI dashboard file and notes
* `assets/` — Project diagrams and dashboard screenshots