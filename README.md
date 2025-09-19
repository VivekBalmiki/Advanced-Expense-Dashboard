# Advanced Expense Tracking & Forecasting Dashboard

## 📊 Project Showcase

### Main Dashboard
![Main Dashboard](assets/1_main_dashboard.png)

### Predictive Forecasting Page
![Forecasting Page](assets/2_prediction_page.png)

---

## 📝 Project Overview

This is a comprehensive expense tracking and forecasting dashboard developed as a capstone project during my internship. The goal was to build a dynamic, end-to-end solution that not only tracks historical spending but also provides predictive insights for future budget planning. The project involved advanced data transformation, automation using VBA, and predictive modeling within Power BI.

---

## ✨ Key Features

* **Interactive Main Dashboard:** A detailed view of total spending vs. paid amounts, with breakdowns by payment mode, bank, and expense type.
* **Predictive Forecasting:** A dedicated page that forecasts monthly spending across all major categories, helping to anticipate future expenses.
* **Automated Data Entry:** An Excel-based entry sheet enhanced with VBA macros to streamline data logging and ensure data integrity.

---

## 💡 Automated Expense Logging Sheet (.xlsm)

A key feature of this project is the macro-enabled Excel sheet (`Office Expense Sheet.xlsm`) designed to simplify and error-proof the data entry process. The VBA script provides two main functions:
1.  **Auto-Date Population:** Automatically inserts the current date in the date column whenever a new expense entry is started.
2.  **Missing Day Reconciliation:** If the sheet is opened after a gap of one or more days, the script automatically fills in the missed dates with a `0` expense value, ensuring a complete and continuous dataset for accurate analysis.

---

## 🛠️ Technical Details

* **Tools:** Power BI, DAX, Power Query, Excel, VBA (Visual Basic for Applications).
* **Data Transformation (ETL):** Utilized Power Query to connect to multiple Excel sources. Performed complex data cleaning, merging, and transformation (including several joins and pivoting operations) to create a unified and analysis-ready dataset.
* **Data Modeling:** Created a relational data model within Power BI with multiple tables (`Calendar`, `Expense Data`, `predictTable`, etc.) to support complex filtering and analysis.
* **Forecasting Method:** Leveraged Power BI's built-in forecasting engine, which uses exponential smoothing algorithms to predict future spending trends based on historical data patterns.

---

## 📥 How to View

The complete Power BI source file (`Expense Dashboard.pbix`) is located in the `/powerbi_source` directory. You can download and open it using Power BI Desktop to explore the full interactive dashboard and its underlying data model.