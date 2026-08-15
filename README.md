# 🌡️ Scalable Analysis of India's Historical Temperature Dataset

## Climate Analytics & Visualization Using PySpark

A Big Data Analytics mini project focused on analyzing **India's historical annual and seasonal mean temperature data** using **PySpark and Python-based visualization techniques**.

The project explores long-term temperature trends, seasonal variations, temperature extremes, correlations between seasons, and potential climate-related insights that can support environmental monitoring and data-driven policy decisions.

---

## 📌 Project Overview

Climate datasets contain large amounts of historical and time-series information that can be difficult to process efficiently using traditional data-processing approaches.

This project demonstrates how **Apache Spark / PySpark** can be used to process and analyze historical Indian temperature data through a scalable analytics workflow.

The analysis focuses on:

* 📈 Long-term temperature trends
* 🌡️ Annual mean temperature changes
* 🍂 Seasonal temperature variations
* 🔥 Detection of extreme temperature years
* 🔗 Correlation between seasonal temperature patterns
* 📊 Statistical analysis
* 📉 Data visualization
* 🌍 Climate monitoring and policy insights

The dataset contains annual and seasonal mean temperatures, including **JAN-FEB, MAR-MAY, JUN-SEP, and OCT-DEC** periods.

---

## 🎯 Objectives

The main objectives of this project are:

1. Analyze India's historical temperature patterns.
2. Identify long-term warming trends.
3. Compare temperature behavior across different seasons.
4. Identify unusually warm or cool years.
5. Analyze relationships between seasonal temperature variables.
6. Visualize climate trends using multiple chart types.
7. Demonstrate scalable data processing using PySpark.
8. Generate insights that can support environmental monitoring and policy planning.

---

## 📊 Dataset

### Dataset: Indian Historical Temperature Data

The dataset contains historical temperature information for India.

### Main Columns

| Column    | Description                       |
| --------- | --------------------------------- |
| `YEAR`    | Year of observation               |
| `ANNUAL`  | Annual mean temperature           |
| `JAN-FEB` | January–February mean temperature |
| `MAR-MAY` | March–May mean temperature        |
| `JUN-SEP` | June–September mean temperature   |
| `OCT-DEC` | October–December mean temperature |

The dataset is numerical in nature and is suitable for time-series analysis, statistical analysis, and visualization.

---

## 🧹 Data Cleaning & Preparation

The preprocessing stage focuses on ensuring that the dataset is suitable for analysis.

The workflow includes:

* Handling null values
* Removing duplicate records
* Identifying trailing empty rows
* Verifying data types
* Preparing numerical temperature columns
* Preparing the `YEAR` column for time-series analysis

The report specifically identifies `YEAR` and the seasonal temperature fields as numerical columns suitable for statistical and time-series analysis.

---

## ⚡ Why PySpark?

PySpark is used to demonstrate a scalable approach to processing large climate datasets.

The project uses Spark-based analytics to process historical climate information and demonstrates how the workflow could be extended to much larger environmental datasets.

According to the analysis, Spark-based processing can support scalable and near-real-time environmental monitoring.

---

## 🔬 Analytical Methods

### 1. Descriptive Statistics

Summary statistics are calculated for annual and seasonal temperature values, including:

* Mean
* Minimum
* Maximum
* Standard deviation
* Count

These statistics help understand the central tendency and variability of the temperature dataset.

---

### 2. Time-Series Analysis

Annual mean temperatures are analyzed across years to identify long-term temperature patterns.

A line plot is used to visualize the progression of annual mean temperature and identify potential warming trends.

---

### 3. Seasonal Analysis

The project compares temperature patterns across four seasonal periods:

```text
JAN-FEB
MAR-MAY
JUN-SEP
OCT-DEC
```

This allows the analysis to identify which seasons contribute significantly to annual temperature patterns and which demonstrate greater variability.

---

### 4. Correlation Analysis

Correlation analysis is performed between seasonal temperature fields.

For example:

```text
MAR-MAY  ↔  JUN-SEP
```

This helps identify relationships between pre-monsoon and monsoon temperature patterns.

---

### 5. Outlier Detection

The project identifies unusually warm or cool years and seasonal temperature extremes.

Examples highlighted in the report include:

* 2016
* 2010
* 2009

These years showed exceptionally high temperatures and were identified as candidates for further climate analysis.

---

# 📈 Data Visualizations

The project contains multiple visualization techniques for exploring the dataset.

## Line Plot

Used to analyze annual mean temperature over time and identify long-term warming trends.

## Bar Chart

Used to compare temperature values across different periods/seasons.

## Area Chart

Used to visualize changes in seasonal contributions to annual temperature over time.

## Scatter / Bubble Plot

Used to identify extreme observations and potential temperature outliers.

## Pie Chart

Used to visualize the distribution of annual temperature values.

## Box Plot

Used to analyze the distribution and variability of temperature values.

## Violin Plot

Used to visualize temperature distributions and variations across the dataset.

## Heatmap

Used for correlation analysis between annual and seasonal temperature variables.

---

## 🔄 Project Workflow

```text
Historical Temperature Dataset
            │
            ▼
      Data Loading
            │
            ▼
       Data Cleaning
            │
            ▼
      Data Preparation
            │
            ▼
       PySpark Processing
            │
            ▼
    Statistical Analysis
            │
      ┌─────┼─────┐
      ▼     ▼     ▼
   Trends  Seasonal  Correlation
      │     Analysis    Analysis
      │       │          │
      └───────┼──────────┘
              ▼
       Outlier Detection
              │
              ▼
       Data Visualization
              │
              ▼
        Climate Insights
              │
              ▼
     Policy Recommendations
```

---

## 🔎 Key Findings

The analysis identified several important patterns.

### 🌡️ Warming Trends

Strong warming trends were observed over the studied period, particularly in annual and selected seasonal mean temperatures.

### 🔥 Temperature Extremes

Several years, including **2016, 2010, and 2009**, were highlighted as exceptionally warm years requiring further climate investigation.

### 🍂 Seasonal Contribution

The analysis identifies which seasons contribute significantly to annual temperature and which seasons exhibit higher temperature variability.

### 🔗 Seasonal Relationships

Relationships between seasonal indicators, such as **MAR-MAY and JUN-SEP**, provide opportunities for further analysis of heatwaves and water-resource management.

---

## 💡 Applications

This project can be extended to several real-world applications:

* Climate change monitoring
* Heatwave detection
* Environmental monitoring
* Agricultural planning
* Water resource management
* Climate-risk assessment
* Government policy planning
* Meteorological analytics
* Long-term climate forecasting

The report recommends using observed temperature trends to support agricultural and water-resource planning and to improve heatwave monitoring.

---

## 🏛️ Policy Recommendations

Based on the analysis, the project proposes:

### Targeted Policy Interventions

Develop heat action plans focused on vulnerable regions during years of extreme temperatures.

### Resource Allocation

Use historical temperature trends to support planning for agriculture and water resources.

### Strategic Monitoring

Deploy dashboards for continuous temperature monitoring and rapid identification of potential heatwave periods.

### Data Quality Improvement

Standardize data-cleaning and integration processes so additional climate variables such as humidity can be incorporated.

### Data-Driven Decision Making

Use automated climate analytics to support meteorological and environmental policy decisions.

---

## 🛠️ Technologies Used

### Big Data

* Apache Spark
* PySpark

### Programming

* Python

### Data Analytics

* PySpark DataFrame
* Statistical Analysis
* Correlation Analysis
* Time-Series Analysis

### Visualization

* Matplotlib
* Seaborn
* Line Charts
* Bar Charts
* Area Charts
* Scatter/Bubble Plots
* Pie Charts
* Box Plots
* Violin Plots
* Heatmaps

### Development Environment

* Jupyter Notebook

---

## 📂 Project Structure

```text
Climate-Analytics-PySpark/
│
├── ClimateAnalytics.ipynb
├── TEMP_ANNUAL_SEASONAL_MEAN.csv
├── ClimateReport.pdf
│
├── visualizations/
│   ├── line_plot
│   ├── bar_chart
│   ├── area_chart
│   ├── scatter_plot
│   ├── box_plot
│   ├── violin_plot
│   └── heatmap
│
└── README.md
```

> Update the filenames above if your actual GitHub repository uses different notebook or dataset names.

---

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/climate-analytics-pyspark.git

cd climate-analytics-pyspark
```

### 2. Install Dependencies

Install the required Python libraries:

```bash
pip install pyspark pandas numpy matplotlib seaborn jupyter
```

### 3. Start Jupyter Notebook

```bash
jupyter notebook
```

Open:

```text
ClimateAnalytics.ipynb
```

### 4. Load the Dataset

Place the historical temperature CSV file in the project directory and update the dataset path in the notebook if necessary.

---

## 📊 Example Analysis Questions

The project can be used to answer questions such as:

* How has India's annual mean temperature changed over time?
* Which seasons have the highest average temperatures?
* Which seasons show the greatest variability?
* Which years experienced extreme temperatures?
* How strongly are different seasons correlated?
* Which seasonal periods contribute most to annual temperature?
* How can historical climate trends support policy planning?

---

## 🔮 Future Enhancements

Possible improvements include:

* Interactive dashboards using Power BI or Tableau
* Real-time climate data ingestion
* Integration of humidity and rainfall datasets
* Integration of atmospheric pressure data
* Regional/state-level temperature analysis
* Machine learning-based temperature forecasting
* Heatwave prediction
* Cloud-based Spark processing
* Automated climate monitoring pipelines
* Integration with weather APIs

The research paper specifically suggests extending the workflow to other climate variables such as precipitation and pressure.

---

## 📌 Conclusion

This project demonstrates how **PySpark and Python visualization techniques** can transform historical Indian temperature data into meaningful climate insights.

The analysis reveals long-term warming patterns, seasonal variations, extreme temperature periods, and relationships between seasonal indicators. These insights demonstrate the potential of scalable Big Data analytics for environmental monitoring, climate research, and data-driven decision making.

---

## 👨‍💻 Author

**B. Rohan**

B.Tech – Computer Science & Engineering

---

## ⭐ Project Highlights

```text
✔ PySpark-based Big Data Analytics
✔ Historical Indian Climate Dataset
✔ Time-Series Analysis
✔ Seasonal Temperature Analysis
✔ Correlation Analysis
✔ Outlier Detection
✔ Multiple Data Visualizations
✔ Climate Change Trend Analysis
✔ Environmental Policy Insights
```

---

## ⚠️ Disclaimer

This project is an academic Big Data Analytics project intended for educational and research purposes. The findings are based on the historical dataset analyzed and should not be interpreted as official climate forecasts or policy recommendations without further scientific validation.
