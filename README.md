# 📊 Week 3 - Automated Data Cleaning and Reporting Pipeline using n8n & Google Sheets

## 📌 Project Overview

This project demonstrates an automated reporting pipeline built with **n8n** and **Google Sheets** for processing raw order data.

The workflow automatically reads raw order data from Google Sheets, cleans and standardizes the dataset, performs business analysis, and generates a daily summary report in another Google Sheet.

---

# 🚀 Features

- Read 1000+ order records from Google Sheets
- Remove duplicate orders
- Standardize city names
- Clean currency values
- Calculate total orders
- Calculate total revenue
- Find Top 3 cities by order count
- Automatically generate a Daily Summary Report
- Scheduled to run once every day
- Fully automated using n8n

---

# 🛠 Technologies Used

- n8n
- Google Sheets
- JavaScript
- Google OAuth2
- Google Drive API
- Google Sheets API

---

# 📂 Workflow

```
Schedule Trigger
        │
        ▼
Google Sheets (Read Raw Data)
        │
        ▼
JavaScript (Data Cleaning)
        │
        ▼
JavaScript (Business Analysis)
        │
        ▼
Google Sheets (Append Summary Report)
```

---

# 📁 Project Structure

```
week3-google-sheets-report/
│
├── README.md
├── week3-google-sheets-report.json
├── workflow.png
├── input-sheet.png
└── summary-report.png
```

---

# 📊 Data Cleaning Steps

The workflow performs the following cleaning operations:

- Removes duplicate Order IDs
- Converts city names into a standard format
- Removes ₹ symbol from Amount
- Converts Amount into numeric values
- Removes unwanted spaces
- Produces a clean dataset for analysis

---

# 📈 Business Analysis

The workflow automatically calculates:

- Total Orders
- Total Revenue
- Top 3 Cities by Order Count

Example Output:

| Metric | Value |
|---------|--------|
| Total Orders | 976 |
| Total Revenue | 2,527,089 |
| Top 1 City | Mumbai |
| Top 2 City | Patna |
| Top 3 City | Bengaluru |

---

# 📅 Workflow Schedule

- Trigger Type: Schedule Trigger
- Frequency: Daily
- Execution: Automatic

---

# 📷 Screenshots

## Raw Input Sheet

![Input Sheet](input-sheet.png)

---

## n8n Workflow

![Workflow](workflow.png)

---

## Summary Report

![Summary Report](summary-report.png)

---

# ▶️ How to Run

1. Import the workflow JSON into n8n.
2. Configure Google Sheets OAuth credentials.
3. Enable Google Sheets API and Google Drive API.
4. Connect the input Google Sheet.
5. Create the summary Google Sheet.
6. Execute the workflow manually or enable the daily schedule.

---

# ✅ Deliverables

- n8n Workflow Export (.json)
- Google Sheets Input Dataset
- Automated Summary Report
- Project Documentation
- Screenshots
- GitHub Repository

---

# 📌 Repository

This repository contains the complete solution for **Week 3 Assignment**:

**Transforming Raw Business Data: Building Automated Reporting Pipelines That Clean and Analyse at Scale**

---

## 👨‍💻 Author

**Shahzad Khan**

BCA Student

GitHub: https://github.com/shahzad-khan-11
