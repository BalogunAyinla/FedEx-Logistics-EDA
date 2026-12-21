# FedEx Logistics: Delivery Performance and Cost Analysis

Exploratory data analysis of 10,324 delivery records to find what is linked to late deliveries and logistics costs.

## Quick Links
- **Notebook:** [FedEx_Logistics_EDA.ipynb](https://github.com/BalogunAyinla/FedEx-Logistics-EDA/blob/main/FedEx_Logistics_EDA.ipynb)
- **Open in Google Colab:** [Run the notebook](https://colab.research.google.com/github/BalogunAyinla/FedEx-Logistics-EDA/blob/main/FedEx_Logistics_EDA.ipynb)
- **Dataset:** [SCMS_Delivery_History_Dataset.csv](https://github.com/BalogunAyinla/FedEx-Logistics-EDA/blob/main/SCMS_Delivery_History_Dataset.csv)
- **Video Presentation:** [Watch on Google Drive](https://drive.google.com/file/d/1oACW7S8M8SfobcBhdf5IwOIBqhuilEP_/view?usp=sharing)

## Project Overview
FedEx Logistics ships health products, mainly HIV medicines and test kits, to many countries. This project looks at what is linked to late deliveries, freight cost and insurance cost, and suggests ways to improve delivery reliability and control costs.

## Dataset
- 10,324 records and 33 columns
- Covers purchase orders, vendors, countries, shipment modes, INCO terms, delivery dates, product details, weight, freight cost and insurance

## Tools Used
Python, Pandas, NumPy, Matplotlib, Seaborn, Plotly, Google Colab

## What I Did
1. Explored the data: shape, data types, duplicates and missing values
2. Cleaned the data: filled missing values, converted weight, freight cost and dates, and created new columns (delay days, delivery status, planning time, delivery year)
3. Built 20 charts, from single variables to pairs and combinations
4. Answered the project questions and wrote recommendations

## Key Findings
- 88.5% of deliveries were on time or early, and 11.5% were late
- Orders from regional distribution centres were late 17.2% of the time, against 5.3% for direct drop
- Ocean (17.5%) and truck (16.1%) shipments were late more often than air (9.6%)
- Burundi, Congo DRC and Mozambique had the highest delay rates among countries with at least 50 records
- Longer planning time did not mean fewer delays
- Air Charter had the highest typical freight cost
- Insurance cost is very strongly linked to order value and moderately linked to weight
- Delays peaked at about 24% in 2011 and were about 12% in 2015

## Recommendations
- Review the regional distribution centre process
- Focus on high-delay countries and routes
- Allow extra time for ocean and truck shipments
- Follow up on orders while they wait, not only at the due date
- Use Air Charter only when urgency justifies the cost
- Budget insurance mainly from order value
- Record weight, freight cost and dates consistently

## Limitations
- Almost all records were managed by one team (PMO - US), so teams could not be compared fairly
- Weight, freight cost and purchase order dates are missing for many rows, so some charts use only part of the data
- Results show links between factors, not proven causes

## How to Run
1. Click the "Open in Google Colab" link above
2. Upload `SCMS_Delivery_History_Dataset.csv` to the Colab files panel
3. Select Runtime, then Run all

## Author
Balogun  Abdulateef Ayinla
