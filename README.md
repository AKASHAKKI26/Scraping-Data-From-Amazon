# Scraping-Data-From-Amazon

📌 Project Overview
This project presents a comprehensive analysis of the Amazon laptop marketplace using data collected from 100+ laptop listings.
The objective was to simulate a real-world market intelligence task by extracting structured product data from Amazon and generating actionable business insights through data analysis.

The project demonstrates practical skills in:

Web Scraping
Data Cleaning
Exploratory Data Analysis (EDA)
Market Segmentation
Business Insight Generation

🎯 Objectives

Scrape laptop data from Amazon
Clean and structure raw product data
Analyze pricing trends and market segments
Identify brand positioning strategies
Study RAM, storage, and screen size trends
Examine price vs rating relationships
Generate business recommendations

📂 Dataset Information
The dataset includes the following fields:

Product Title
Brand
Price
Rating
Processor
RAM
Storage (SSD/HDD)
Windows Version
Screen Size
Color
Discount Percentage
Data preprocessing included:
Removing duplicates
Handling missing values
Standardizing price and rating formats
Extracting structured specifications from product titles

🔍 Key Analysis & Insights

💰 Market Segmentation
Budget: Below ₹50,000
Mid-Range: ₹50,000 – ₹80,000
Premium: Above ₹80,000
Mid-range laptops dominate listing volume.

🏷 Brand Performance
Premium brands have higher average pricing.
Value-for-money brands tend to receive higher ratings.
Strong competition exists among mid-tier brands.

🧠 RAM Trends

8GB RAM is the most common configuration.
16GB RAM is increasing, especially in gaming/professional laptops.
4GB RAM models are declining.

💾 Storage Trends

SSD dominates over HDD.
512GB SSD is the most common configuration.
Consumers prefer faster storage solutions.

🖥 Screen Size Distribution

15.6-inch laptops are most common.
14-inch laptops are popular for portability.
Larger screens are typically gaming-focused.

🪟 Windows Version

Windows 11 is the dominant OS.
Windows 10 is gradually being phased out.

⭐ Price vs Rating

Weak positive correlation between price and rating.
Higher price does not always guarantee better customer satisfaction.
Value-for-money products often receive better ratings.

🎯 Discount Strategy

Most laptops offer 10%–25% discounts.
Discounts improve visibility and conversions.

🛠 Technologies Used

Python
Requests
BeautifulSoup
Pandas
Matplotlib
Seaborn
Jupyter Notebook

📊 Business Implications

Mid-range laptops provide maximum market opportunity.
8GB/16GB RAM + SSD aligns with consumer demand.
Competitive pricing and discount strategies significantly influence purchase decisions.
SSD storage is now an industry standard.

🚀 Future Scope

Sentiment analysis on customer reviews
Time-series price trend analysis
Interactive dashboards (Power BI / Tableau / Streamlit)
Multi-platform comparison (Flipkart, etc.)

📁 Project Structure
├── amazon_scraping.ipynb
├── amazon_laptops_raw_data.csv
├── amazon_laptop_cleaned.csv
├── analysis_report.pdf
└── README.md

📌 Conclusion

This project demonstrates how web scraping and data analytics can transform raw e-commerce data into meaningful business intelligence.
The Amazon laptop marketplace is highly competitive, price-sensitive, and increasingly performance-driven, with SSD and higher RAM configurations dominating current trends.
