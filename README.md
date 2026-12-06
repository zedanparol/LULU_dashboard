# LULU executive dashboard

## Overview, screenshots and guide

*Python · Streamlit · Plotly · Fork of TanishkVerma1's repository*

A retail dashboard for Lulu UAE sales data that turns 2,000 transactions into charts, each followed by a suggested business action.

![LULU executive dashboard](docs/screenshots/lulu.jpg)  
Totals of AED 1.15M revenue, 574 average order, 6,163 units; revenue by department and category; monthly trend.

### What it does

- Shows revenue, average order value, units and repeat-customer rate.
- Breaks revenue down by department, category, city, gender and age group, with a monthly trend.
- Nine filters in the sidebar, such as city, brand, channel and store format.
- Under each chart, a "Business outcome idea" in a yellow box, for example: Electronics is 37.6% of revenue, so focus stock and promotions there.

### How to use it

1. Install the requirements and run `streamlit run app.py` in the v4 folder.
2. Use the filters on the left.
3. Read each chart and its outcome idea.

### Why it helps

- Executives see the action next to the number.
- Seasonality and best sellers guide stock and staffing.

> **Note.** This repository is a fork of an original project by TanishkVerma1 and contains four versions of the dashboard (v1 to v4). Run v4.

