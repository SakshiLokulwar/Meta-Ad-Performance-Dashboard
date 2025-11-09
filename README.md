# 📊 Meta Ad Performance Analysis 

This Power BI dashboard analyzes advertising campaign performance across **Facebook** and **Instagram (Meta Ads)**.  
It provides actionable insights into **reach**, **engagement**, **conversion funnel**, and **budget utilization** — helping optimize ad spend and improve ROI.

---

## 🎯 Business Objective
The goal of this project is to enable the marketing team to:
- Identify the **most effective platform** (Facebook vs Instagram)
- Measure and improve **campaign ROI**
- Understand **audience engagement** and **conversion behavior**
- Optimize **budget allocation** across ad types and geographies

---

## 📈 Scope
- **In Scope:** Paid campaigns from Facebook & Instagram
- **Out of Scope:** Messenger, Audience Network, and organic engagement

---

## 🧩 Data Model Overview

| Table Name | Description | Key Purpose |
|-------------|-------------|--------------|
| **ad_events** | Stores event-level ad interactions (impressions, clicks, purchases) | Foundation for all KPIs |
| **ads** | Ad-level details (type, platform, target audience) | Creative-level performance |
| **campaigns** | Campaign metadata (budget, duration) | Cost, pacing, ROI analysis |
| **users** | User demographics & interests | Audience segmentation |

### **Data Model Schema**
**Fact Table:** `ad_events`  
**Dimension Tables:** `ads`, `campaigns`, `users`  
🟢 **Star Schema** designed for performance optimization in Power BI.

---

## 📊 KPIs and Metrics

| KPI | Definition | Formula | Purpose |
|------|-------------|----------|----------|
| **Impressions** | Times ads were displayed | Count of Impression | Reach |
| **Clicks** | User clicks on ads | Count of Click | Engagement intent |
| **CTR (Click Through Rate)** | % of impressions leading to clicks | (Clicks ÷ Impressions) × 100 | Ad effectiveness |
| **Engagement Rate** | % of impressions that resulted in engagement | (Engagements ÷ Impressions) × 100 | Overall appeal |
| **Conversion Rate** | % of clicks leading to purchases | (Purchases ÷ Clicks) × 100 | Funnel efficiency |
| **Purchase Rate** | % of impressions leading to purchases | (Purchases ÷ Impressions) × 100 | Conversion from reach |
| **Total Budget** | Total ad spend | SUM(total_budget) | Cost analysis |
| **Avg Budget per Campaign** | Budget ÷ Campaign Count | | Budget distribution |

---

## 📊 Dashboard Visuals

| Chart | Description | Purpose |
|--------|--------------|----------|
| **Donut Chart (Target Gender)** | Engagement by gender | Identify top-engaging gender |
| **Bar Chart (Age Group)** | Engagement by age group | Identify responsive age segments |
| **Map Visualization** | Engagement by country | Discover top-performing regions |
| **Calendar Heatmap** | Monthly activity trend | Identify peak ad months |
| **Stacked Column (Weekly Trend)** | Weekly engagement by ad type | Compare campaign performance |
| **Area Chart (Hourly Trend)** | Activity by hour of day | Find best engagement hours |
| **Matrix (Ad Type vs Platform)** | Cross-analysis of ad type & platform | Compare performance side-by-side |

---

## 📉 Key Insights

### 🔹 KPI Highlights
- **Impressions:** 216K | **Clicks:** 25.4K | **CTR:** 11.76%  
- **Engagement Rate:** 13.56% | **Purchases:** 1.3K  
- **Total Budget:** $2.5M | **Avg Budget/Campaign:** $50.7K  

**Insight:**  
Ads are performing strongly in **visibility** and **engagement**, but **purchase efficiency is low**, indicating the need for better landing pages or retargeting strategies.

---

### 🔹 Audience Insights
- **Gender:** Females (43%) engage more than males (22%).  
  → Tailor creatives toward female audiences.
- **Age:** Highest engagement in **20–30 age group**.  
  → Focus on young adult segments.

---

### 🔹 Geography Insights
- **Top countries:** 🇮🇳 India, 🇺🇸 US, 🇧🇷 Brazil, 🇩🇪 Germany, 🇬🇧 UK  
  → Prioritize campaigns in India & US for scale, Germany & UK for higher-value conversions.

---

### 🔹 Time-based Trends
- **Peak engagement:** Afternoon & evening hours (15:00–20:00)  
- **Weekly trend:** Steady engagement, no sharp drop-offs  
  → Ads consistently maintain attention.

---

### 🔹 Ad Type Performance
| Ad Type | CTR | Conversion Rate | Engagement Rate |
|----------|-----|----------------|----------------|
| **Video** | 11.9% | 5.2% | 13.7% |
| **Stories** | 11.8% | 5.2% | 13.6% |
| **Image** | 11.7% | 4.9% | 13.5% |
| **Carousel** | 11.7% | 5.1% | 13.4% |

**Recommendation:**  
Shift budget to **Video** and **Story** ads for higher ROI.

---

## 🧠 Final Recommendations
1. **Improve conversion funnel** — optimize landing pages & retargeting.
2. **Focus audience** — Females aged 18–30 in India & Brazil.
3. **Best ad types** — Video > Stories > Image > Carousel.
4. **Ad scheduling** — Run ads during afternoons & evenings.
5. **Budget allocation** — Increase spend in high-performing geographies and formats.

---

## 🛠️ Tools & Technologies Used
- **Power BI Desktop**
- **Excel** (data source)
- **Power Query**
- **DAX (Data Analysis Expressions)**
- **Data Modelling (Star Schema)**

---

## 🚀 How to Use This Dashboard
1. Download the `.pbix` file from this repository.
2. Open it in **Power BI Desktop**.
3. Explore visuals using slicers (Platform, Ad Type, Country, etc.).
4. Review KPI cards, charts, and trends interactively.

---

## 👩‍💻 Author
**Sakshi Lokulwar**  
📧 [sakshilokulwar@gmail.com](mailto:sakshilokulwar@gmail.com)  
🌐 [LinkedIn](https://www.linkedin.com/in/sakshi-lokulwar-82ba7a255/)  
💼 GitHub: [github.com/sakshilokulwar](https://github.com/SakshiLokulwar/)

---

⭐ *If you find this project useful, give it a star on GitHub!*
