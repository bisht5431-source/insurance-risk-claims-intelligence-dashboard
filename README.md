# 🛡️ Insurance Risk & Claims Intelligence Dashboard

<p align="center">
  <img src="https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black"/>
  <img src="https://img.shields.io/badge/DAX-0078D4?style=for-the-badge&logo=microsoft&logoColor=white"/>
  <img src="https://img.shields.io/badge/Data%20Analytics-FF6B35?style=for-the-badge&logo=databricks&logoColor=white"/>
  <img src="https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge"/>
</p>

<p align="center">
  <b>An end-to-end Power BI dashboard analyzing insurance claim patterns, risk exposure, and policyholder demographics across 37,500+ policies worth $187.8M in total claims.</b>
</p>

---

## 👤 About the Author

| | |
|---|---|
| **Name** | Manish |
| **Role** | Data Analyst Intern @ Intellipaat Software Solutions |
| **Location** | Delhi, India 🇮🇳 |
| **Education** | Advanced Data Analytics — IIT Roorkee (Certified) |
| **Experience** | ~6 Years Cross-Sector Data Experience |
| **Core Skills** | SQL (PostgreSQL) · Power BI & DAX · Python (pandas) · Excel · MIS Reporting |

---

## 📊 Dashboard Preview

<img width="1305" height="728" alt="Screenshot 2026-06-22 133330" src="https://github.com/user-attachments/assets/3f73f7f2-a580-416e-aef3-2d5eac2acc3b" />


> *Built entirely in Power BI with a custom dark-brown theme for enhanced visual contrast and professional presentation.*

---

## 🎯 Project Overview

This dashboard provides a comprehensive view of insurance risk and claims data, enabling stakeholders to identify high-risk segments, monitor claim distribution across demographics, and make data-driven underwriting decisions.

### Problem Statement
Insurance companies deal with large volumes of claims spread across diverse policyholder demographics, vehicle types, and geographic zones. Without a centralized visual tool, identifying trends, outliers, and risk segments is time-consuming and error-prone.

### Solution
A single-page, interactive Power BI dashboard that consolidates all key insurance KPIs and claim breakdowns, with a dynamic **Select Measure** slicer for flexible metric switching.

---

## 📌 Key KPIs at a Glance

| Metric | Value |
|--------|-------|
| 📋 Total Policies | **37,542** |
| 💰 Total Claim Amount | **$187.8M** |
| 📉 Average Claim Amount | **$5.0K** |
| 🔄 Average Claim Frequency | **0.5** |
| 👨 Male Policyholders | **18.7K** |
| 👩 Female Policyholders | **18.8K** |

---

## 📈 Visuals & Insights Breakdown

### 1. 🚗 Total Claim Amount by Car Use
- **Private use** dominates at **$150.4M (80.1%)** of all claims
- **Commercial use** accounts for **$37.4M (19.9%)**
- **Insight:** Private-use vehicles are the primary risk segment

---

### 2. 🏎️ Total Claim Amount by Car Make
Top claiming car brands:

| Rank | Brand | Claim Amount |
|------|-------|-------------|
| 1 | Ford | $17M |
| 2 | Chevrolet | $15M |
| 3 | Dodge | $9M |
| 4 | Toyota | $9M |
| 5 | GMC | $9M |
| 6–11 | Mitsubishi, Mazda, Pontiac, Mercedes-Benz, Volkswagen, Nissan | $6M–$7M |

- **Insight:** American-made vehicles (Ford, Chevrolet, GMC) carry the highest claim burden

---

### 3. 🗺️ Total Claim Amount by Coverage Zone
Claims are almost evenly distributed across all 5 zones — each contributing ~20%:

| Zone | Amount | Share |
|------|--------|-------|
| Urban | $38M | 20% |
| Suburban | $37M | 20% |
| Rural | $37M | 20% |
| Highly Urban | $37M | 20% |
| Highly Rural | $37M | 20% |

- **Insight:** No single zone dominates, suggesting risk is geographically distributed

---

### 4. 👶👴 Total Claim Amount by Age Group

| Age Group | Claim Amount |
|-----------|-------------|
| 15–25 | $17M |
| 26–35 | $35M |
| 36–45 | $35M |
| 46–55 | $36M |
| 56–65 | $35M |
| 66–75 | $29M |

- **Insight:** Middle-aged groups (36–55) contribute the highest claims; young drivers (15–25) surprisingly low, possibly due to fewer policies in that bracket

---

### 5. 💍 Total Claim Amount by Marital Status

| Status | Amount | Share |
|--------|--------|-------|
| Single | $96M | 51% |
| Married | $51M | 27% |
| Divorced | $26M | 14% |
| Separated | $15M | 8% |

- **Insight:** Single policyholders drive more than half of total claims — a significant underwriting risk factor

---

### 6. 👦 Total Claim Amount by Kids Driving
- **0 kids driving:** $134M — vast majority of claims
- **1 kid driving:** $34M
- **2 kids driving:** $16M
- **3 kids driving:** Minimal

- **Insight:** Households with no additional young drivers generate the bulk of claims, while multi-driver households see lower average claims — possibly due to safer shared vehicle usage

---

## 🛠️ Tools & Technologies Used

| Tool | Purpose |
|------|---------|
| **Power BI Desktop** | Dashboard design, data modeling, and report publishing |
| **DAX (Data Analysis Expressions)** | KPI measures, dynamic titles, conditional formatting |
| **Power Query (M Language)** | Data transformation and cleaning |
| **Excel / CSV** | Source data preparation |

---

## 🧮 Key DAX Measures Used

```dax
-- Total Claim Amount
Total Claim Amount = SUM(Insurance[claim_amount])

-- Average Claim Amount
Avg Claim Amount = AVERAGE(Insurance[claim_amount])

-- Average Claim Frequency
Avg Claim Frequency = AVERAGE(Insurance[claim_freq])

-- Total Policies Count
Total Policies = COUNTROWS(Insurance)

-- Dynamic Measure Switch (Select Measure Slicer)
Selected Measure =
SWITCH(
    SELECTEDVALUE(MeasureTable[Measure]),
    "Total Claim Amount", [Total Claim Amount],
    "Average Claim Amount", [Avg Claim Amount],
    "Average Claim Frequency", [Avg Claim Frequency],
    [Total Claim Amount]
)
```

---

## 📂 Project Structure

```
insurance-risk-claims-intelligence-dashboard/
│
├── 📁 data/
│   └── insurance_claims_data.csv        # Source dataset
│
├── 📁 pbix/
│   └── Insurance_Risk_Dashboard.pbix    # Power BI project file
│
├── 📁 screenshots/
│   └── dashboard_preview.png            # Dashboard screenshot
│
├── 📄 README.md                         # Project documentation
└── 📄 LICENSE                           # License file
```

---

## 🚀 How to Use This Dashboard

1. **Clone the repository**
   ```bash
   git clone https://github.com/your-username/insurance-risk-claims-intelligence-dashboard.git
   ```

2. **Open the `.pbix` file** in Power BI Desktop (free download from Microsoft)

3. **Connect your data source** — replace the sample CSV with your actual insurance dataset

4. **Use the slicer** (`Select Measure`) in the top-right to toggle between Total Claim Amount, Average Claim Amount, and Average Claim Frequency across all visuals

5. **Filter interactively** by clicking on any chart element — all visuals cross-filter each other

---

## 📖 Dataset Description

> ⚠️ The dataset used in this project is for educational and portfolio purposes only. No real policyholder data is used.

| Column | Description |
|--------|-------------|
| `policy_id` | Unique identifier for each insurance policy |
| `claim_amount` | Total claim filed by the policyholder |
| `claim_freq` | Frequency of claims made |
| `car_use` | Whether the car is used privately or commercially |
| `car_make` | Brand/manufacturer of the vehicle |
| `coverage_zone` | Geographic coverage zone |
| `age_group` | Age bracket of the policyholder |
| `marital_status` | Marital status of the policyholder |
| `kids_driving` | Number of children with driving access |
| `gender` | Gender of the policyholder |

---

## 💡 Business Impact & Recommendations

Based on the dashboard insights:

1. **Target single policyholders** for premium risk reviews — they account for 51% of all claims
2. **Ford and Chevrolet** owners should be flagged for higher premium brackets
3. **Private-use vehicles** need stronger monitoring, contributing 80% of claims
4. **Age group 46–55** shows the highest claim amounts — adjust risk scoring accordingly
5. **Geographic risk is uniform** — location-based pricing strategies may need revision

---

## 🤝 Connect With Me

<p>
  <a href="https://linkedin.com/in/your-linkedin-id">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/>
  </a>
  <a href="https://github.com/your-github-username">
    <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white"/>
  </a>
  <a href="mailto:your-email@gmail.com">
    <img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white"/>
  </a>
</p>

---

## 📃 License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

---

<p align="center">
  ⭐ <b>If you found this project helpful, please give it a star!</b> ⭐<br/>
  Made with ❤️ by <b>Manish</b> | Delhi, India 🇮🇳
</p>
