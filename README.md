
# Project Title
# 🌾 Agriculture Data Analysis (AWS + Snowflake + Power BI)

![Power BI](https://img.shields.io/badge/Tool-Power%20BI-F2C811?logo=power-bi&logoColor=white)
![AWS](https://img.shields.io/badge/Cloud-AWS-FF9900?logo=amazon-aws&logoColor=white)
![Snowflake](https://img.shields.io/badge/Data%20Warehouse-Snowflake-29B5E8?logo=snowflake&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)

---

## 📘 Project Overview
This project focuses on analyzing key agricultural parameters — **Rainfall**, **Temperature**, **Yield**, and **Humidity** — across **Year**, **Season**, **Crop**, and **Location** using **Power BI**.  

Data is stored on **AWS**, processed and queried via **Snowflake**, and then visualized in Power BI to uncover insights and trends that can guide agricultural decisions.

This marks **Step 1** of a broader agricultural analytics initiative aimed at optimizing productivity through data-driven insights.

---

## ☁️ Data Architecture

The data pipeline combines **AWS**, **Snowflake**, and **Power BI** for seamless analytics:

!["C:\Users\USER\Downloads\Agriculture_flowchart.png"]

**Workflow:**
1. Data is hosted on **AWS** (e.g., S3/EC2).
2. **Snowflake** connects to AWS for efficient querying and structured data storage.
3. Processed data is exported as **`data_season.csv`**.
4. **Power BI** imports the dataset and generates interactive dashboards for analysis.

---

## 🧩 Objectives
- Analyze **Rainfall**, **Temperature**, **Yield**, and **Humidity** by **Year**, **Season**, **Crop**, and **Location**.
- Identify correlations between **weather patterns** and **crop yield**.
- Build **interactive dashboards** for visualization and exploration.
- Establish a **cloud-integrated data pipeline** for scalable agricultural analytics.

---

## 🗃️ Dataset
**File:** `data_season.csv`  
**Source:** Extracted from **Snowflake** connected to AWS.

**Key Columns:**
- `Year`
- `Season`
- `Crop`
- `Location`
- `Rainfall`
- `Temperature`
- `Yield`
- `Humidity`

---

## 📊 Dashboards & Insights
### 1. 🌦 Rainfall Analysis
- Rainfall by Year, Season, Crop, and Location.  
- Identification of high/low rainfall periods affecting yield.

### 2. 🌡 Temperature Analysis
- Temperature trends by Year and Region.  
- Seasonal temperature effects on agricultural performance.

### 3. 🌾 Yield Analysis
- Crop yield comparison by geography and time.  
- Correlation with Rainfall and Temperature indicators.

### 4. 💧 Humidity Analysis
- Humidity patterns across regions and years.  
- Combined impact with temperature and rainfall on productivity.

---

## 🧠 Tools & Technologies
| Category | Tools Used |
|-----------|-------------|
| Cloud Infrastructure | **AWS (S3, EC2)** |
| Data Warehouse | **Snowflake** |
| Visualization | **Power BI** |
| Data Format | **CSV / Excel (`data_season.csv`)** |

---

## ⚙️ How to Use
1. **Clone or download** this repository.  
2. Open **`Agricultureproject.pbix`** in [Power BI Desktop](https://powerbi.microsoft.com/desktop/).  
3. If prompted, **load the dataset** `data_season.csv`.  
4. Explore the dashboards interactively — use slicers to filter by **year**, **crop**, **season**, or **location**.

---

## 🚀 Future Enhancements
- 🔮 Integrate **real-time weather APIs** for continuous data updates.  
- 🤖 Apply **machine learning models** to forecast crop yield.  
- 🗺️ Enhance **geospatial mapping** using Power BI Maps or ArcGIS.  
- 🔄 Automate **Snowflake → Power BI** refresh pipelines via **AWS Lambda** or **Glue**.

---

## 🪪 License
This project is licensed under the **MIT License** — feel free to use and modify with proper attribution.

---

## 🙌 Acknowledgments
- **AWS** – Cloud infrastructure for data hosting.  
- **Snowflake** – Scalable data warehousing solution.  
- **Power BI** – Visualization and analytics platform.  
- **Open Agricultural Data** sources used for analysis.

---

## 👩‍💻 Author
**K KUSUMA**  
_Data Analyst | Power BI Developer | Cloud & Data Visualization Enthusiast_  
📧 [koparlakusuma@gmail.com]  
🔗 [www.linkedin.com/in/k-kusuma]


